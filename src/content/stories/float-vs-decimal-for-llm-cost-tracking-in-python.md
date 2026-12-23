---
title: "Float vs Decimal for LLM Cost Tracking in Python"
description: "Use decimal.Decimal, built from strings, for LLM cost tracking in Python. Floats drift, and a drifted total can trip a budget gate right at the limit."
pubDate: 2026-12-22
category: "building"
author: "Orvi"
readingTime: 8
tags: ["python", "decimal", "floating point", "llm cost tracking", "budget guardrails", "ai agents", "money arithmetic"]
featured: false
---

For LLM cost tracking in Python, use `decimal.Decimal` and build every price and running total from strings, not floats. A float is a binary approximation, so a running total can land just above a budget it should exactly meet. A cost gate exists to make exactly that comparison, which makes approximation the wrong tool for the job.

The number most of us type as `0.1` is not `0.1` once it becomes a float. The 64-bit binary format in IEEE 754-2008 gives it a 53-bit significand, and the value it stores is `0.1000000000000000055511151231257827021181583404541015625`, which runs 55 digits past the decimal point. The first digit that disagrees with the number you typed sits at the eighteenth decimal place. Python reports 15 in `sys.float_info.dig`, the number of decimal digits a float represents faithfully, so that tail is not a quirk of one edge case.

The belief this post is about is the common one: a float is close enough for money, and the errors are too small to matter. Both halves are partly true, which is why the belief has lasted. The trouble is where the errors land.

## Where does the error enter the ledger?

