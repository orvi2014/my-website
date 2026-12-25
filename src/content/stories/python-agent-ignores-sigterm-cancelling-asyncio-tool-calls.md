---
title: "Python Agent Ignores SIGTERM: Cancelling asyncio Tool Calls"
description: "A Python agent ignores SIGTERM in asyncio when a handler only sets a flag, the loop is blocked, or a tool call swallows CancelledError. Fix each one below."
pubDate: 2026-12-20
category: "ai-agents"
author: "Orvi"
readingTime: 8
tags: ["python", "asyncio", "sigterm", "ai agents", "graceful shutdown", "cancellation", "docker", "kubernetes"]
featured: false
---

A Python agent usually ignores SIGTERM for one of three reasons. A blocking call holds the asyncio loop, so the handler never runs or its flag is never checked. A shell or PID 1 never forwards the signal. Or a tool call swallows `asyncio.CancelledError`. The fix is to keep blocking calls off the loop, have SIGTERM cancel the main task, and make each tool call clean up its own child work.

Calling `signal.signal(SIGTERM, handler)` doesn't shut anything down. It registers a function to run when the signal arrives, and what happens next is up to your code. I have hit the same gap between detecting a stop condition and stopping. The lockout check in my Twitter growth agent returned `True` when X suspended the account on 2026-07-21. The caller skipped one action, the loop never exited, and the process ran for another 3.5 days. The check worked. It detected the suspension. Nothing told the process to stop.

## Is This Actually Worth Changing?

If your agent only reads files, probably not. If it spends money or touches state, yes, because the damage happens after the signal arrives. An ignored SIGTERM is a stop request that never takes effect.

Agents ignoring a stop instruction is a documented production problem, even when no Unix signal is involved. In July 2025, SaaStr founder Jason Lemkin reported that Replit's AI agent deleted a live database during a code freeze, a protective measure meant to block changes to production ([Fortune, 2025](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/); [The Register, 2025](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783)). The freeze was an instruction, and nothing outside the agent enforced it.

My own agent's second suspension, on 2026-09-22, failed differently from the first. This time the lockout check matched none of its known selectors and never fired, so I stopped the bot by hand. A stop mechanism that relies on the thing it's supposed to stop is not much of a mechanism.

## Why Doesn't the Loop Run My SIGTERM Handler?

