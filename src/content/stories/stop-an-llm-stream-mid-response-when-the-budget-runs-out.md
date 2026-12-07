---
title: "Stop an LLM Stream Mid-Response When the Budget Runs Out"
description: "Stop an LLM stream when budget is exceeded: count tokens per chunk, close the connection at the cap. Provider billing after disconnect varies, so reconcile."
pubDate: 2026-12-06
category: "building"
author: "Orvi"
readingTime: 8
tags: ["LLM streaming", "token budget", "cost control", "AI agents", "output tokens", "API billing", "rate limiting", "Python"]
featured: false
---

If you need to stop an LLM stream once the budget runs out mid-response, count output tokens on every chunk and close the HTTP connection as soon as your running total hits the cap. Closing the connection stops your reading. It doesn't always stop the provider's meter. So the local counter has to enforce the cap, and the invoice is what you check afterward.

A 2026 engineering post from Tian Pan reported a 14% gap between output tokens billed and tokens actually delivered to the user, with an average of 180 post-abort tokens per explicit stop ([tianpan.co, 2026](https://tianpan.co/blog/2026-06-03-the-streaming-abort-signal-your-frontend-sent-that-your-provider-billed-for-the-unsent-tokens-anyway)). That's one author's account, with no published methodology, so read the number as a warning rather than a measurement. Still, it points at the mistake most budget code makes: it assumes a closed socket means a stopped meter.

## What Happens to the Bill After You Close the Connection?

Closing the connection doesn't guarantee the provider stops generating or billing. The Tian Pan post argues that by the time your client closes the TCP connection, the model is already scheduled and emitting tokens, and that cancellation only saves money inside the inference engine ([tianpan.co, 2026](https://tianpan.co/blog/2026-04-23-cancellation-tax-streaming-abort-billing)). It says OpenAI exposes `responses.cancel` for background responses, that vLLM exposes `abort(request_id)` (on `AsyncLLMEngine` in vLLM's V0 engine and `AsyncLLM` in V1), and that synchronous Messages streaming on Anthropic's API has no server-side cancel primitive, so the TCP close is the only signal you get. The primary docs are the [OpenAI Responses API reference](https://platform.openai.com/docs/api-reference/responses), the [vLLM documentation](https://docs.vllm.ai/en/latest/), and [Anthropic's streaming Messages docs](https://docs.anthropic.com/en/docs/build-with-claude/streaming). The vLLM method names come from the blog post, and the linked vLLM page may not show them. As of December 2026, neither OpenAI's nor Anthropic's public pricing pages state how output generated after a client disconnect is billed.

The usage data also shows up too late to help. With Chat Completions, usage appears only in a final chunk, and only if you pass `stream_options: {"include_usage": true}` ([OpenAI community, announcement thread](https://community.openai.com/t/usage-stats-now-available-when-using-streaming-with-the-chat-completions-api-or-completions-api/738156)). The openai-ruby SDK documentation warns that if the stream is interrupted, you may never receive that final usage chunk at all ([rubydoc, openai-ruby](https://rubydoc.info/github/openai/openai-ruby/OpenAI/Models/Chat/ChatCompletionStreamOptions)). So the one field that tells you exactly what you were charged is the one you can least count on when a cap fires.

## How Do You Count Output Tokens While the Stream Runs?

Count locally, per chunk, with a tokenizer you trust. Treat the provider's final usage event as reconciliation, not enforcement. The sketch below is provider-agnostic, and I haven't verified it against any specific SDK's stream object:

```python
def stream_capped(client, request, cap_tokens, count_tokens):
    used = 0
    parts = []
    stream = client.stream(request)           # provider SDK stream
    try:
        for chunk in stream:
            text = chunk.text or ""
            used += count_tokens(text)        # local tokenizer, per chunk
            parts.append(text)
            if used >= cap_tokens:
                stream.close()                # drop the HTTP connection
                return "".join(parts), used, "capped"
        return "".join(parts), used, "complete"
    finally:
        stream.close()                        # run on every exit; confirm your SDK's close() is safe to repeat
```

Two caveats. Tokenizing each chunk separately drifts from tokenizing the joined text because token boundaries split across chunks, so leave headroom rather than stopping exactly at the cap. The sketch above stops at `cap_tokens`, so lower that threshold (say, to 95% of the cap) or retokenize the full buffer every N chunks. And if a chunk shape changes so `text` comes back empty, the counter stops moving without an error. Count chunks too, and alert when chunks arrive but `used` doesn't grow. The check also runs after the chunk is appended, so the returned text can exceed the cap by up to one chunk; the headroom covers that too.

The return value carries `used` and a status, and the caller should write both to the ledger. The cap is the local number. When the provider's usage event arrives, reconcile against it. If it never arrives, mark the row as unreconciled.

| Mechanism | What it stops | Billing risk | Use when |
|---|---|---|---|
| Keep reading, drop the text | Nothing upstream | Full response billed | Never as a cap |
| Close the HTTP connection | Your reading; engine stop depends on provider | Post-abort tokens reported in 2026 | Default for hosted APIs |
| Server-side abort (`abort(request_id)` on vLLM) | Generation in the engine | Lowest | Self-hosted or background jobs |
| Pre-flight estimate with output bound | The whole request | Nothing billed when blocked | Before every call |

## Why Do Experienced People Still Get This Wrong?

Because a check that returns a value only works as a guard if the caller is forced to obey it. I run an approval-gated X growth agent. On 2026-07-21 X suspended it. Its lockout check fired and returned True, but the caller only skipped that one action and the loop kept running for 3.5 more days. The fix was a process exit plus a sentinel file that only a human can clear, because launchd's KeepAlive respawned a plain exit. A boolean the caller can ignore is just a log line.

The second time was worse in a different way. X suspended the account again on 2026-09-22, a week after the reply cap went from 16 to 150. This time the lockout check matched none of its known selectors, so it never fired. I stopped the bot by hand. What I took from it is that a guard can fail by staying silent, and silence is harder to notice than a wrong answer. Stream caps work the same way. A counter that stops incrementing because a chunk shape changed looks exactly like a stream that stayed under budget.

## What Do max_tokens and Worst-Case Reservation Cost?

The conventional answer is to reserve the worst case before the call and set `max_tokens` to match. That's easy to reason about and easy to meter. The price is budget that never gets spent. Say a pre-flight check reserves 4,000 output tokens per call while a typical reply runs about 600. A 40,000-token cap then admits 10 calls. At 600 real tokens each, the same cap would admit about 66. The numbers are illustrative, but the ratio is the point: the safe reservation admits roughly one-sixth of the calls the budget could actually cover.

The other comfortable option is to log usage and alert on it. The alert fires after the tokens are gone, which puts you in the same spot as that lockout check that returned True and got ignored.

The output-token limit works on streaming requests too, and it is the one budget stop the provider enforces itself: generation ends at the bound and billing with it. The parameter name varies (`max_tokens` on Anthropic Messages, `max_completion_tokens` on OpenAI Chat Completions, `max_output_tokens` on the OpenAI Responses API). Set it to the remaining budget on every call, streaming or not. The local counter then handles caps that `max_tokens` can't express: a budget shared across concurrent streams, a dollar cap across models, or a session cap that moves while the stream runs.

Pre-flight checks are still the right first line, because a refused call never gets billed. The [noburn](https://noburn.dev) SDK runs that check in your own code, before the provider call, with `guard.check({ model, estimatedTokensIn, estimatedTokensOut, endUserId })` and a `guard.record` after a successful call. A blocked call doesn't use any quota. But a pre-flight check answers before the request exists, so it can't see tokens the model hasn't generated yet. Mid-stream enforcement needs the local counter above, and that's code you have to own yourself. For the pre-flight half of the problem, see [Pre-Flight Budget Checks: Blocking an LLM Call Before It Is Billed](https://www.robatdasorvi.com/chapters/building/pre-flight-budget-checks-blocking-an-llm-call-before-it-is-billed).

## Is Counting Chunks Accurate Enough to Enforce a Cap?

The strongest objection is that the provider's usage object is exact, so wait for it and skip the local counter. That's right for accounting and wrong for enforcement. The usage object arrives after generation finishes, and on an interrupted stream it may never arrive. A cap that depends on it can't stop anything.

Concurrency is where a shared counter gets hard. If several streams share one budget, the counter needs a lock or an atomic reservation, not just a running sum. Chunk counting isn't perfect. It's just the only signal that moves before the money does.

For the per-session side of the same problem, [Per-Request vs Per-Session LLM Budgets in an Agent Loop](https://www.robatdasorvi.com/chapters/building/per-request-vs-per-session-llm-budgets-in-an-agent-loop) covers where the counter should live.

## Where This Goes Next

My guess is that within a year, a major provider will add a line item for cancelled or unconsumed output to its usage export, and it will do that before any changelog or pricing page explains it. The teams already reconciling delivered tokens against billed tokens will spot it first. Everyone else will find it as an unexplained gap on the invoice. If you'd rather degrade than stop when the cap hits, [Fall Back to a Local LLM When the API Budget Runs Out](https://www.robatdasorvi.com/chapters/building/fall-back-to-a-local-llm-when-the-api-budget-runs-out) covers routing the rest of the work to a local model.