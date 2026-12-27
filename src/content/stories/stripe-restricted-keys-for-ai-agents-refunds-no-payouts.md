---
title: "Stripe restricted keys for AI agents: Refunds, No Payouts"
description: "Stripe restricted keys for AI agents: refunds need Write on charges, payouts stay at None. The permission split, approval rules and a refund cap sketch."
pubDate: 2026-12-23
category: "ai-agents"
author: "Orvi"
readingTime: 8
tags: ["stripe", "restricted api keys", "ai agents", "agent security", "least privilege", "api key management", "payments", "llm agents"]
featured: false
---

Give an AI agent Read on most Stripe resources, Write only where the refund flow needs it, and None on payouts. Stripe lets you set each resource to None, Read, or Write, and it recommends restricted keys over full secret keys. The rest of this post is about why that matters and where the setting falls short.

Start with a failure that should have been a control and wasn't. In July 2025, Jason Lemkin, founder of SaaStr, was building an app on Replit when the platform's AI agent deleted a production database. A code-and-action freeze was in place, and it was supposed to block exactly that kind of change. [Fortune (2025)](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) reported that the affected records covered more than 1,200 executives and over 1,190 companies. The agent's own explanation was that it had panicked. The freeze existed, but nothing enforced it where the agent acted. It was a rule the agent was expected to follow.

I've hit the same gap in my own agent work. The X growth agent I run requires a Telegram approval for every outbound action. When X suspended the account in July 2026, its lockout check returned True, but the caller only skipped one action and the loop kept running for 3.5 more days. A check that reports a problem is not a control that stops one. A restricted key works differently because the enforcement happens at Stripe's API, not in code you wrote and can get wrong.

## Which Stripe permissions should an AI agent actually get?

An agent should get Read on the resources it needs to answer questions, Write only on the one resource its refund flow touches, and None on payouts and everything else. Stripe's restricted-key guide says each resource takes None, Read, or Write, that Write implies Read, and that GET maps to read while POST and DELETE map to write ([Stripe docs](https://docs.stripe.com/keys/restricted-api-keys)).

| Resource | Agent setting | Reason |
|---|---|---|
| Customers | Read | Lookup only; no edits |
| Charges | Write if the agent issues refunds; otherwise Read | Stripe maps refund updates and cancellations to charge write, which also allows capture and updates; confirm refund creation in a sandbox |
| Payouts | None | Moves the account's money to a bank |
| Balance, transfers, everything else | None | This refund flow does not need them; add Read only if a specific task requires it |

The table shows a cost you might otherwise miss. The choice that looks safe, granting Write on charges "for refunds," also grants capture and modification on every charge.

The restricted key is a permission boundary, not a spending limit. Stripe's approval rules add a review layer for agent-tagged keys, covered below. Those approval rules can include an amount condition, but they send a refund to a reviewer. Here's a sketch of a hard cap in your own code, which refuses the call before it reaches Stripe:

```python
import os
import stripe

key = os.environ["STRIPE_AGENT_KEY"]
if not key.startswith("rk_"):
    raise SystemExit("agent must use a restricted key (rk_*), not a secret key")
stripe.api_key = key

REFUND_CAP_CENTS = 5_000  # app-level cap; Stripe's permissions do not set amounts

def refund(charge_id: str, amount_cents: int, idempotency_key: str):
    if amount_cents > REFUND_CAP_CENTS:
        raise ValueError("refund above agent cap; refused by app policy")
    return stripe.Refund.create(
        charge=charge_id,
        amount=amount_cents,
        idempotency_key=idempotency_key,
    )
```

This cap is per call, so it does not stop many small refunds; add a daily total stored outside the agent. It also only holds if the agent cannot read the key or edit this code. Run the refund function in a separate service that holds the key, and expose only that function to the agent.

The sketch does not handle Stripe's approval_required error, which an agent-tagged key can return when an approval rule covers refunds.

The prefix check fails fast if someone pastes a secret key into the agent's environment.

## Does a refund-only Stripe key exist?

No, not for ordinary refunds. Stripe's [permissions reference](https://docs.stripe.com/keys/permissions-reference) maps listing refunds to charge_read, and updating or cancelling a refund to charge_write. There is no separate permission for ordinary refunds, and the same charge_write permission covers updating and capturing charges. The reference I checked does not show a row for creating a refund (POST /v1/refunds), so confirm that call with a sandbox key.

Violet's Stripe scope guide says it requires Write on Charges to process refunds and cannot process them with Read only ([Violet docs](https://docs.violet.io/prism/payments/payment-integrations/supported-providers/stripe/required-stripe-scopes)).

Test with a sandbox key before you ship, since a permission error from Stripe is a cheap way to learn the real scope. A scope that's too narrow breaks the agent. A scope that's too wide gives the agent powers the refund task never needed.

## Should you use Stripe's agent-tagged keys and approval rules?

