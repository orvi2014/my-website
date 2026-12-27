---
title: "How to Refund LLM Credits After a Failed Generation"
description: "Refund LLM credits after a failed generation with a compensating credit tied to the original debit ID, keyed so a retried refund posts only once."
pubDate: 2026-12-27
category: "building"
author: "Orvi"
readingTime: 8
tags: ["LLM cost control", "ledger design", "refunds", "idempotency", "append-only ledger", "compensating transactions", "AI agents", "API billing"]
featured: false
---

You refund LLM credits after a failed generation by appending a compensating credit that points at the original debit. You don't edit the balance. Key the credit to the attempt ID so a retried refund posts once. Whether the provider billed the failed call is a separate question, and your ledger has to answer it call by call.

A bare balance column is the wrong tool for this. The usual setup stores one integer per account and decrements it before the call. The failure path then has to add the integer back. If the application reads the balance and writes it back, concurrent requests can overwrite each other. Even with an atomic increment, the row can't tell you what was reversed.

## Why a balance can't handle the failure path

A balance keeps the total and throws away the parts. The only write the failure handler can make is `balance += cost`, and that write has no way of knowing whether the refund already happened. Retry the handler and the user gets credited twice. Skip it and the credit is lost. The two balances differ, but neither one shows which mistake happened, or whether one happened at all.

## Post the attempt before the call

The fix starts before the request goes out. Post a debit keyed to the attempt ID, then settle it once the outcome is known. The key makes each posting idempotent: a second post with the same key is rejected.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Entry:
    entry_id: str            # "debit:<attempt_id>" or "credit:<attempt_id>"
    account: str             # "user:<id>" or "internal:provider_cost"
    amount: int              # micro-dollars: positive = debit, negative = credit
    reverses: str | None     # entry_id of the debit a credit reverses

class Ledger:
    def __init__(self):
        self._entries: dict[str, Entry] = {}   # append-only

    def post(self, entry: Entry) -> bool:
        if entry.entry_id in self._entries:    # same id posts once
            return False
        self._entries[entry.entry_id] = entry
        return True

    def get(self, entry_id: str) -> Entry:
        return self._entries[entry_id]

    def spent(self, account: str) -> int:
        return sum(e.amount for e in self._entries.values() if e.account == account)

def before_call(ledger: Ledger, attempt_id: str, account: str, cost: int) -> None:
    if not ledger.post(Entry(f"debit:{attempt_id}", account, cost, None)):
        raise ValueError("attempt already debited")

def on_failure(ledger: Ledger, attempt_id: str) -> None:
    debit = ledger.get(f"debit:{attempt_id}")
    ledger.post(Entry(f"credit:{attempt_id}", debit.account, -debit.amount, debit.entry_id))
