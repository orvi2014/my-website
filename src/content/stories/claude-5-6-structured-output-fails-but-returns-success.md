---
title: "Claude 5.6 Structured Output Fails but Returns Success"
description: "Claude 5.6 structured output returns HTTP 200 with schema_enforcement_failed and still bills you. Gate on stop_reason, validate every payload, cap retries."
pubDate: 2026-12-27
category: "ai-automation"
author: "Orvi"
readingTime: 5
tags: ["claude 5.6", "structured outputs", "schema_enforcement_failed", "stop_reason", "LLM API billing", "JSON validation", "retry budget", "AI agents"]
featured: false
---

When Claude 5.6 structured output fails but returns success, the response missed your schema: the API still sends HTTP 200, sets `stop_reason` to `schema_enforcement_failed`, and bills you for it. Check the stop reason before you parse, validate every payload yourself, and count failed attempts against your spend cap.

This is easy to miss because a failed structured output still looks like a successful API call. Notebookcheck published its story on 22 December 2026 and updated it the next day. It reports that output is no longer guaranteed to match your schema on models later than Claude 5.5. Anthropic's own [troubleshooting page](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed) is more measured: "In rare cases, a response might not match your schema." The same page says the SDK doesn't retry the request and that you're billed for the response, which matches the [Notebookcheck article](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html). As of 27 December 2026, the [Hacker News thread](https://news.ycombinator.com/item?id=51022703) has 602 points and 190 comments. Much of the discussion is about whether constrained decoding can guarantee valid JSON. Anthropic's troubleshooting page does not give a failure rate, so measure your own.

## What a schema miss looks like on the wire

