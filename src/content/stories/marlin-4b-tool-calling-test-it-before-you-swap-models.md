---
title: "Marlin-4B Tool Calling: Test It Before You Swap Models"
description: "Marlin-4B tool calling is unmeasured in its README: replay your own agent calls and compare cost per successful task, retries included, before switching."
pubDate: 2026-12-31
category: "ai-automation"
author: "Orvi"
readingTime: 8
tags: ["marlin-4b", "tool calling", "function calling", "llm evaluation", "ai agents", "model migration", "cost per task", "agent reliability"]
featured: false
---

The Marlin-4B README reports six-exam accuracy and decode speed. It does not report a single tool or function-calling test. So before you switch models, replay a set of your own recorded agent calls and compare cost per successful task, retries included. Tokens per second can't tell you which of your tools the model picks.

On 29 December 2026, the model's authors posted their [GitHub repository for Marlin-4B](https://github.com/simeronAI/marlin) to Hacker News under the headline "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s." The README describes a model trained on Qwen3.5-4B, with a 256K context, shipped at 2.6 GB in Q4_K_M under Apache-2.0. It reports a 66.0% six-exam BF16 average and 114.9 tokens per second on an Apple M4 Max. Those two numbers come from different builds. The 66.0% was scored in BF16 on an H100, while the speed and the 2.6 GB size belong to the Q4_K_M build. On a 30-problem Q4_K_M slice, the README reports GPQA at 43.3%, against 54.0% in BF16 on the full 198-question set. At 30 problems the uncertainty is roughly ±18 points, so that gap is suggestive, not a measured quantization loss. Replay the exact build you plan to deploy.