It enters at the price, before any sum runs, and summing doesn't average it out. The textbook example, adding `0.1` ten times, now depends on how you add. A plain `+=` loop gives `0.9999999999999999`. Since Python 3.12, the built-in `sum([0.1] * 10)` returns `1.0`, because `sum()` switched to Neumaier compensated summation ([Python 3.12 what's new](https://docs.python.org/3/whatsnew/3.12.html)). A cost tracker adds one call at a time with `+=`, so it doesn't get that correction.

Python's floating-point tutorial shows the same thing with three terms: `0.1 + 0.1 + 0.1 == 0.3` returns `False` ([Python docs, floating-point tutorial](https://docs.python.org/3/tutorial/floatingpoint.html)). The left side evaluates to `0.30000000000000004`. That example shows the mechanism. Adding stored approximations gives another approximation, and here it isn't the number a human wrote down.

Goldberg's 1991 survey still gives the clearest account of why this matters: every floating-point operation can round, and those roundings accumulate ([Goldberg, "What Every Computer Scientist Should Know About Floating-Point Arithmetic," ACM Computing Surveys, 1991](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)). A cost tracker is a long computation of exactly that kind: thousands of additions, each one rounding.

## Does float drift add up over millions of calls?

Yes, but slowly enough to hide. Add `0.000015` one million times in a `+=` loop. That is the per-call magnitude the [Baar-Core](https://github.com/orvi2014/Baar-Core) README gives for its routing model. The float total comes out as `14.999999999809724` against an exact `15.0`, an error of about `1.9 × 10⁻¹⁰` dollars. The `Decimal` total is exactly `15.000000`.

```python
from decimal import Decimal
f, d = 0.0, Decimal("0")
for _ in range(1_000_000):
    f += 0.000015
    d += Decimal("0.000015")
print(f, d)
```

That's the strongest case for floats, and it holds up as far as it goes. Nobody bills in fractions of a nanodollar. On an aggregate invoice, the error is noise.

It stops being noise once the number is compared instead of displayed. A gate doesn't report a total. It answers a yes-or-no question at a boundary, and at a boundary a fraction of a nanodollar can flip the answer.

## Does a float budget check ever pick the wrong answer?

Yes. Adding `0.1` three times against a `0.30` budget trips a float gate and passes a `Decimal` gate. That's a wrong decision, not a rounding artifact.

```python
spent = 0.0
for _ in range(3):
    spent += 0.1
print(repr(spent), spent > 0.30)   # 0.30000000000000004 True

from decimal import Decimal
s = Decimal("0")
for _ in range(3):
    s += Decimal("0.1")
print(s, s > Decimal("0.30"))      # 0.3 False
```

The float gate refuses a call the budget allows. The error can also go the other way. Add `0.1` ten times in a loop and the float total is `0.9999999999999999`, so a stop check written as `spent >= 1.0` returns `False` and lets an eleventh call through. Either way the error is silent. Nothing raises, and the log shows a normal-looking decision.

Baar-Core's design, as its README describes it, runs the budget check locally before any request leaves the machine, and raises `BudgetExhausted` when the estimate exceeds what's left. That check is the kind of comparison this post is about. The README's motivating case was an agent loop left running overnight that produced a $47 bill. That was a missing ceiling, not a rounding problem. Even a float ceiling would have stopped that loop. Exactness decides what happens on the last call before the limit.

The same budget-gating logic applies per request and per session, which I wrote up in [Per-Request vs Per-Session LLM Budgets in an Agent Loop](https://www.robatdasorvi.com/chapters/building/per-request-vs-per-session-llm-budgets-in-an-agent-loop).

## Isn't Decimal too slow for every call?

No. On a recent CPython, a `Decimal` addition takes tens of nanoseconds, a few times longer than a float addition. You can check it on your own machine with `timeit`. Either way, the gap disappears next to a network call to a model provider. The historical objection was fair: before Python 3.3, `decimal` was pure Python. Python 3.3 (2012) added a C implementation based on libmpdec, which removed most of the penalty ([Python 3.3 what's new](https://docs.python.org/3/whatsnew/3.3.html)).

The defaults are a context precision of 28 significant digits and ROUND_HALF_EVEN rounding ([Python docs, decimal module](https://docs.python.org/3/library/decimal.html)), and they suit money fine. The one trap is the constructor. `Decimal(0.1)` faithfully preserves the float's binary error, the 55-digit expansion above. Always pass a string.

## Should you store micro-dollars as integers instead?

You can store integers, but micro-dollars are usually too coarse for per-token prices. Martin Fowler's Money pattern makes the related point that rounding to the smallest currency unit loses pennies easily, and that a dedicated Money class is the place to handle it ([Fowler, Money](https://martinfowler.com/eaaCatalog/money.html)).

Integers are exact too, as long as the unit is small enough. A price of $0.00000015 per token is 0.15 micro-dollars, which an integer count of micro-dollars can't hold. You would need a finer unit, such as picodollars, where the same price is 150,000, and you have to choose that scale in advance. `Decimal` keeps the scale implicit and skips that bookkeeping. In Python it's the shorter path, and it's the one I'd reach for first.

## How do you build a Decimal cost gate in Python?

Build every price from a string. Keep the budget and running total in `Decimal`. Compare the gate in `Decimal`. Round only at the billing boundary. Each step is cheap, and skipping any one of them moves the error to the place where it can flip a decision.

The per-token prices here are illustrative, not any provider's rates.

```python
from decimal import Decimal

class BudgetExhausted(Exception):
    pass

PRICE_PER_TOKEN = {
    "small": Decimal("0.00000015"),
    "large": Decimal("0.0000025"),
}

class CostGate:
    def __init__(self, budget: str):
        self.budget = Decimal(budget)   # Decimal("0.30"), never Decimal(0.30)
        self.spent = Decimal("0")

    def check_and_record(self, model: str, tokens: int) -> Decimal:
        cost = PRICE_PER_TOKEN[model] * tokens
        if self.spent + cost > self.budget:
            raise BudgetExhausted(f"remaining {self.budget - self.spent}")
        self.spent += cost
        return cost

    def invoice_total(self) -> Decimal:
        # Round once, at the billing boundary, not inside the loop.
        return self.spent.quantize(Decimal("0.000001"))
```

The sketch is minimal on purpose. It doesn't handle concurrent callers. A production gate would need that, and currency conversion too if it bills in more than one currency. It also takes the token count as given. Before a call, the output length is only an estimate, and that error is usually far larger than any float rounding. `Decimal` makes the arithmetic exact, not the estimate.

A float version of this gate would pass most tests and fail only when the total lands exactly on the limit, so write that test: three calls at `0.1` against a budget of `0.30` should all be allowed. The $47 bill was never a decimal problem. What stops that kind of bill is a ceiling that runs before the call goes out. `Decimal` makes that ceiling land exactly where you set it. For a per-user version of the same ceiling, see [Cap LLM Spend per End User in a Multi-Tenant SaaS App](https://www.robatdasorvi.com/chapters/building/cap-llm-spend-per-end-user-in-a-multi-tenant-saas-app).