---
title: "asyncio.gather Loses Tool Results When One Call Fails"
description: "asyncio.gather's default raises the first error and drops every other tool result. Use return_exceptions=True or wrap each call so all results survive."
pubDate: 2026-12-27
category: "ai-automation"
author: "Orvi"
readingTime: 5
tags: ["asyncio", "python", "tool calling", "ai agents", "error handling", "concurrency", "llm agents"]
featured: false
---

asyncio.gather raises the first exception and throws away the results of every other call in the batch. The siblings don't get cancelled by default. They keep running, but unless you kept references to their tasks, their outputs are gone and the agent never learns which tools worked. The fix is to wrap each call so an error becomes a tool result instead of an exception.

Claude Code users have hit a related failure with a different mechanism. In a May 2026 bug report, one `grep` that matched nothing exited 1 and caused 26 sibling calls in a 27-call batch to be cancelled ([Claude Code issue #64346, May 2026](https://github.com/anthropics/claude-code/issues/64346)). Those siblings came back marked as cancelled, and the reporter says the model misread that as a broken shell. Default gather does the reverse: the siblings keep running, but their results never reach the model. In both cases one failed call costs you the rest of the batch.

## Does asyncio.gather cancel the other tasks when one fails?

No. By default the siblings keep running, and the caller gets only the first exception. The [Python asyncio documentation](https://docs.python.org/3.14/library/asyncio-task.html) says that without `return_exceptions=True`, the first exception propagates to the awaiting task and the remaining awaitables are not cancelled. They are not guaranteed to finish, though: if the exception ends your `asyncio.run()` call, the tasks still pending are cancelled on shutdown.

That detail is the center of the whole failure. The orphaned calls still run. If a write succeeds in a sibling, it happens, but the code that would have recorded the result has already been unwound by the exception.

## Why is gather's default wrong for agent tool calls?

`await asyncio.gather(*calls)` is the obvious way to run a batch, but its default suits a page that fetches three URLs and should fail if any fetch fails. An agent batch is a different contract. Each `tool_use` block is a promise the model made, and the next turn needs a matching result for every one of them.

Anthropic's [parallel tool use documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use) describes returning all tool results together in one user message, so the results have to exist before the turn can continue. A gather that drops results makes that impossible. The same pairing problem shows up in [LLM Returns Text and Tool Call Together: Handle Both](https://www.robatdasorvi.com/chapters/ai-automation/llm-returns-text-and-a-tool-call-together-handle-both), where the response shape is the part developers forget.

The uncomfortable part is that a sibling's side effect may already have happened by the time you see the exception. Read the code and it looks like error handling. Run it and it's data loss with a stack trace.

## Does return_exceptions=True fix it?

Yes, for the lost-results problem, as long as you check every item in the returned list. With the flag set, exceptions come back as list items instead of being raised, so the other results survive.

The flag has its own history. CPython issue [bpo-32684](https://www.python.org/pipermail/python-bugs-list/2018-May/368690.html) (2018) reported that `gather(..., return_exceptions=True)` swallowed cancellation of the gather itself. The fix made that cancellation propagate no matter what the flag said. A 2020 docs change ([bpo-37703](https://www.python.org/pipermail/python-checkins/2020-July/166719.html)) then clarified that, with `return_exceptions=False`, cancelling a gather after it has already raised does not cancel the awaitables still running.

The counterargument is that the flag is documented, so using it is just correct. That only holds if the caller branches on every item. An exception object left in the list gets serialized into a tool result as if it were output, which is a second silent failure stacked on the first. The flag removes the crash and leaves the sorting to you.

## Is TaskGroup the safer replacement?

Not for independent tool calls. `asyncio.TaskGroup`, added in Python 3.11, cancels unfinished sibling tasks when one fails and raises an `ExceptionGroup` on exit, per the [asyncio task documentation](https://docs.python.org/3.14/library/asyncio-task.html).

Its appeal is that nothing fails quietly, and that's true. It's also beside the point. Unfinished siblings are cancelled mid-flight, so their results never exist. Siblings that already finished can still be read from their Task objects, but the `ExceptionGroup` contains only the failures, so you have to collect those results yourself. If each call is wrapped so ordinary errors never escape, TaskGroup works as well as gather. Loud is not the same as recoverable.

## What does the model see when a result disappears?

Nothing, until your error handler decides what to send. The exception unwinds before the results message is built. Anthropic's API expects one `tool_result` for every `tool_use`, so you cannot just omit the missing ones. If the handler reports the whole batch as failed or restarts the turn, the model never learns that some calls succeeded. The model may reason about the failed call, retry the whole batch, or re-run a write that already succeeded in a sibling. That last one matters most. The result is a duplicate action, not a missing number.

Silence like this isn't unique to gather. I build and run an approval-gated X (Twitter) growth agent. Its long-form article lane lost 8 of 20 generations to JSON parse errors, and each failure quietly burned a full 48-hour slot. For about six weeks, four hardcoded target accounts that no longer existed soaked up 88% of comment attempts, and every run logged success. Neither involved gather. In both, work was lost and nothing raised an alarm. When X suspended the account in July 2026, the bot's lockout check returned True, but the caller skipped only one action and the loop kept running for 3.5 more days. A correct signal got dropped by the caller, which is the same shape as a result dropped by gather.

Multi-step agents hit this too when a mid-run failure invalidates later calls. That case is covered in [API Pagination Cursor Expired Mid-Run in an Agent Tool](https://www.robatdasorvi.com/chapters/ai-automation/api-pagination-cursor-expired-mid-run-in-an-agent-tool). The working rule is that every call has to produce a result, success or failure, before anything else touches the batch.

## What would have prevented it?

A per-call wrapper that turns every outcome, exceptions included, into a tool result. It keeps gather and removes the propagation problem for ordinary errors, because every `Exception` is converted before it leaves the call. `asyncio.CancelledError` is deliberately not caught, so cancelling the batch still works, but a tool that raises it itself will still break the batch. Each element is one `tool_use_id` with either content or an error flag, so the model gets exactly one result for each call it made.

```python
import asyncio
from dataclasses import dataclass

@dataclass
class ToolOutcome:
    tool_use_id: str
    content: str
    is_error: bool = False

async def run_one(call) -> ToolOutcome:
    try:
        # dispatch is your tool router; cancellation (BaseException) still propagates
        return ToolOutcome(call.id, await dispatch(call.name, call.input))
    except Exception as exc:
        return ToolOutcome(call.id, f"{type(exc).__name__}: {exc}", is_error=True)

async def run_batch(calls):
    outcomes = await asyncio.gather(*(run_one(c) for c in calls))
    return [{"type": "tool_result", "tool_use_id": o.tool_use_id, "content": o.content, "is_error": o.is_error} for o in outcomes]
```

The wrapper does not handle a call that hangs, because gather waits for every call. Put a timeout inside the `try`, for example `asyncio.wait_for(dispatch(call.name, call.input), timeout=30)`, so a timeout also becomes an error result. A timed-out write may still have gone through, so say that in the error text.

| Pattern | One call raises | Sibling results | Model learns about siblings |
|---|---|---|---|
| `gather()` default | Raised to caller | Still run, then discarded | No |
| `gather(return_exceptions=True)` | Returned as a list item | Kept | Only if every item is checked |
| `TaskGroup` (3.11+) | Unfinished siblings cancelled, failures raised as `ExceptionGroup` | Finished ones readable from Task objects, the rest cancelled | Only if you read each Task yourself |
| Per-call wrapper | Becomes a `tool_result` with `is_error` | Kept | Yes, for every `tool_use_id` |

If you want proof in production rather than trust in the code, trace each batch and count its results against its calls. [Langfuse vs Phoenix vs LangSmith for Agent Traces](https://www.robatdasorvi.com/chapters/ai-automation/langfuse-vs-arize-phoenix-vs-langsmith-choosing-an-llm-observability-tool-for-agent-traces) compares tools that make that count visible. Alert whenever a batch records fewer results than calls.