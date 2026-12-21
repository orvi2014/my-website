---
title: "LLM Proxy Drops Streams During Deploy: Graceful Shutdown"
description: "An LLM proxy drops streams during deploys because SIGTERM kills open responses. Drain in-flight streams and size the grace period to your longest generation."
pubDate: 2026-12-21
category: "building"
author: "Orvi"
readingTime: 8
tags: ["llm", "llm proxy", "graceful shutdown", "streaming", "kubernetes", "deployment", "ai agents", "sse"]
featured: false
---

A deploy cuts off streaming requests on an LLM proxy because the orchestrator sends SIGTERM and the process exits, closing sockets mid-response. The fix is to stop accepting new work, drain in-flight streams for a grace period sized to your longest generation, and persist output so a dropped stream can resume.

On 2026-07-21, X suspended the account my bot was running. The lockout check returned True, but the caller skipped one action and the loop kept running for 3.5 more days. The signal was detected; it just never stopped the process. A proxy deploy fails in the opposite direction: the signal stops the process, but nothing accounts for the streams still open. In both cases, receiving the signal is not the same as handling it.

## Why does a deploy cut off a streaming LLM response?

The platform stops the container on a timer that has nothing to do with your generation. Kubernetes sends SIGTERM, waits `terminationGracePeriodSeconds` (30 seconds by default, per the [Kubernetes pod termination docs](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)), then sends SIGKILL. Streams can die at either point: at SIGTERM if the proxy exits without draining, or at SIGKILL if the drain outlasts the grace period. Either way, the client gets a body that ends early.

