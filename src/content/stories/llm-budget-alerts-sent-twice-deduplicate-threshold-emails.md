---
title: "LLM Budget Alerts Sent Twice: Deduplicate Threshold Emails"
description: "An LLM budget alert repeats when the check keeps no record that it fired. Store one sent-marker per threshold per budget period, and send only on the crossing."
pubDate: 2026-12-31
category: "building"
author: "Orvi"
readingTime: 8
tags: ["llm budget alert", "LLM cost tracking", "alert deduplication", "idempotency", "budget thresholds", "agent cost control", "Python"]
featured: false
---

An LLM budget alert gets sent multiple times when the spend check runs on every request and keeps no record that it already fired. Spend crosses 80%, the email goes out, and every later request sees "over 80%" and sends it again. The fix is one durable sent-marker per threshold per budget period, written before the email goes out, so later requests find the marker and stay quiet.

## Why does a budget alert repeat?

The code asks "is spend over 80%?" on every call and sends whenever the answer is yes. Once spend passes the line, the answer stays yes for every request until the period resets, so the email keeps coming. The spend number holds state. The alert holds none.

The bug is easy to miss in a test that makes one call over the threshold and checks that one email went out. Test it with two calls over the threshold and assert that only one email is sent.

## Is the provider sending duplicates?

Sometimes, and the provider's own docs say which kind you're getting. AWS says actual-spend alerts fire once: "Actual alerts are only sent out once per budget, per budget period, when a budget first reached the actual alert threshold" (AWS Cost Management, undated docs). The same best-practices page warns that forecast-based alerts can repeat. They "might alert more than once in a budgeted period if the forecasted values exceed, dip below, and then exceed the alert threshold again" ([AWS Budgets best practices](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html)).

So a vendor can be correct and still produce repeats. A forecast bouncing around 80% repeats by design. A check in your own code that re-evaluates "over 80%" on every request repeats by accident. Before you blame the vendor, work out which kind of alert you're receiving.

