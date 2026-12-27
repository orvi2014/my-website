---
title: "Hedged LLM API Requests: Cut Tail Latency Within a Budget"
description: "Hedged requests send a second LLM API call only after p85 latency, then cancel the loser. How to set the delay, cap the extra spend and gate the backup call."
pubDate: 2026-12-19
category: "building"
author: "Orvi"
readingTime: 8
tags: ["hedged requests", "LLM API", "tail latency", "p99 latency", "LLM cost control", "agent engineering", "request hedging"]
featured: false
---

Hedged requests cut LLM API tail latency without doubling cost when the second call is sent only after the first passes its 85th-percentile time to first token, and the loser is cancelled. In a simulation on its own probe data, [Folkbench (2026)](https://folkbench.com/en/research/study-02-tail-latency) found that hedging across two different API relays at this trigger added about 15% extra requests and cut p99 latency by 73% to 77% on three models, from a baseline pinned at its 30-second timeout. I have not reproduced that result.

The bill that shows up after a runaway agent loop is the failure everyone notices. The failure nobody notices is the slow reply: the one your p99 dashboard records and nobody files a ticket about.

## Is hedging worth it for LLM API calls?

Usually, yes, as long as your p99 sits far above your median and the call has no side effects. A plain generation request writes nothing to your systems, so a duplicate costs only money. Do not hedge a request that triggers server-side tools with side effects, and execute tool calls only from the winning response.

Dean and Barroso described hedging as one of the tail-tolerance techniques in "The Tail at Scale" ([Communications of the ACM, 2013](https://research.google/pubs/the-tail-at-scale/)). Their point was that large fan-out systems are dominated by their slowest responses. LLM APIs can show the same long tail. Some of the variance comes from prompt and output length, and some from provider-side load that your own code cannot remove.

The arithmetic is unkind. Take an illustrative API with a median time to first token of 300 ms and a p99 of 4 seconds. At 10,000 requests a day, about 100 of them take longer than 4 seconds, more than ten times the median.

## The cost of one call with a timeout and retry

The conventional approach is one call with a long timeout, then a retry when it expires. A stalled request costs the full timeout plus a new call, and the new call can stall too.

Here are illustrative numbers, not measurements: a 4-second timeout, a 300 ms median, and a retry that completes at median speed. [The stalled user waits](/chapters/psychology/the-psychology-of-waiting-why-perceived-wait-time-is-the-only-wait-time-that-matters) about 4.3 seconds. A hedge that fires at a 1.2-second threshold returns in roughly 1.5 seconds, because the backup starts early and runs alongside the first call.

The second hidden cost is the one teams pay to avoid hedging. They move all traffic to a faster, pricier model tier, paying the premium on every call to fix a small slow fraction. A hedge charges the extra only on the slow calls. Choosing a model by deadline is a separate decision, covered in [routing LLM requests by latency budget](https://www.robatdasorvi.com/chapters/building/route-llm-requests-by-latency-budget-not-just-cost).

## How much extra spend does a hedge add?

A p85 trigger adds about 15% extra requests while latency matches the window you measured. If slow calls cost about the same as average ones, that is roughly 15% extra spend with every loser billed in full. It is an estimate, not a ceiling: when the provider slows down, many more calls cross the threshold, so cap hedges separately, for example by refusing backups once they exceed 20% of calls in a rolling window.

| Strategy | Extra calls per 100 requests | Extra spend | Tail effect |
|---|---|---|---|
| Single call, no hedge | 0 | 0% | Baseline p99 |
| Sequential retry after timeout | Only stalled calls | Up to one full call per stall | Adds the timeout to every stalled request |
| Hedge at p85 | About 15 | About 15%, less when losers are cancelled early | Simulated p99 cut of 73% to 77% when the backup goes to a different relay (Folkbench, 2026) |
| Hedge immediately | 100 | 100% | Lowest latency, doubles spend |

The table makes the trigger's importance plain. Hedging immediately is the version that doubles your bill.

## Percentile triggers and caps keep the bill from doubling

A second request does not double the bill in normal conditions, when it waits for a percentile trigger and a cap limits how many backups can fire. The stronger objection is that hedging adds load to the provider and makes the queue worse. The gRPC request-hedging guide addresses this directly: naive implementations "could add significant load," but you can get most of the latency reduction "while increasing load only modestly" ([gRPC, Request Hedging](https://grpc.io/docs/guides/request-hedging)). gRPC also supports throttling hedged RPCs to prevent server overload.

The trigger does most of the work. A backup fires only for requests already in the slowest 15%, so most traffic never sees a second call.

One caveat stays. A cancelled call may still bill its input tokens and any output generated before the cancel. Check your provider's billing for cancelled streams before you assume the loser is free.

## How do you pick the hedge delay?

Set it to the p85 of whichever metric decides your race, for the same model and similar prompt sizes, over a rolling window. Use time to first token if you stream and race the first chunk. Use total response time if you wait for complete responses. A fixed number copied from a blog post, this one included, will be wrong for your traffic.

Set the threshold too low and you hedge most requests, which erases the savings. Set it too high and it fires too late to help. Folkbench's p85 came from its own probes, so yours will differ.

Where the backup goes matters as much as when. Folkbench found that after a tail stall, the chance of the next request on the same relay also stalling rose from 11.19% to 31.25%. Send the backup to a different provider, region or relay when you can, and expect a smaller gain if both calls share one endpoint.

Measure from a client that isn't saturated. arXiv:2605.24217 (2026) argues that Python's global interpreter lock can inflate measured time to first token and time per output token under high concurrency ([arXiv, benchmarking client model](https://arxiv.org/pdf/2605.24217)). A slow benchmark client can make a fast API look like a tail problem.

## A Python hedged request with a budget gate

Start the primary call, wait for the hedge delay, then start a backup only if a local budget gate allows it. When one call returns, cancel the other.

This version waits for complete responses, so hedge_after must be the p85 of total response time. If you use a time-to-first-token threshold, race the first streamed chunk instead; otherwise most normal requests will trigger a backup. Pass a `backup_call` that uses a different provider, region or relay where you have one. Passing the same function twice works, but both calls can then hit the same stall.

```python
import asyncio

async def hedged(primary_call, backup_call, prompt, hedge_after, gate):
    primary = asyncio.create_task(primary_call(prompt))
    done, _ = await asyncio.wait({primary}, timeout=hedge_after)
    if done:
        return primary.result()

    if not gate.allow(prompt):            # local check, no request sent
        return await primary

    backup = asyncio.create_task(backup_call(prompt))
    done, pending = await asyncio.wait(
        {primary, backup}, return_when=asyncio.FIRST_COMPLETED
    )
    for task in pending:
        task.cancel()                     # stop waiting; billing depends on provider
    return done.pop().result()            # no error fallback shown
```

The sketch skips error handling. If the winner raised, `result()` raises too. A production version should fall back to the other task.

The gate is where the budget belongs, and it has to refuse the backup before any request leaves your machine. Baar-Core's router works this way: it estimates cost locally and raises `BudgetExhausted` before the call is made ([Baar-Core](https://github.com/orvi2014/Baar-Core)). The mechanism is described in [pre-flight budget checks](https://www.robatdasorvi.com/chapters/building/why-i-built-hard-spending-caps-for-llm-apis). The sketch above isn't Baar-Core code. The gate is a stand-in for that check. The gate must also reserve the primary call's estimated cost, because both calls can be billed.

gRPC expresses the same policy declaratively. Its `hedgingDelay` sets when the next request is sent, and `maxAttempts` caps requests in flight, with values above 5 treated as 5 ([gRPC docs](https://grpc.io/docs/guides/request-hedging)). For streamed output, the race is decided at the first token, and the losing stream is cancelled there. The [budget-exhaustion stream stop pattern](https://www.robatdasorvi.com/chapters/building/stop-an-llm-stream-mid-response-when-the-budget-runs-out) covers how to close the stream cleanly.

## Measure seven days of latency before you hedge

Record time to first token and total response time for every request for seven days, then compute p50, p85 and p99 for each. As a starting rule of thumb, not a published threshold, consider hedging when p99 is more than four times p50.

Add the budget gate and hedge cap first, then a single hedge at the p85. Then look at a week of the bill before you trust the latency numbers.
