---
title: "Rolling 24-Hour LLM Budget vs Calendar-Day Reset"
description: "A rolling 24-hour LLM budget caps spend in any 24-hour stretch. A midnight reset can allow twice the limit across the boundary. The math and a minimal fix."
pubDate: 2026-12-07
category: "building"
author: "Orvi"
readingTime: 8
tags: ["LLM budget", "rate limiting", "agent loops", "cost control", "sliding window", "LLM spend limits", "pre-flight checks"]
featured: false
---

A rolling 24-hour LLM budget caps what you spend in any 24-hour stretch. A budget that resets at midnight can't do that. It only caps each calendar day, so spend just before midnight and spend just after can add up to about twice the limit in a few minutes. Enforce the rolling window to stop runaway loops, and keep the calendar total for reports.

One of my projects, Baar-Core, started after an agent loop left running overnight produced a $47 bill. A loop like that doesn't notice midnight. A budget that resets at midnight is checking the loop against a clock the loop ignores. This piece compares the two windows, shows the worst case, and gives a minimal rolling implementation.

## Why Do Most LLM Budgets Reset at Midnight?

Because they copy the billing calendar, and that's the reason the calendar belongs in reporting rather than enforcement. A calendar-day cap inherits a period, which was built to reconcile money after the fact. It was never meant to stop a process while it's running.