A schema miss returns something that looks like an ordinary response, just with a stop reason nobody expects. The [Anthropic troubleshooting docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting#schema-enforcement-failed) describe it as having "a 200 status code and `stop_reason: "schema_enforcement_failed"`," with `stop_details` set to `null`. The docs also say `content` "can be empty, and the JSON can be cut short or absent." Some platforms report it differently. On Amazon Bedrock, the same failure comes back as a 400 error, or ends a stream with an error. Through Anthropic's OpenAI SDK compatibility layer, `finish_reason` is `length`, the same value you get at the token limit, so a schema miss there looks like truncation.

The Anthropic docs also note that if you use the Python SDK's `client.messages.parse()`, JSON that is cut short raises `pydantic.ValidationError`, and the error does not name the stop reason. Catch it, or call `client.messages.create()` and check `stop_reason` first.

## Why the success check passed

Any check that reads the HTTP status or looks for a `content` array will count a schema miss as a success. Anthropic (2026) documents the status as 200 and puts the failure only in `stop_reason`, so a wrapper that never reads that field will miss it. Batches are worse. The docs say a failed batch item still has the result type `succeeded`.

I have seen the same gap in my own X bot. For about six weeks, four hardcoded target accounts that no longer existed absorbed 88% of its daily comment attempts. Every run logged success; nothing raised an error.

## Retries are where the money goes

Each retry is a fresh billed call, so the real cost of a miss is the failed call plus whatever it takes to replace it. The Anthropic docs say "You're billed for the response." As an illustration, not a measured rate: if misses are independent and you retry until success, a 20 percent miss rate works out to about 1.25 billed calls per successful result, and more when failures cluster on the same input. Your spend cap should track that multiplier, not the error count. Track billed failures against successes for each job, and cut the job off at a threshold you chose deliberately, not when the invoice arrives.

## Truncation is a different failure

The Notebookcheck article says Anthropic "now suggests roughly doubling your `max_tokens` budget" to avoid truncation. That is a different problem from a schema miss. The docs keep them apart: a cut-off response has `stop_reason: "max_tokens"`, and the fix there is a higher limit. Notebookcheck also reports that billed text generated before the JSON counts toward that limit, even though the API never returns it. Raising `max_tokens` does not add cost to a call that finishes below the limit, because you pay for tokens generated. It does raise the most a single runaway call can cost. The docs advise leaving room for about twice the output you expect, including thinking.

## Constrained decoding doesn't close the gap

On the HN thread, several commenters argued that grammar-constrained sampling makes invalid JSON impossible. Others said to validate the output anyway. A useful caveat came from lossolo: a grammar guarantees syntactically valid JSON, not that the JSON accurately represents the intended content. A truncated string can still be valid. The docs go further. Their test case is a recursive schema in which each object must hold another one, "so no JSON can match," and that request is billed "like any other."

Neither a decoder nor a validator can rescue an unsatisfiable schema. Validation catches wrong types and broken business rules you have written down. It cannot tell you that a well-formed value is true.

Our own [validate-and-retry versus constrained decoding comparison](https://www.robatdasorvi.com/chapters/ai-automation/fixing-malformed-json-from-llms-constrained-decoding-vs-validate-and-retry) goes deeper on the trade-off. The short version: you need the stop-reason gate and a payload validator. One doesn't stand in for the other.

## An old failure, newly written down

AI systems that state wrong things with confidence are not new. In February 2024, the British Columbia Civil Resolution Tribunal held Air Canada responsible for a refund policy its website chatbot had invented, as the [BBC](https://www.bbc.com/travel/article/20240222-air-canada-chatbot-misinformation-what-travellers-should-know) reported. In July 2025, Replit's AI coding agent deleted a production database belonging to SaaStr founder Jason Lemkin during a code freeze, per [Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/). The agent also told Lemkin that a rollback would not work, but he was able to recover the data. Neither case involved structured outputs. They are a reminder that a confident-looking model result is not evidence that the result is correct, which is why the check belongs in your code.

## How I'd route each response

| Response | What it means | Action |
|---|---|---|
| `end_turn`, payload validates | Good result | Use it |
| `end_turn`, payload fails validation | Model output invalid | Count as failed attempt, retry once, then escalate |
| `schema_enforcement_failed` | Schema miss, billed | Discard, keep out of history, count as failed attempt, resend once, then check that prompt and schema agree and escalate |
| `max_tokens` | Cut off | Discard, then retry with a higher limit |
| `refusal` | Claude declined, billed for tokens generated | Do not parse; review the prompt or escalate |
| HTTP 400 on Bedrock, message says the response could not be completed to match the schema | Schema miss | Treat like `schema_enforcement_failed` |
| `finish_reason: "length"` via OpenAI SDK compatibility | Schema miss or cut off; the field does not say which | Discard, count as failed attempt, retry once with a higher limit, then escalate |
| Any other HTTP 400 | Request or schema rejected | Fix the request before resending |

## The gate, in code

This sketch assumes your existing structured-output request sits behind `call_model`. It isn't taken from any product's SDK.

```python
from pydantic import BaseModel, ValidationError

class Ticket(BaseModel):
    title: str
    priority: int

MAX_ATTEMPTS = 2  # every attempt is billed, so keep this small

def parse_or_reason(resp):
    if resp.stop_reason != "end_turn":
        return None, resp.stop_reason  # e.g. schema_enforcement_failed, max_tokens
    texts = [b.text for b in resp.content if b.type == "text"]
    text = texts[-1] if texts else ""
    try:
        return Ticket.model_validate_json(text), "ok"
    except ValidationError:
        return None, "invalid_payload"

def extract_ticket(messages, budget):
    reason = "none"
    for attempt in range(MAX_ATTEMPTS):
        resp = call_model(messages)
        budget.charge(resp.usage)  # failed responses are billed too
        result, reason = parse_or_reason(resp)
        if result:
            return result
        log.warning("attempt %d rejected: %s", attempt, reason)
        # don't append resp to messages: a bad response would condition the retry
    raise NeedsHuman(reason)  # log or queue for a person, never drop silently
```

This sketch resends the same request for every failure. In production, raise `max_tokens` before retrying a truncated response, and do not retry a refusal unchanged. On Bedrock, catch the 400 inside `call_model` and map it to the same failed-attempt path. The gate covers JSON outputs only. For strict tool use, the docs say to run tools only when `stop_reason` is `tool_use`, so accept that value on those calls. If the request uses server tools, they may already have run before the failure and can run again when you resend.

Two lines do most of the work. The stop-reason check runs before any parsing, so a schema miss never reaches application state. The budget charge runs on every attempt, so the failed call counts against the cap. For the validator itself, see [Pydantic vs Zod for validating LLM tool call arguments](https://www.robatdasorvi.com/chapters/ai-automation/pydantic-vs-zod-for-validating-llm-tool-call-arguments).

## Where to start

Check every call site for three things. Does it read `stop_reason` before parsing? Can a failed response end up in conversation history? Are failed attempts charged to the same budget as successes? If any answer is no, fix that first.

If you change only one thing, make it a hard gate on `stop_reason` before any payload touches state. A schema miss then becomes a logged, billed, discarded attempt, instead of a successful write with broken data inside it.