```

Use a new attempt ID for every provider call. If a refunded attempt is retried under its old ID, the second debit is rejected as a duplicate and the retry runs free. The class above is an in-memory sketch. In production, entry_id is the primary key of a database table, and the insert enforces uniqueness across processes.

The debit is an estimate. Once the output has passed your parser and been delivered, post one more entry, settle:<attempt_id>, for the actual cost minus the estimate. Don't settle when the provider responds: on_failure reverses only the original debit, so a settle entry posted before a parser failure would stay on the user's account. If a call you already refunded turns out to have succeeded and you delivered the output, post a new charge that references the credit. Don't delete the credit.

The balance is derived by summing entries. It's never stored or edited. A refunded generation leaves a debit and a credit that points back to it, plus an internal:provider_cost row if the provider billed the call. The table itself is the audit trail. A balance anyone can edit is a balance nobody can audit.

noburn, the spend cap I built, documents its call order as a check before the request and a record after a successful call ([noburn.dev](https://noburn.dev)). That means a failed call writes no record. That is simple, and it is accurate when the provider doesn't bill the failure. When the provider does, the recorded spend is too low, for the cap as well as for the invoice.

## Decide per failure point

Each failure point needs its own answer. Write the table first, then let the code apply it.

| Failure point | Provider billed? | Ledger action |
|---|---|---|
| Rejected by your validation, before any request | No | Never post the debit |
| Provider returned an error before any output | Don't assume; check the provider's policy and usage data | Post `credit:<attempt_id>` against the debit; if usage data shows a charge, post it to internal:provider_cost |
| Timeout or client disconnect | Possibly, if the provider kept generating | Post the credit; post provider usage later to internal:provider_cost, not to the user's account |
| Output arrived, parser rejected it | Yes, tokens were generated | Credit the user; post the provider cost to internal:provider_cost |

The same ledger shape extends to per-user limits, which I cover in [Cap LLM Spend per End User in a Multi-Tenant SaaS App](https://www.robatdasorvi.com/chapters/building/cap-llm-spend-per-end-user-in-a-multi-tenant-saas-app).

## A failure that still used up its slot

The article lane of the approval-gated X growth agent I run lost 8 of 20 generations to JSON parse errors, and each failure silently burned a 48-hour slot. A slot isn't a credit, and no ledger can give back the time. But the failure is the same type as the last row of the table above: the model produced output, the parser rejected it, and the allowance was spent anyway.

## Retries and duplicate credits

Retried refunds only stay safe if the credit key comes from the debit. Stripe's [idempotency documentation](https://docs.stripe.com/api/idempotent_requests) says that for API v1 the server stores the status code and body of the first request for a key, including 500 responses, and retries get that saved response back. Stripe also removes v1 keys automatically once they're at least 24 hours old, and treats a reused key after that as a new request. A ledger shouldn't depend on the request layer for uniqueness. Let the primary key do the work: `credit:<attempt_id>` can't be inserted twice, no matter what the HTTP layer does.

## Testing the "failed calls are free" argument

The strongest objection is that failed requests cost nothing, so you don't need a refund path at all. TechTimes reported in July 2026 that Vaudit, a billing-audit startup, reviewed $34 million in AI invoices from 60 enterprise customers and described recurring errors, including requests that failed or returned error messages but were still billed ([TechTimes, 2026-07-12](https://www.techtimes.com/articles/320266/20260712/anthropic-confirms-166m-billing-error-auditors-find-17m-enterprise-overcharges.htm)). Vaudit sells billing audits, and the same article quotes an Anthropic spokesperson saying the company "does not charge for incomplete requests or error messages." Treat the finding as a disputed vendor claim. OpenAI's [error-code guide](https://developers.openai.com/api/docs/guides/error-codes) describes a 500 as a server-side failure and says nothing about whether it's billed. So "failed calls are free" may hold for one provider's stated policy, but it isn't safe to assume for every provider and every failure without checking usage data. And even when the provider charges nothing, a user you debited up front still needs the credit back. Whether a failed call was billed is something you confirm from the provider's usage data, not something you infer from the error. Your ledger needs one entry per call, not one policy for all of them.

## Sagas already had a name for this

In 1987, Garcia-Molina and Salem defined a saga as a long-lived transaction written as a sequence of smaller transactions. When the sequence stops partway, compensating transactions run for the steps that already finished ([Princeton TR-070-87](https://www.cs.princeton.edu/research/techreps/598)). A compensating step undoes a step's effects at the level of meaning. It doesn't necessarily put back the state that existed before. A refund fits that definition: it returns the user's credit without rewinding the provider's billing history.

## What double-entry bookkeeping adds

Double-entry bookkeeping records every amount twice, as a debit in one account and a credit in another. In an append-only ledger, a correction is a new entry that references the original, not an erasure. An accountant's refund is a credit line that references the original debit. The code above borrows the append-only correction, not the full method. It is a single-entry ledger with separate accounts. True double-entry would also book a matching line in an offsetting account for every posting.

## Who owns the refund decision

The provider may log its own errors, but it can't see that your parser rejected the output or that you chose to credit the user. Only your ledger can hold that decision, so the refund belongs in your data, not in a provider's dashboard.

## What this design leaves unsolved

The ledger makes a refund traceable and safe to retry. It doesn't tell you whether the provider billed a timed-out call. You still have to reconcile against provider usage data, and until you do, the internal cost of that attempt is unknown. It also doesn't catch a worker that crashes after posting the debit, because neither the settle step nor on_failure runs. A scheduled job has to find debits older than your maximum call time that have no matching settle or credit entry, then resolve each one. That job and a late success can race, so the settle and credit steps need a shared constraint or transaction that lets only one of them close an attempt. If the budget runs out entirely, the next question is covered in [Fall Back to a Local LLM When the API Budget Runs Out](https://www.robatdasorvi.com/chapters/building/fall-back-to-a-local-llm-when-the-api-budget-runs-out).