The timer is the wrong clock for this workload. A [2025 arXiv study on output-length budgets](https://arxiv.org/abs/2504.14350) found, in single-GPU tests with short prompts, that inference latency is almost linearly correlated with the number of output tokens. Production latency also depends on load and batching, but longer answers still take longer. If a 90-second answer has just started when termination begins, a 30-second grace period cuts it off with about 60 seconds left to generate.

A 30-second default is generous for a request that finishes in milliseconds and too short for a response that streams for two minutes.

## Isn't draining with a longer grace period enough?

For short streams, mostly yes. Draining with a longer grace period is the standard fix. The recipe is to handle SIGTERM, fail the readiness probe so the load balancer stops routing new work, let in-flight requests finish, and raise the grace period so they have time to. Envoy's shutdown manager follows this pattern, with a [60-second default drain timeout](https://gateway.envoyproxy.io/docs/tasks/operations/graceful-shutdown) in Envoy Gateway. AWS's classic load balancer defaults to [300 seconds of connection draining](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/config-conn-drain.html) and force-closes whatever remains at the limit.

That recipe is incomplete for LLM traffic, for three reasons.

First, the grace period has to cover the tail, not the median. A [2025 arXiv study of serving workloads (ServeGen)](https://arxiv.org/pdf/2505.09999) reports that reasoning workloads have much longer and more variable outputs than non-reasoning ones. Up to the grace period, your deploy time is set by your slowest stream, and that's the one you can't predict. The same tail drives the case for [hedged LLM requests](https://www.robatdasorvi.com/chapters/building/hedged-llm-requests-cut-tail-latency-within-a-budget).

Second, draining only protects the connections the proxy can see. When the proxy is relaying a provider stream, the generation state lives in the proxy's memory. A drain that waits politely still ends with a process holding state nobody else has.

Third, the status code no longer tells the client the truth. Anthropic's [streaming documentation](https://platform.claude.com/docs/en/api/messages-streaming) says errors such as `overloaded_error` can arrive inside the event stream, after a 200 response has already started. A client that checks only the HTTP status can't tell a graceful end from a broken one.

The strongest counterargument is that resumable streams add too much machinery, and drain-and-wait is good enough for most teams. I agree for generations under about three minutes. Past that, drain-and-wait turns every deploy into a wait for your slowest user, and the wait grows with output length. Resumability is more machinery, but it's the only option that survives a deploy that refuses to wait. [Upstash's writeup on LLM streams](https://upstash.com/blog/resumable-llm-streams) separates the generation from the client connection: a generator writes each chunk to a Redis Stream, and a replaceable consumer reads from it, so a client can reconnect without interrupting the generation. Its sample creates a new consumer group on each connection, which replays the stream from the start. To send only the missed chunks, have the client pass its last received offset.

A chunk store alone does not keep a generation alive. If the proxy process owns the provider connection, its exit ends the relay, and the store can replay only the chunks already saved. To finish the answer, the generation has to run in a worker that the proxy deploy does not restart.

## How long should the grace period be?

Set `terminationGracePeriodSeconds` to your p99 stream duration plus a margin, and cap it at a number your deploy pipeline can tolerate. Past roughly three minutes, stop waiting and hand the rest to a resumable store. The defaults cited here range from 30 to 300 seconds, so check yours against your own p99 instead of assuming it fits.

```yaml
spec:
  terminationGracePeriodSeconds: 180   # p99 stream duration + margin
  containers:
    - name: llm-proxy
      lifecycle:
        preStop:
          exec:
            command: ["sleep", "5"]    # let endpoints drop before draining starts
```

The preStop sleep counts against the grace period, so this pod has about 175 seconds left to drain, not 180. Set the application's drain deadline below that, for example 165 seconds, so the process has time to log and clean up before SIGKILL.

| Stream length (p99) | Strategy | Failure mode |
|---|---|---|
| Under about 20 s | Default drain, default grace | Rare truncation |
| 20 s to 3 min | Drain with grace = p99 + margin | Slow deploys |
| Over 3 min, or unbounded | Separate generation worker, chunk store and client resume | Lost output if the generation worker or store fails |

The three-minute cutoff is my judgment about tolerable deploy time, not a published standard.

## What should the drain code actually do?

It should flip readiness, reject new streams, wait on the in-flight count with a deadline, and then exit. The mistake to avoid is waiting on a bare counter. A handler that never decrements leaves the process alive until SIGKILL arrives.

```python
import asyncio

class Drainer:
    def __init__(self, grace_s: float):
        self.grace_s = grace_s
        self.draining = False
        self.inflight = 0
        self.idle = asyncio.Event()
        self.idle.set()

    def begin(self) -> None:
        if self.draining:
            raise RuntimeError("draining: retry on another replica")
        self.inflight += 1
        self.idle.clear()

    def end(self) -> None:
        self.inflight -= 1
        if self.inflight == 0:
            self.idle.set()

    async def drain(self) -> int:
        self.draining = True  # readiness probe starts failing here
        try:
            await asyncio.wait_for(self.idle.wait(), self.grace_s)
            return 0
        except asyncio.TimeoutError:
            return self.inflight  # streams that will be cut off
```

Wiring it to the signal and to each stream:

```python
import asyncio
import signal

drainer = Drainer(grace_s=165)

async def stream_handler(request, provider_stream):
    drainer.begin()  # raises while draining, so the client retries elsewhere
    try:
        async for chunk in provider_stream:
            await request.send(chunk)
    finally:
        drainer.end()  # runs on normal end, error, or client disconnect

async def main() -> None:
    stop = asyncio.Event()
    loop = asyncio.get_running_loop()
    loop.add_signal_handler(signal.SIGTERM, stop.set)

    server = await start_server(stream_handler)  # placeholder: your framework's startup
    await stop.wait()

    cut_off = await drainer.drain()
    print(f"drain finished, truncated_streams={cut_off}")
    await server.close()  # placeholder: then main() returns and the process exits

asyncio.run(main())
```

`start_server` and `server.close` stand in for your framework's own calls. Some servers, including Uvicorn, install their own SIGTERM handler, so hook the drain into their shutdown path instead of registering a second handler. The readiness endpoint should return 503 whenever `drainer.draining` is true, and the `RuntimeError` from `begin()` should be mapped to a 503 so the client can retry.

The return value matters. The code logs it on every deploy because it is your count of streams still open when the deadline hit. Do not wait for the deadline to save output: write each chunk to the store as it arrives. A drain that finishes but never exits the process is the lockout check again: the signal was detected and nothing stopped.

## What does the client see when the stream dies?

A connection error, a 200 response whose body ends early, or an in-stream error event. The client has to treat all three as failures. A stream that ends without its terminal event failed, whatever the status code says. If the generation runs in a separate worker, the client should reconnect from its last received offset. If it does not, the only choices are to show the partial answer or restart the prompt, and a restart pays for the input and the repeated output again.

A deploy is not the only reason a stream ends early. [Stopping a stream when the budget runs out](https://www.robatdasorvi.com/chapters/building/stop-an-llm-stream-mid-response-when-the-budget-runs-out) is a deliberate cutoff, so send a distinct terminal event for it and the client will not retry it as a failure.

## Will stream resume become the default?

I'd bet on it within two years. I expect major LLM gateways to document resuming a stream from a chunk offset, with drain timeouts moved to a legacy section. That is a prediction, not something the sources above establish.

## Where does noburn fit?

I build [noburn](https://noburn.dev), a pre-flight spending cap for LLM calls, and it is deliberately not a proxy. Its check runs in your own code before the provider request exists, so there's no relayed stream for a deploy to drop. That's a design choice with a cost: the stream-handling problem stays with the proxy you already run.