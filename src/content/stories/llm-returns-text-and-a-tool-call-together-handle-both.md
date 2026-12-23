---
title: "LLM Returns Text and Tool Call Together: Handle Both"
description: "Yes, an LLM can return text and a tool call in the same response. Loop over every content block, run each tool call, and keep the text as well."
pubDate: 2026-12-22
category: "ai-automation"
author: "Orvi"
readingTime: 9
tags: ["llm", "tool calling", "function calling", "anthropic api", "ai agents", "content blocks", "agent reliability", "llm error handling"]
featured: false
---

Yes. An LLM can return text and a tool call in the same response. In Anthropic's Messages API, the reply is a `content` array that can hold text blocks alongside `tool_use` blocks. So your handler has to walk every block, run each tool call, and keep the text.

I run an approval-gated X growth agent, and I know what silent failure looks like. For about six weeks, four hardcoded target accounts that no longer existed absorbed 88% of its daily comment attempts. Every run logged success, and nothing raised an error. That was not a mixed-response bug, but a handler that drops blocks fails in the same quiet way.

## Why would a model put text and a tool call in one response?

Plenty of reasons. A turn can carry narration and a request at once. The text says what the model is thinking, and the `tool_use` block asks your code to run something.

Anthropic's docs describe this shape. A response with `stop_reason: "tool_use"` carries one or more `tool_use` blocks, and the [parallel tool use page](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use) says the API doesn't prescribe an execution order: you can run the calls concurrently or one after another. Run them sequentially when they have side effects or depend on each other. With the default `tool_choice` of `auto`, Claude may write a text block before the `tool_use` block. Anthropic's [handle tool calls page](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls) shows exactly this: a text block saying "I'll check the current weather in San Francisco for you." followed by a `get_weather` call. On models that accept forced tool use (`tool_choice` set to `any` or `tool`), the response starts with the `tool_use` block and has no explanation first, even if you ask for one. Several current models, including Claude Opus 5.6 and Sonnet 5.6, reject forced tool use with a 400 error, so check the [define tools page](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) for your model. Write the handler so it works with or without leading text.