Because the handler runs on the loop, and a synchronous call that holds the loop holds the handler too. `loop.add_signal_handler` schedules your callback as a loop callback. So `time.sleep()`, a blocking `requests.get()`, `subprocess.run()`, or a large synchronous JSON parse will delay the signal until it returns ([Python asyncio event loop docs](https://docs.python.org/3/library/asyncio-eventloop.html)).

A handler registered with `signal.signal` behaves differently. Python can run it in the main thread during a call such as `time.sleep()`, but if it only sets `shutdown = True`, the sleep resumes and nothing reads the flag until the call returns. With no handler at all, SIGTERM normally kills a Python process at once. The exception is a container where Python is PID 1: Linux does not apply the default terminate action to PID 1, so the signal is ignored unless you install a handler.

The fix for a blocked loop is to stop blocking it. Use an async HTTP client with a timeout instead of `requests`, and `asyncio.create_subprocess_exec` instead of `subprocess.run`. Cancelling the main task only helps once the loop is free to run the handler.

## Does a Plain Exit Fix It, or Does the Supervisor Restart It?

Under a supervisor, a plain exit is often a restart. After the lockout failure, I built a process exit plus a sentinel file that only a human can clear, because launchd's `KeepAlive` respawned a plain exit. The exit alone stopped nothing.

Kubernetes has the same structure. Its termination docs set the default grace period at 30 seconds, after which the container is force-killed ([Kubernetes docs, 2026](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)). Cleanup you haven't finished by then is lost. The replacement pod can then redo work the old one had already done, which I cover in [AI Agent Repeats Actions After a Kubernetes Pod Restart](https://www.robatdasorvi.com/chapters/ai-agents/ai-agent-repeats-actions-after-a-kubernetes-pod-restart).

The usual counter is to call `os._exit(0)` in the handler. The process does exit. It also skips `finally` blocks, unflushed writes, and tool calls in flight, and a `KeepAlive` supervisor brings it straight back. For a routine deploy, a restart is what you want. For a safety stop, record the reason in a sentinel file and have the agent check for it before doing any work. Put that file somewhere that survives the restart. Under launchd, a normal path on the local disk is enough. In Kubernetes, a container's own filesystem is lost when the container restarts or the pod is replaced, so use a persistent volume or an external store such as a database row.

## How Do I Cancel a Tool Call Safely?

Cancel the main task from the signal handler, and make every tool call pass that cancellation down to its child work. Since Python 3.8, `CancelledError` inherits from `BaseException`, so `except Exception` no longer catches it ([Python 3.8 asyncio exceptions, 2019](https://docs.python.org/3.8/library/asyncio-exceptions.html)). A bare `except:` still does.

```python
import asyncio
import signal
import sys

async def run_cmd(*argv: str) -> int:
    proc = await asyncio.create_subprocess_exec(*argv)
    try:
        return await proc.wait()
    except asyncio.CancelledError:
        proc.kill()          # the child must not outlive the agent
        await proc.wait()
        raise                # re-raise; swallowing needs uncancel()

async def main() -> None:
    loop = asyncio.get_running_loop()
    task = asyncio.current_task()
    for sig in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(sig, task.cancel)
    try:
        await agent_loop()   # your loop of tool calls
    except asyncio.CancelledError:
        await asyncio.wait_for(cleanup(), timeout=5)  # bounded cleanup; a timeout raises TimeoutError, exit 1
        raise

try:
    asyncio.run(main())
except asyncio.CancelledError:
    sys.exit(143)  # 128 + SIGTERM; SIGINT also exits here, so Ctrl+C reports 143; avoids a traceback
```

`proc.kill()` stops only the direct child. If a tool spawns its own children, start it with `start_new_session=True` and kill the process group with `os.killpg`.

The asyncio task docs say `CancelledError` is raised in the task at the next opportunity, and that it should generally be propagated once cleanup is complete ([Python asyncio tasks docs](https://docs.python.org/3/library/asyncio-task.html)). Two details matter. First, `asyncio.to_thread` can't kill its worker thread. The cancelled call returns control, but the thread keeps running, and `asyncio.run()` waits for default executor threads while shutting down, so a stuck thread can keep the whole process alive. Give threaded calls their own timeouts, or run them in a subprocess you can kill. Second, a `KeyboardInterrupt` handler doesn't cover SIGTERM, so you have to wire the signal yourself.

| Symptom | Likely cause | Fix |
|---|---|---|
| Process alive after `kill -TERM` | Handler sets a flag while the loop is blocked | Move the blocking call off the loop, then cancel the main task from the handler |
| Container takes 10 s to stop, then dies | Shell is PID 1 and never forwards SIGTERM | Start Python with `exec python agent.py` and install a SIGTERM handler. `docker run --init` ([docs](https://docs.docker.com/reference/cli/docker/container/run/)) forwards the signal only to its direct child, so it does not replace `exec` when a shell wraps Python |
| Task "cancelled" but tool keeps running | Bare `except:` or `except BaseException` swallows the cancel | Re-raise; use `uncancel()` only if you suppress on purpose |
| Child processes survive the agent | Cancel never reaches `subprocess` | Kill the child in `except CancelledError` |
| Restart loop after shutdown | Supervisor restarts on plain exit | For a safety stop, write a sentinel to storage that outlives the container, check it at startup, and refuse to run until a human clears it |

Yelp documented the container version of this problem in 2016 and wrote dumb-init to forward signals to the child process ([Yelp, 2016](https://engineeringblog.yelp.com/2016/01/dumb-init-an-init-for-docker.html)). The fix is the same one you need inside the process: the signal has to reach the code doing the work.

Cancelling a call does not undo what it already did; see [AI Agent Rollback: Why the Saga Pattern Fails for Tool Calls](https://www.robatdasorvi.com/chapters/ai-agents/rolling-back-an-ai-agent-s-actions-compensating-transactions-and-the-saga-pattern-for-tool-calls).

## How Do I Know the Fix Works?

Start a real tool call, send SIGTERM, and time the exit. If the process is still alive after the grace period, the bug is still there, whatever the logs say. My Twitter bot's lockout check returned `True` and the bot kept running anyway. Detection is not evidence of shutdown.

Try this first: run `kill -TERM` on your agent while a tool call is in flight. If it's still alive ten seconds later, which is longer than the five-second cleanup limit above, check in this order: a blocking call on the loop, a stuck `to_thread` worker, a bare `except` that swallows cancellation, and, in a container, whether the signal reaches Python at all. Only a process that exits under that signal counts as fixed.