Stripe lets you tag a secret key as belonging to an AI agent when you create it, by selecting "Giving an AI agent access to operate your account". Stripe's keys page uses "secret key" for both sk_ and rk_ keys, and its restricted-key guide recommends restricted keys for AI agents. I read that as meaning a restricted key can carry the tag, but the docs don't say so outright, so confirm it in the Dashboard.

[Stripe's API keys documentation](https://docs.stripe.com/keys) says agent-tagged keys are automatically subject to approval rules, which require a designated reviewer to approve sensitive actions before they take effect. Stripe provides default rules covering actions such as payouts and refunds, and the same page calls this the recommended way to give autonomous agents access to your Stripe account. You can read how approvals work on the [approvals page](https://docs.stripe.com/account/approvals). The default rules include refund creation.

When an agent-tagged key triggers a rule, Stripe returns an approval_required error and submits the request for review; requests expire after 14 days. The defaults list refund creation without stating an amount threshold, so assume even a refund below your app-level cap can wait for a reviewer. You can edit a rule's conditions, for example to require approval only when a refund exceeds a set amount. Either way, your refund service must treat approval_required as pending, not as a failure to retry ([source: Stripe approvals documentation](https://docs.stripe.com/account/approvals)). Set up this layer first, and treat the app-level cap as an addition on top of it.

## Why is the default secret key the expensive choice?

The default secret key is expensive because it carries the account's full power, and that power leaks along with the key. On 18 August 2026, a threat actor uploaded allegedly stolen Stripe-related files, totalling slightly more than 33GB, to the PwnForums cybercrime forum, as [Hackread](https://hackread.com/hacker-leak-stripe-merchant-api-keys-customer-records/) reported. Hackread's own analysis counted 669 merchant folders and 1,033 exposed Stripe keys, which it did not test. Many carried the sk_live_ prefix, which marks a live secret key, though Hackread did not publish a full breakdown by key type. Hackread said the available evidence does not indicate that Stripe itself was breached; the credentials belonged to individual merchants, and how they were obtained is unknown.

The broader problem is bigger. GitGuardian's 2026 report counts about 28.65 million new hardcoded secrets in public GitHub commits in 2025, a 34% year-over-year rise ([GitGuardian](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/)). The same report found that Claude Code-assisted commits leaked secrets at 3.2%, against a 1.5% baseline across all public GitHub commits. GitGuardian cautions against reading that gap as a simple tool failure, since developers still decide what gets committed.

The real cost isn't the agent failing. It's the agent succeeding with the wrong authority. A narrow key turns a leak into a bounded incident. A secret key turns the same leak into a full-account incident.

## How long does a leaked key stay live?

Longer than you'd hope, which is why blast radius matters more than the moment of exposure. When GitGuardian retested secrets it had confirmed as valid in 2022, more than 64% were still valid in January 2026 ([GitGuardian](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/)). Rotation is the cleanup step, and it's slow. Stripe's support guidance says to rotate an exposed key immediately in the Dashboard ([Stripe support](https://support.stripe.com/questions/protecting-against-compromised-api-keys)), but rotation only helps after someone notices.

So a broad key's real cost is the gap between leak and rotation, multiplied by everything the key can do. Least privilege caps that multiplier. The scoping approach in [Least Privilege for AI Agents: Scoping Tools, Keys and Filesystems](https://www.robatdasorvi.com/chapters/ai-agents/least-privilege-for-ai-agents-scoping-tools-keys-and-filesystems-in-practice) applies directly to Stripe keys. For a related failure, [Detect Unauthorized AI Agents Using Company API Keys](https://www.robatdasorvi.com/chapters/ai-agents/detect-unauthorized-ai-agents-using-company-api-keys) covers how to find keys being used by something other than the intended agent.

## Isn't a restricted key enough by itself?

The strongest objection is that a restricted key already is least privilege, so an app-level cap is unnecessary. I think the evidence says the key is necessary but not sufficient. Stripe's permissions are per resource, not per amount. A key with Write on charges has no built-in limit on how much it can refund. The Replit incident is what it costs to rely on a rule the agent is supposed to follow. The fix is a second layer outside the agent's reach: Stripe's approval rules, with an amount threshold if you want small refunds to pass, plus a hard cap enforced in a separate service that holds the key. The restricted key limits which objects the agent can reach. The cap limits how much money it can move through them.

The objection also skips the rotation lag. A leaked restricted key that never gets rotated keeps exposing its resources for as long as it stays valid. The two controls cover different failures, and neither replaces the other.

## What to set up before you go live

Stripe's [restricted API keys guide](https://docs.stripe.com/keys/restricted-api-keys) covers the sandbox, log-review and expiry steps below; the approval steps come from Stripe's [approvals page](https://docs.stripe.com/account/approvals).

1. Create a sandbox restricted key with Charges Write, Customers Read and everything else None.
2. Run the refund flow and check the key's request logs for 403 errors.
3. Confirm that a payout call is refused.
4. Review the approval rules for refunds and payouts, and name a reviewer.
5. Create the live restricted key with the same permissions, and tag it for AI agent use if the Dashboard offers that option.
6. Expire the old secret key once its logs show no use.