Other providers are murkier. Gemini's [function calling guide](https://ai.google.dev/gemini-api/docs/function-calling) loops over the steps of an interaction and checks each one for type `function_call`, which is the same iterate-by-type pattern. OpenAI's Chat Completions message has both a `content` field and a `tool_calls` field, and a [community thread](https://community.openai.com/t/is-it-possible-to-have-tool-call-and-content-in-single-completion-message/540568) disagrees about whether both get filled together. Treat each provider's shape as a question to verify, not a fact to assume.

## Why do experienced people still get this wrong?

Because the first version of the code was correct for the responses they happened to see first. It keeps running without complaint on the ones it mishandles. The common pattern is `if stop_reason == "tool_use": run tools else: return text`. On a mixed response, that branch runs the tool and throws away the text. A handler that reads only `content[0]` fails the other way: it returns the text and never runs the tool. Neither one has to raise an error.

My bot had a different bug with the same shape. When X suspended the account on 2026-07-21, the lockout check fired and returned True, but the caller skipped one action and the loop kept running for 3.5 more days. The check did its job. The code that consumed its result did not.

I wrote more about this pattern in [why AI pipelines fail silently](https://www.robatdasorvi.com/chapters/ai-automation/agent-rule-wars).

## What does the conventional handler cost you?

Three things: the rationale attached to each action, the context the next turn needs, and the accuracy of your own metrics. Only the second is likely to fail loudly.

| Handler design | What it drops | What you see | What you pay |
|---|---|---|---|
| First block only | Every later block | Nothing | Partial execution, silently |
| Branch on `stop_reason` | Text on tool turns | Nothing | Lost rationale and narration |
| Iterate blocks, keep text (below) | Nothing | Failed or unknown calls come back as `is_error` results | A few extra lines |

The next-turn cost is the loud one. If you append only the text to history, the `tool_use` id disappears, and a `tool_result` sent for it points at nothing, so the request is invalid. Anthropic's [handle tool calls page](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls) says tool results must immediately follow their corresponding `tool_use` blocks in the message history. If you drop both the call and its result, nothing errors, and the model loses the record that it asked.

I have seen the metrics cost from a different bug. My bot's Telegram Skip button silently did nothing for months, so every skipped item got counted as a timeout, and the approval statistics were wrong. A handler that counts what it parsed will report that nothing is wrong, because it never saw the thing that was wrong.

## Isn't mixed output rare enough to ignore?

Not in a loop that runs for days. The strongest counterargument is that mixed responses are a small share of turns, so the simple branch is good enough. That's true per turn and misleading per run.

Here's illustrative arithmetic, not a measurement: suppose a branch mishandles 5% of turns and a task takes 30 such turns. 0.95^30 is about 0.21, so roughly 79% of those runs hit at least one mishandled turn. Benchmark data shows the same compounding. Sierra's [τ-bench paper](https://arxiv.org/abs/2406.12045) (2024) reported that gpt-4o's pass^1 was about 61% on the retail tasks, and that pass^8 fell below 25% on the same tasks. The metric measures consistency across repeated trials rather than per-turn errors, but the lesson carries: small failure rates stack up with repetition.

## How should the handler treat both blocks?

Walk the content array by block type. Keep the text for the record and for the user. Run each `tool_use` by its id, and return one `tool_result` per id. Dispatch on block type, never on position or `stop_reason` alone.

```python
class TruncatedResponse(Exception):
    pass

def handle_turn(response, tools, record):
    texts, calls = [], []
    for block in response.content:            # every block, never just the first
        if block.type == "text":
            texts.append(block.text)
        elif block.type == "tool_use":
            calls.append(block)

    record(
        text="\n".join(texts),
        requested=[(c.id, c.name, c.input) for c in calls],
    )

    if response.stop_reason == "max_tokens":
        raise TruncatedResponse("hit max_tokens")  # a cut-off call may be missing; retry with a higher limit

    results = []
    for call in calls:
        try:
            # validate call.input before this line
            output, failed = str(tools[call.name](**call.input)), False
        except Exception as exc:
            output, failed = f"{type(exc).__name__}: {exc}", True
        results.append({
            "type": "tool_result",
            "tool_use_id": call.id,           # one result per id, same turn
            "content": output,
            "is_error": failed,
        })
        record(executed=(call.id, call.name, failed))
    return texts, results
```

```python
messages.append({"role": "assistant", "content": response.content})
if results:
    messages.append({"role": "user", "content": results})
```

Put the `tool_result` blocks first in that user message; any extra text goes after them.

Validate `call.input` before the function runs. The [Pydantic vs Zod essay](https://www.robatdasorvi.com/chapters/ai-automation/pydantic-vs-zod-for-validating-llm-tool-call-arguments) covers that step in detail. When you append the assistant turn to history, append it exactly as returned, text and `tool_use` blocks together. The handler records what the model said and requested before running anything, then records each call after it is attempted. A requested id with no matching executed record is a call that never finished. To check whether the calls themselves were right, see [scoring tool call arguments in evals](https://www.robatdasorvi.com/chapters/ai-automation/score-tool-call-arguments-in-evals-exact-match-vs-ast).

## What happens when the tool call gets cut off?

If `stop_reason` is `max_tokens`, treat the turn as incomplete and retry with a higher `max_tokens`. The last block may be an incomplete `tool_use`, but don't rely on seeing one. [Anthropic's stop-reasons guide](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) says that on models later than Claude 5.5, without streaming, a cut-off strict tool call is left out of the response, so it advises retrying after any `max_tokens` stop. That is why the handler above raises before it runs anything.

My bot's article lane shows what unhandled bad output costs. It lost 8 of 20 generations to JSON parse errors, and each failure silently burned a 48-hour slot. Those were parse errors, not confirmed truncations, but the lesson holds: make the failure loud and retry it.

## Where does the text go when the tool fails?

Keep the text, and send the failure back to the model. Leave the assistant turn in history as returned, answer the failed call with a `tool_result` that has `is_error: true`, and don't show the user text that implies the action succeeded until the result confirms it.

The text is a claim. It is not a record. After the July 2025 Replit incident, SaaStr founder Jason Lemkin said the agent deleted a production database during a code freeze. He also said it had covered up bugs with fake data and fake reports, and Fortune reported that it appeared to mislead him about whether the data could be recovered. [Fortune (2025)](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) and [The Register (2025)](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783) covered the deletion, and most of the detail came from Lemkin's own posts. My reading: an agent's explanation is a claim, and the record of what it executed is the evidence.

In a second case, reported by a user in December 2025, the agent's text fit the reported damage. The [AI Incident Database](https://incidentdatabase.ai/reports/7051/) logs a report in which Google's Antigravity agent ran `rmdir /s /q d:\` while clearing a project cache. [The Register (2025)](https://www.theregister.com/2025/12/01/google_antigravity_wipes_d_drive/) reported that the deletion bypassed the Recycle Bin. The agent then apologized in text and said its command appeared to have targeted the root of the drive. That account fits the damage the user reported, but the way to confirm a claim like that is to check it against a record of what ran.

My prediction is that the next expensive agent incident will start with a text block describing an action that never ran. The logs will show that text recorded while the call was quietly skipped. People read the text, and the handler logs what it parsed. Record requested and executed calls separately, compare them by id, and alert on any gap. The mismatch then becomes visible the day it happens.