Google Cloud draws a similar line. Per its docs, Pub/Sub budget messages arrive on a recurring schedule with the current status, while threshold-rule emails fire only when a threshold is met. Pub/Sub, it says, "only provides at-least-once delivery" ([Google Cloud Billing, notification docs](https://docs.cloud.google.com/billing/docs/how-to/notify)). The two channels run on different cadences, so a team that forwards both to the same inbox can see the same threshold reported more than once.

AWS and Google Cloud are the documented examples here. I have not covered each LLM provider's own alert emails, so check your provider's docs for whether its alerts fire once per period.

## The older version of this problem

Monitoring hit this decades ago and fixed it by giving the notifier memory. Nagios Core 4 resends a notification only once the time since the last one exceeds `notification_interval`. Set that to 0 and you get the initial notification and nothing after ([Nagios Core 4 docs](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/notifications.html)). The notifier keeps a timestamp of its last send and refuses to repeat inside the window. A sent-marker does the same thing, with a budget period as the key instead of time.

The closer precedent is the EU mobile roaming rule. Regulation (EU) No 531/2012 required operators to warn customers when data roaming reached 80% of the agreed financial or volume limit, and the Commission's current guidance still states the 80% rule ([European Commission, roaming policy](https://digital-strategy.ec.europa.eu/en/policies/roaming)). The 2012 regulation tied the warning to a defined threshold and handled the limit itself separately, with its own notice and a cut-off if the customer did not choose to continue. Notification and enforcement were different objects with different rules. Regulation (EU) 2022/612 has since replaced the 2012 text, and the Commission's guidance still describes the 80% warning.

The same split applies to LLM budgets. An alert reports a change in state. A cap decides about the next request. A system with only the first can warn you about the same crossing forever while still spending.

## Keep alerts and enforcement apart

A sent alert does not stop spending, and a blocked request doesn't necessarily tell anyone. For budgets, the request path should check a state value, and the email should be a side effect of that value changing. [noburn](https://noburn.dev), which I built, works on the enforcement side: a pre-flight check returns allow or block before the request is made, so an over-budget call is never sent or billed. Threshold emails are a separate concern. They should never be the only thing standing between a runaway loop and the invoice.

## Storing a marker that survives restarts

Key a table on project, period, and threshold. Insert with `INSERT OR IGNORE`, and send only when the insert actually wrote a row. The marker has to live in durable storage. An in-memory set vanishes on every deploy and restart, and that's exactly when the duplicates come back.

```python
import sqlite3
from datetime import datetime, timezone
from decimal import Decimal

THRESHOLDS = (Decimal("0.5"), Decimal("0.8"), Decimal("1.0"))

def maybe_alert(db: sqlite3.Connection, project_id: str,
                budget: Decimal, spent: Decimal, send) -> None:
    period = datetime.now(timezone.utc).strftime("%Y-%m")
    fraction = spent / budget
    for t in THRESHOLDS:
        if fraction < t:
            continue
        key = f"{project_id}:{period}:{t}"
        with db:  # one transaction; commits on exit
            cur = db.execute(
                "INSERT OR IGNORE INTO alert_sent(key) VALUES (?)", (key,))
        if cur.rowcount != 1:
            continue  # already sent this period
        try:
            send(f"{project_id} crossed {int(t * 100)}% of ${budget:.2f}")
        except Exception:
            with db:  # send failed: release the marker so a retry can fire
                db.execute("DELETE FROM alert_sent WHERE key = ?", (key,))
            raise
```

The table needs one column, `key TEXT PRIMARY KEY`. Keep `budget`, `spent` and the thresholds all as `Decimal`. If you mix them, `Decimal("0.8") < 0.8` is true in Python, because the float is slightly above 0.8, and the alert is skipped at exactly 80%. The period uses UTC so that servers in different time zones agree on the key. If you run more than one server, put the table in a database they all share; a separate SQLite file on each machine sends one alert per machine. Change the period if your billing period resets on another clock. The sibling post on [float vs Decimal for LLM cost tracking](https://www.robatdasorvi.com/chapters/building/float-vs-decimal-for-llm-cost-tracking-in-python) covers why a 0.8 boundary can flip on rounding.

The key does not include the budget amount. If you raise the budget from $100 to $200 mid-period, the 80% marker from the old budget still exists, so the new 80% crossing stays silent. If you want alerts to re-arm after a budget change, add the budget amount to the key.

This sketch is not from noburn. It shows the shape of the fix, and it doesn't handle concurrent writers beyond what the primary key gives you.

## What happens when the send fails?

If you write the marker and never release it, a failed send silently loses the alert. That's why the code deletes the marker on failure. Write-then-send gives at-most-once delivery to the human, and delete-on-failure turns it into a retry path. The cost is that a crash between the insert and the send loses one alert. There is a second cost: if the mail API accepts the message and then times out, the code sees a failure, deletes the marker, and the next request sends a duplicate. If your mail provider supports idempotency keys, pass the marker key as one. That trade belongs in a comment in the code, not hidden inside it.

Pat Helland argued in 2012 that messages get retried and duplicated, so the receiving operation has to be idempotent: running it twice must have the same effect as running it once ([Helland, "Idempotence Is Not a Medical Condition," ACM Queue (2012)](https://queue.acm.org/detail.cfm?id=2187821)). The marker is that idea applied to a budget email. You don't need exactly-once transport. You need the handler to do nothing on the second arrival.

The sketch also re-raises the send error. Catch and log it in the caller, or run the alert outside the request path, so a mail outage does not fail the LLM call.

## When should a repeat come back?

When the condition is unresolved and a person has to act. Prometheus Alertmanager resends unchanged notifications after `repeat_interval`, which defaults to 4h in the configuration reference ([Prometheus Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)). The repeat exists because an outage keeps needing attention.

A budget crossing is different. It happens once per period, and a second email about the same crossing carries no new information. The marker proves only that the email was sent, not that anyone read it, which is one more reason to let a cap do the stopping. So the defensible design borrows the monitoring model with repeats turned off for budgets, and keeps repeats for a separate signal, such as a cap that has actually blocked calls.

## How to handle each duplicate

| Situation | Source | Action |
|---|---|---|
| Same threshold, same period, same process | Your loop re-evaluating | Marker blocks it |
| Same threshold after a restart | In-memory state lost | Durable marker blocks it |
| Email send failed | Transport error | Delete marker, retry |
| Forecast crosses 80% again in one period | Provider forecast alert | Expected per AWS; mute or dedupe per period |
| Spend jumps 40% to 100% in one call | Single large request | The sketch sends one email per crossed threshold (50%, 80%, 100%); to send one, write all three markers and email only the highest |
| Cap blocked calls after the email | Enforcement working | Separate alert, not a threshold repeat |

The last row is easy to overlook. A cap that refuses calls is more useful to report than the warning that came before it, and it belongs in its own channel.

## Where this goes

My guess is the threshold email will become the least important part of LLM budget tooling. The cap belongs in the request path. The email is a receipt that the state changed, and it can be sent from a background job.

---

**Related reading on this site:** [Per-Request vs Per-Session LLM Budgets in an Agent Loop](https://www.robatdasorvi.com/chapters/building/per-request-vs-per-session-llm-budgets-in-an-agent-loop) covers where the cap should sit, and [LLM Router Flip-Flops Between Models Near a Budget Limit](https://www.robatdasorvi.com/chapters/building/llm-router-flip-flops-between-models-near-a-budget-limit) covers another problem that appears around a budget threshold.