Billing systems are organized by period. AWS Budgets defaults a monthly budget to the first of the month at 00:00 UTC, according to the [AWS Budgets API reference](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_budgets_Budget.html). AWS added custom time periods to Budgets in 2025 ([AWS What's New](https://aws.amazon.com/about-aws/whats-new/2025/09/aws-budgets-custom-time-periods)), which means the calendar month became a setting instead of a fixed fact about cloud spend. The boundary is a default somebody picked.

The data behind those periods also arrives late. AWS says Budgets information refreshes up to three times a day, usually 8 to 12 hours apart ([AWS Cost Management guide](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)). So a monthly alert can describe spend that's half a day old. A calendar total is a reconciliation figure, not a live one. A budget that learns about spend after the fact can't be the thing that stops a loop.

Provider behavior splits along the same line. Anthropic's [Spend Limits API documentation](https://platform.claude.com/docs/en/manage-claude/spend-limits-api) describes its spend limits as monthly, and says the only supported period is `monthly`. Its [rate-limit documentation](https://docs.anthropic.com/en/api/rate-limits) says it uses a token bucket, where capacity refills continuously up to the maximum instead of resetting at fixed intervals. Money is metered on a calendar. Throughput is metered on a continuous clock.

## Isn't a Rolling Window Harder to Build and Explain?

It adds one data structure and one question to answer: when does the budget come back? The answer is when the oldest charge ages out. You can hand that time back to the caller as a retry value.

The simplest exact version keeps each charge with its timestamp and sums whatever falls inside the last 24 hours:

```python
from collections import deque
import time

WINDOW_S = 24 * 3600

class RollingBudget:
    def __init__(self, limit_usd: float):
        self.limit = limit_usd
        self.charges: deque[tuple[float, float]] = deque()  # (unix_ts, usd)
        self.spent = 0.0

    def _expire(self, now: float) -> None:
        while self.charges and self.charges[0][0] <= now - WINDOW_S:
            _, usd = self.charges.popleft()
            self.spent -= usd

    def check(self, estimated_usd: float, now: float | None = None) -> bool:
        now = time.time() if now is None else now
        self._expire(now)
        return self.spent + estimated_usd <= self.limit

    def record(self, actual_usd: float, now: float | None = None) -> None:
        now = time.time() if now is None else now
        self.charges.append((now, actual_usd))
        self.spent += actual_usd
```

This sketch lives in one process. In production, the check and the reservation have to be a single atomic operation in a shared store. Otherwise two concurrent calls can both pass against the same remaining balance. Reserve the estimate at check time, then reconcile it with the actual cost in `record`.

| Property | Calendar-day reset | Rolling 24-hour window |
|---|---|---|
| Worst spend in any 24 hours | About 2× the limit across midnight | The limit, plus any gap between estimate and actual cost |
| When budget returns | 00:00 at the boundary | When the oldest charge ages out |
| Matches the invoice | Yes | Only in aggregate |
| State kept | One counter per day | One entry per charge in the last 24 hours |
| Explanation for a user | One sentence | Needs a retry time |

The exact log's memory grows with the number of calls inside the window. Rate-limiter guides, including [Redis's walkthrough of fixed-window, sliding-window and token-bucket limiters](https://redis.io/tutorials/howtos/ratelimiting/), describe a sliding-window counter that keeps two fixed-window counters and weights the previous one by how far into the current window you are. For a single agent loop, the exact list stays small, so I'd start with the log. The approximation earns its keep when many identities share one budget.

## Doesn't a Fixed Daily Reset Give Users a Predictable Start?

It does give predictability to a person staring at a dashboard. The fixed boundary is also the gap, though. A reset at midnight can't tell a burst at 23:59 from a burst at 00:01.

Rate-limiter guides, including the Redis walkthrough above, describe this boundary burst: a client spends its full quota right before a window resets, then spends it again right after. The money version is simple. A $100 daily cap allows $100 at 23:59 and another $100 at 00:01, which is $200 in two minutes. Each calendar day's report still shows no more than $100 for that day, while the spend across the surrounding 24 hours is double the cap. The report is accurate. The ceiling just isn't enforced.

You can keep the predictability without the boundary. Expose "spent in the last 24 hours" and "next capacity returns at" as fields in the guard's response. OpenAI's [rate-limit guide](https://developers.openai.com/api/docs/guides/rate-limits) already works this way for throughput. Its reset headers, like `x-ratelimit-reset-tokens`, report [how long until a limit returns](/chapters/building/tracking-claude-code-s-rolling-usage-window-across-accounts-how-hatswap-estimates-time-until-reset) to its starting state. They don't point at a clock boundary. The predictable start a user wants belongs on the dashboard. It doesn't belong at the enforcement point.

## What Changes When the Window Rolls?

A spend ceiling becomes a property of any 24 hours instead of a property of a date. The daily total stops being what protects the account. The calendar still matters for finance, and the billing systems already keep it.

Cheaper tokens don't solve this. Stanford's 2025 AI Index found that the cost of querying a GPT-3.5-level model on MMLU fell from $20 to $0.07 per million tokens between November 2022 and October 2024 ([Stanford HAI](https://hai.stanford.edu/news/ai-index-2025-state-of-ai-in-10-charts)). My reading of that: each loop iteration gets cheaper, but a loop can still run all night, so more calls fit under the same cap before it trips. The window has to hold against a process that's still running, not against a calendar the process can't see.

Enforcement has to happen in the request path, because that's the only place the cost estimate exists before the call goes out. The [pre-flight budget check](https://www.robatdasorvi.com/chapters/building/why-i-built-hard-spending-caps-for-llm-apis) and the [image-token estimate](https://www.robatdasorvi.com/chapters/building/estimate-image-tokens-before-an-llm-call-to-enforce-a-budget) cover the estimate side of that check: predict the cost, then refuse the call if the total in the window would cross the limit. I built [noburn](https://noburn.dev) to run that check in the caller's own code, before the request leaves, with caps at the project, per-end-user and per-run levels. Where the check sits and what window it sums over are separate design decisions. This piece is about the window, and nothing here describes which window noburn uses. The [per-request versus per-session question](https://www.robatdasorvi.com/chapters/building/per-request-vs-per-session-llm-budgets-in-an-agent-loop) is a different axis of the same budget.

The change is narrow, but it matters. A budget stops answering "what did we spend today" and starts answering "what has this process spent in the last day." Midnight stops being the moment the guard forgets, and a loop that runs past it stays under the same limit.

## What This Design Leaves Open

The pre-flight estimate and the actual cost will differ, so how should `record()` reconcile the gap, and what should happen when the actual cost is higher than the reservation? Check-and-reserve has to be atomic across processes, so which shared store can do that without becoming the bottleneck? A rolling window can't give an end user a fixed "resets at" time, only a computed retry time, so what should the guard return, and how precise does that retry time need to be?