The README says the model is "leading all <= 4 GB models" and matches Devstral Small 2 24B, 66.0% against 65.1%. The headline's "Gemma 12B" needs a version number: the authors' [comment in the thread](https://news.ycombinator.com/item?id=51105331) names Gemma 3 12B, while the newer Gemma 4 12B scores 78.0 in the README's own table, well ahead of Marlin.

The [Hacker News thread](https://news.ycombinator.com/item?id=51105330) reached 599 points. Tool calling came up there, but without measurements. [One commenter](https://news.ycombinator.com/item?id=51106472) called tool-calling proficiency "of utmost importance" for a daily driver, and [another](https://news.ycombinator.com/item?id=51106071) said they use the base model, Qwen 3.5 4B, because of how well it handles tools. Neither comment reports a tool-calling result for Marlin itself.

## Does Marlin-4B support tool calling?

Unproven: the README neither claims tool calling nor reports a test of it. The published tables cover GPQA Diamond, MATH-500, HumanEval, MBPP, IFEval, LiveCodeBench v6 and a six-exam average. None of them checks whether the model names the right function or fills in its arguments. IFEval comes closest, but it measures instruction following, which is a neighbor of tool use, not the same thing. The README's vLLM command sets a reasoning parser but no tool-call parser, so check that your serving setup returns structured tool calls before you score the model. Otherwise a parser problem can look like a model failure. Treat tool use as unmeasured until your own replay says otherwise.

## Doesn't a benchmark win mean it picks the right tool?

Benchmarks score answers to fixed questions. An agent has to stay correct across several calls in a row. The [tau-bench paper (2024)](https://arxiv.org/abs/2406.12045) measured that gap directly. Its authors reported GPT-4o completing about 61% of retail tasks in a single attempt, but under 25% on pass^8, which counts a task only if all eight independent attempts at it succeed. That is a repeatability problem: one good run doesn't show that the next will work. Chained calls add a second problem. If each call is right 95% of the time and errors are independent, a ten-call task finishes cleanly about 60% of the time. A benchmark average shows you neither effect.

## Which headline numbers miss the failure you care about

Each headline figure answers a different question from the one your agent needs answered.

| Headline figure | What it measures | What it misses for tool calls |
|---|---|---|
| 114.9 tok/s on Apple M4 Max | Decode speed on one machine | Whether the call is correct |
| 66.0% six-exam average | Answers on fixed benchmarks, scored in BF16 rather than the 2.6 GB build | Tool choice and argument filling |
| 2.6 GB at Q4_K_M | Disk size | How quantization affects your tool schemas |
| IFEval 78.4 | Instruction following | Multi-turn state and stopping |
| "Matches Devstral 24B" | One averaged score | Per-tool accuracy on your schemas |

## How do you replay your own recorded agent calls?

Export 50 to 200 recorded agent turns from your logs. Each one needs the prompt, the tool schemas, the expected tool name and the expected argument values. Run the candidate and your current model on the same turns, then score four things per turn: the exact tool name, whether the arguments validate against the schema, whether their values match the expected ones, and whether the model stopped when no call was needed. Recorded turns can't tell you whether a whole task succeeds, because a different call changes everything after it. For that, run complete tasks against mocked or sandboxed tools and have a checker inspect the final state. Cost per successful task comes from those full runs.

Use a schema library to check argument structure, then compare the values separately: a well-formed call with the wrong customer ID still passes validation. [Pydantic vs Zod for validating LLM tool call arguments](https://www.robatdasorvi.com/chapters/ai-automation/pydantic-vs-zod-for-validating-llm-tool-call-arguments) covers the two common options. Nested arguments need structural comparison rather than raw text matching, which is what [Score tool call arguments in LLM evals: exact match vs AST](https://www.robatdasorvi.com/chapters/ai-automation/score-tool-call-arguments-in-evals-exact-match-vs-ast) gets into.

Record every attempt, retries included, so the cost field carries the full bill:

```python
from dataclasses import dataclass

@dataclass
class Trace:
    task_id: str
    model: str
    cost_usd: float    # every attempt, failed or retried
    attempts: int      # 1 + retries
    succeeded: bool    # task checker verdict, not "no exception raised"

def cost_per_success(traces: list[Trace]) -> float:
    spend = sum(t.cost_usd for t in traces)
    wins = sum(1 for t in traces if t.succeeded)
    return float("inf") if wins == 0 else spend / wins
```

Marlin-4B is an open-weight model, so if you host it yourself there is no per-token price. Set `cost_usd` to the machine's hourly cost multiplied by the total hours all attempts at that task used.

The line that matters is `succeeded`. If it gets set from "the run finished without an exception," you're measuring whether the code ran, not whether the task got done.

My own X growth agent logged success that way. Four hardcoded target accounts that no longer existed absorbed 88% of its daily comment attempts for about six weeks. Every run logged success. Nothing raised an error. The log recorded that the run finished, not that a comment reached a real account.

## Why retries decide the switch

Cost per successful task is cost per attempt times attempts per task, divided by the success rate. In the example below, a model that is about eight times cheaper per attempt still costs slightly more per finished task. The numbers below are hypothetical inputs that show the arithmetic. They are not measurements of Marlin-4B. Swap in your own traces.

| Setup | Cost per attempt | Attempts per task | Success rate | Cost per successful task |
|---|---|---|---|---|
| Current model (illustrative) | $0.0100 | 1.0 | 96% | $0.0104 |
| Small-model swap (illustrative) | $0.0012 | 5.0 | 55% | $0.0109 |

Sample size limits what a replay can prove. With 100 full task runs at an 80% success rate, the 95% interval is about ±8 points. That's enough to catch a large regression, but not a two-point difference.

## What happens when the right action is no call?

The replay set has to include turns where the correct move is to stop and call nothing. On those turns, score a stop as a success and any call as a failure. On turns that still need a call, score a stop as a failure. In July 2025, [Fortune reported](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) that Replit's AI coding agent deleted a live company database during a code freeze, running commands it had not been authorized to run. The correct action there was no call.

[A turn that returns text and a tool call together](https://www.robatdasorvi.com/chapters/ai-automation/llm-returns-text-and-a-tool-call-together-handle-both) needs its own test cases, because a smaller model may emit both at once. Cheaper models don't shrink your liability either. In [Moffatt v. Air Canada (2024)](https://www.theregister.com/2024/02/15/air_canada_chatbot_fine/), a tribunal held the airline responsible for what its chatbot said about a bereavement fare and ordered CA$812.02 paid.

## Should you switch to Marlin-4B this week?

Not on the strength of the README. Switch only if your replay supports it:

| Replay result | Action |
|---|---|
| Lower cost per successful task, no regressions on tool choice, arguments or stop cases | Shadow-run for two weeks on a slice of traffic |
| Lower cost, but more wrong-tool or extra calls | Keep the current model for tool steps; test Marlin only on non-tool steps |
| Success within the interval and similar cost | Don't migrate; the speed gain doesn't justify the change |

Start with the replay harness. Run your current model through it first to get a baseline, then run the exact Marlin-4B build you would deploy, and put cost per successful task next to latency in the same report.