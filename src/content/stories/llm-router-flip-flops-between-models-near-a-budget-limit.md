---
title: "LLM Router Flip-Flops Between Models Near a Budget Limit"
description: "An LLM router switching models back and forth near a budget threshold has one cutoff doing two jobs. Two thresholds and a dwell time stop the flapping."
pubDate: 2026-12-06
category: "building"
author: "Orvi"
readingTime: 8
tags: ["LLM routing", "budget guardrails", "hysteresis", "AI agents", "cost control", "LLM router", "agent engineering"]
featured: false
---

When an LLM router keeps switching models near a budget threshold, it is usually using one cutoff for two decisions. Downgrading and upgrading share a line. When spend hovers near that line, each call can land on either side of it. Two thresholds and a dwell time fix this.

[A 2026 study on routing collapse](https://arxiv.org/abs/2602.03478) found that trained routers underuse smaller models even where a cheaper model would do. That failure shows up in the bill. Flapping at a budget threshold is quieter, and it passes almost every test you're likely to write.

## Why Does a Budget Router Flip Between Models?

It flips because one comparison runs on every call, and the number it compares is noisy. The decision uses an estimate of the next call's cost. The remaining budget, meanwhile, moves by actual spend. A call that just fits on one turn and just fails on the next produces a different model each time.

The loop is simple. Say the policy is: use the capable model if remaining budget exceeds the next call's estimated cost times a safety factor, otherwise use the cheap model. Near the boundary, a capable call spends, remaining drops under the line, and the next call goes cheap. Remaining only falls within a fixed total, so the flip back has to come from the other side of the comparison. The next call's estimated cost is smaller, because its prompt is shorter or its complexity score is lower, so `remaining > estimate × factor` is true again and the capable model returns. In per-period or refilled budgets, remaining can also rise on reset, which is a second source of flapping. Nothing in that code is buggy. A single threshold makes the router a bang-bang controller, and bang-bang controllers chatter at the switching point unless you add hysteresis.

I built [Baar-Core](https://github.com/orvi2014/Baar-Core) to run a [local pre-flight check](https://www.robatdasorvi.com/chapters/building/pre-flight-budget-checks-blocking-an-llm-call-before-it-is-billed) before every call. A cheap model scores task complexity from 0.0 to 1.0. When the budget is "too close", hard tasks are downgraded to the cheap model so the turn still completes. The README describes that downgrade as one "too close" check. Any check shaped like that is where the flip-flop described here can appear, so it is the place to add a band.

## Why Per-Call Tests Miss Router Flapping

Per-call tests make this worse. Given this budget and this prompt, the router picks the right model, so every unit test passes. Flapping only shows up across a sequence of calls near the line, and most fixtures set budgets far from the threshold. The test suite is written to answer "is this decision right?" The failure is about a different question: "is this decision stable?"

```python
from budget_mode import BudgetMode  # the BudgetMode class shown below

def test_mode_changes_at_most_once_near_threshold():
    mode = BudgetMode()
    modes = [mode.choose(h) for h in [1.6, 1.4, 1.6, 1.4, 1.6, 1.4]]
    changes = sum(a != b for a, b in zip(modes, modes[1:]))
    assert changes <= 1
```

A single-threshold router fails this same test on every step.

## Isn't Flapping Just the Price of Enforcing a Budget?

No. A closed-loop controller can hold spend to a target without flapping the model choice. The strongest counterargument is that flapping is cheap: the bill is what you care about, and an alternating router still stays under the cap.

Two results push back. ParetoBandit (2026) reports keeping mean per-request cost close to its target across several budget ceilings, with budget compliance within 0.4%. It gets there with an online primal-dual pacer that adjusts a cost penalty over time. That's a smoothed multiplier, not an on-off switch. ([ParetoBandit, arXiv:2604.00136](https://arxiv.org/abs/2604.00136)) So tight budget control doesn't require the model choice to bounce.

The routing collapse study (2026) is a reminder that the opposite failure, a router stuck on the strongest model, is also real. ([When LLM Routers Overpay, arXiv:2602.03478](https://arxiv.org/abs/2602.03478)) Its authors fix it by training the router to rank models directly. The goal here is a router that changes models only when the budget has really changed, neither stuck nor oscillating.

## What Fixes Model Switching Near a Budget Limit?

Use two thresholds, a hysteresis band, and a minimum dwell time. Store the current mode as state instead of recomputing it on every call. Downgrade when headroom, the ratio of remaining budget to the estimated cost of a capable call, falls below about 1.5. Upgrade only after it rises above about 3 and stays there for a few calls. These numbers are illustrative starting points, not measured values. Tune them against your own cost-estimate error.

```python
from dataclasses import dataclass

@dataclass
class BudgetMode:
    leave_capable: float = 1.5    # drop to cheap when headroom falls below 1.5 capable calls
    enter_capable: float = 3.0    # return to capable only above 3 capable calls of headroom
    min_dwell_calls: int = 5      # no upgrade for at least 5 calls after a flip
    mode: str = "capable"
    calls_since_flip: int = 5     # start unlocked so the first calls are not held

    def choose(self, headroom: float) -> str:
        self.calls_since_flip += 1
        # Downgrades are safety: apply immediately, no dwell.
        if self.mode == "capable" and headroom < self.leave_capable:
            self.mode, self.calls_since_flip = "cheap", 0
        # Upgrades are comfort: wait out the dwell and the upper band.
        elif (self.mode == "cheap"
              and headroom > self.enter_capable
              and self.calls_since_flip >= self.min_dwell_calls):
            self.mode, self.calls_since_flip = "capable", 0
        return self.mode
```

The asymmetry is deliberate. A downgrade protects the budget, so it takes effect on the call that triggers it. An upgrade only restores quality, so it can wait for the dwell time.

The gap between the two lines matters more than the exact values. With a single line, spend that hovers at the threshold crosses it on every call. With a gap, the router needs a real change in budget before it flips. The dwell time handles the case where the gap gets crossed again on the very next call.

| Symptom | Likely cause | Fix |
|---|---|---|
| Models alternate on consecutive calls | One threshold, no band | Separate leave and enter thresholds |
| Flips every few calls under steady load | No dwell time | Minimum calls before a flip back |
| Flips track estimates, not spend | Estimate-vs-actual gap | Recompute remaining from the ledger |
| Workers flip at different moments | Mode held in process memory | Persist mode in a shared store |

The last row is where infrastructure comes in. LiteLLM's provider budget routing tracks spend in Redis and resets it when the period expires. ([LiteLLM provider budget routing](https://docs.litellm.ai/docs/proxy/provider_budget_routing)) That's a different mechanism from hysteresis, but it shows where persisted budget state belongs. Wikipedia's deadband article draws a technical line between deadband and hysteresis. Both exist for the same reason: to stop repeated switching when the input is noisy. ([Deadband, Wikipedia](https://en.wikipedia.org/wiki/Deadband))

Routing research already treats the choice as a learned decision with a cost model. RouteLLM (2024) reported cost reductions of more than 2x in some settings without sacrificing response quality. ([RouteLLM, arXiv:2406.18665](https://arxiv.org/abs/2406.18665)) FrugalGPT (2023) reported cascades cutting inference cost by up to 98% while matching the best single LLM. ([FrugalGPT, arXiv:2305.05176](https://arxiv.org/abs/2305.05176)) As far as I could find, neither paper analyzes oscillation at a budget boundary. That stability question is left to the people who ship the router.

For a test strategy that exercises the line without spending money, start with [Test an LLM Router Without Paying for API Calls](https://www.robatdasorvi.com/chapters/building/test-an-llm-router-without-paying-for-api-calls). Sequences that cross the threshold are the cases that matter, so write them on purpose. If you're still deciding whether budgets belong per request or per session, [Per-Request vs Per-Session LLM Budgets in an Agent Loop](https://www.robatdasorvi.com/chapters/building/per-request-vs-per-session-llm-budgets-in-an-agent-loop) covers that scope question first.

## What I Haven't Solved

Baar-Core started after an agent loop left running overnight produced a $47 bill, so its first job is the hard stop. Stability near the line comes second, and two questions there are still open. The first is how a pre-flight router should pick band widths and dwell length when per-call cost estimates are noisy. The second is whether a mid-thread model swap should be surfaced to the user.

My guess is that the next wave of router complaints will be about quality, not cost. Someone will say the assistant got worse midway through a thread. The cost dashboard will look fine. The cause will be a model swap that happened when remaining budget crossed a line nobody was watching. The fix is the same dull hysteresis band, and the people who ship it will say they found it by reading the logs.