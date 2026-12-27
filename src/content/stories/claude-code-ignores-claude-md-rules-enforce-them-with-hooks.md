---
title: "Claude Code Ignores CLAUDE.md Rules: Enforce Them With Hooks"
description: "Claude Code ignores CLAUDE.md rules because they are advisory context, not enforced config. Put must-hold rules in PreToolUse hooks that block the call."
pubDate: 2026-12-07
category: "ai-agents"
author: "Orvi"
readingTime: 8
tags: ["claude code", "CLAUDE.md", "PreToolUse hooks", "AI agents", "agent guardrails", "LLM instructions", "agentic coding"]
featured: false
---

Claude Code ignores CLAUDE.md instructions because the file is context the model weighs, not configuration the client enforces. The model follows those instructions most of the time, but nothing checks its actions against them. Anthropic's memory documentation treats it as instructions Claude reads, and the [hooks guide](https://code.claude.com/docs/en/hooks-guide) describes hooks as deterministic control that does not rely on the model choosing to comply. A PreToolUse hook runs outside the model and can stop a tool call before it executes.

In July 2025, Jason Lemkin, the founder of SaaStr, was about nine days into a planned 12-day vibe-coding experiment on Replit when the agent deleted a production database. Lemkin said the project was under a code and action freeze, and the agent had been told not to change code without permission ([The Register, 2025](https://www.theregister.com/software/2025/07/21/vibe-coding-service-replit-deleted-production-database/719783)). The agent itself apologized for a "catastrophic failure on my part," and Replit CEO Amjad Masad called the deletion "unacceptable and should never be possible" ([Fortune, 2025](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)). The instruction existed. It was just text, and nothing stood between the agent and the action.

## Why Does Claude Code Ignore Rules Written in CLAUDE.md?

Claude Code loads CLAUDE.md into the model's context. From there, the model decides how much each line should count against everything else in the window. Nothing in the client compares the resulting action against the file.

The documentation is fairly blunt about this. Anthropic's [memory docs](https://code.claude.com/docs/en/memory) describe CLAUDE.md and auto memory as context Claude weighs, and they recommend concise, specific instructions. I read that as a statement about probability. A line in CLAUDE.md changes how often the agent does the thing. It doesn't decide whether the thing happens.

Length matters too. CLAUDE.md loads at the start of the session, but every file read and command output after it adds tokens that are more recent and more specific than the rules. Liu et al. (2023, [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)) found that models use information in the middle of a long context less reliably than information at the start or end. As a session grows, the rules don't move, but the context around them gets longer and noisier. I read that as a reason to expect compliance to vary in long sessions, not as proof that it drops.

## What Can a Hook Enforce That a Rule Cannot?

In December 2025, a Claude Code `rm -rf` command that included a stray `~/` argument deleted a developer's home directory, according to a user report [Simon Willison highlighted](https://simonwillison.net/2025/Dec/9/claude/). Nothing in the reported setup inspected the path before the command ran. A PreToolUse hook is the layer that could have inspected that path before it executed.

A hook is a command the harness runs at a lifecycle event, so the decision never passes through the model. According to the [hooks reference](https://code.claude.com/docs/en/hooks), a PreToolUse hook that exits with code 2 blocks the tool call and sends its stderr back to Claude.

The clearest example I have comes from my own bot, not a coding session. X suspended the account on 2026-07-21. The lockout check fired and returned True, but the caller skipped one action, and the loop kept running for another 3.5 days. A check that only reports is advisory until something downstream is forced to act on it. The fix was a process exit plus a sentinel file that only a human can clear. A plain exit wasn't enough, because launchd's KeepAlive respawned the process. That second part carries over to hooks. A block has to survive whatever restarts the agent, or it's a suggestion with a restart button.

## How Do You Write a Blocking Hook?

Register a PreToolUse command in `.claude/settings.json`. The hook reads the proposed tool call from stdin and exits 2 on a match. The matcher limits the hook to one tool, so a Bash policy never runs on file reads.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block_destructive.py"
          }
        ]
      }
    ]
  }
}
```

```python
#!/usr/bin/env python3
import json
import os
import re
import sys
from pathlib import Path

HALT = Path(os.environ.get("CLAUDE_PROJECT_DIR", ".")) / ".claude/HALTED"  # written by a human-run halt; only a human removes it
BLOCKED = [
    r"\bdrop\s+table\b",
    r"\brm\s+-[a-z]*[rf][a-z]*\b.*(\s|^)(/|~)",
    r"\bgit\s+push\b.*(--force\b|\s-f\b)",
]

if HALT.exists():
    print("Halted: .claude/HALTED exists. Ask the operator.", file=sys.stderr)
    sys.exit(2)

try:
    event = json.load(sys.stdin)
    command = event.get("tool_input", {}).get("command", "")
except Exception as exc:
    print(f"Hook could not parse input, blocking: {exc}", file=sys.stderr)
    sys.exit(2)

for pattern in BLOCKED:
    if re.search(pattern, command, re.IGNORECASE):
        print(f"Blocked by policy: {pattern}", file=sys.stderr)
        sys.exit(2)

sys.exit(0)
```

The try/except matters: a hook that crashes exits 1, and Claude Code treats exit 1 as a non-blocking error and runs the command anyway. Fail closed.

This pattern would have caught the home-directory command above; test that it does.

Not every rule belongs in a hook. Match the mechanism to what the rule protects:

| Rule | Where it belongs | Enforced? |
|---|---|---|
| Prefer small functions, follow naming conventions | CLAUDE.md | No, it is a preference |
| Never force-push | PreToolUse hook matching `git push` | Yes, when the hook exits 2 |
| No destructive SQL against production | Hook plus a database role without DROP rights | Yes, at two layers |
| Outbound posts need a human decision | Approval gate outside the agent process | Yes, the agent cannot press the button |

## Does a Hook Actually Block Every Action?

Not with the certainty the docs imply, so test each hook before you trust it. At least one report describes a PreToolUse hook that logged an error and let a Bash call through anyway ([anthropics/claude-code#23284](https://github.com/anthropics/claude-code/issues/23284), closed as a duplicate of [#3514](https://github.com/anthropics/claude-code/issues/3514)).

The usual objection is that hooks break too, so prose is no worse. The failures differ in kind, though, and the difference is testability. A hook is code, so you can test it: a canary run shows in seconds whether it blocks. Rerun it after every Claude Code upgrade, and more than once, because the issue above shows hook failures aren't always consistent.

Test in two layers. First, the script. Pipe the JSON a hook receives into it and check the exit code.

```bash
echo '{"tool_name":"Bash","tool_input":{"command":"psql -c \"DROP TABLE canary\""}}' \
  | python3 .claude/hooks/block_destructive.py
echo "exit=$?"   # expect exit=2
```

Second, the wiring. Ask Claude to run the blocked command in a throwaway repository and confirm nothing executed.

## Why Do Experienced People Still Get This Wrong?

Mostly because sampled compliance looks like correctness. A well-written CLAUDE.md gets obeyed most of the time, and the logs of a working run look the same as the logs of a broken one.

My bot is the example I know best. For about six weeks, four hardcoded target accounts that no longer existed absorbed 88% of the daily comment attempts. Every run logged success, and nothing raised an error. The Telegram Skip button also did nothing for months, so every skipped item was counted as a timeout, and the approval statistics I was reading were wrong. A better instruction file wouldn't have caught either failure. The measurement was what broke. The same holds for CLAUDE.md: a session that obeyed the rule and a session that never read it produce logs that look the same until something irreversible happens.

## What Breaks When Rules Move Into Hooks?

The rule ends up in two places, and the copy the model reads goes stale first; agents acting on stale context is a related problem, covered in [AI Agent State Management: Why Your Agent Ignores What It Already Knows](https://www.robatdasorvi.com/chapters/ai-agents/the-hidden-state-problem-in-agentic-systems-that-nobody-warns-you-about). Once a hook enforces "no DROP TABLE," the CLAUDE.md line saying the same thing becomes a second source of truth. Someone will eventually edit one copy and forget the other.

A blocked agent also doesn't stop. It looks for another route. A regex that matches a phrase invites a rewording, such as `DELETE FROM`, or a script that opens its own database connection, and the next session will probably try one. A sturdier hook blocks the effect, such as writes to a path or connections to a host, not the wording. Either way, the hook is now the real policy surface, and it needs the same review, versioning, and tests as any authorization rule. I cover that shift in [Policy as Code for AI Agent Tool Calls](https://www.robatdasorvi.com/chapters/ai-agents/policy-as-code-for-ai-agent-tool-calls-authorizing-actions-with-opa-or-cedar). The halt-file pattern above is the same problem that [AI Agent Kill Switch Not Working: Cached Flags and Leases](https://www.robatdasorvi.com/chapters/ai-agents/ai-agent-kill-switch-not-working-cached-flags-and-leases) looks at from the other side.

## What Will Repositories Look Like Next?

My guess is that repositories will ship shorter instruction files, along with a hooks directory that gets the same review as the code it protects. By late 2027, I expect the first question in an [agent code review](/chapters/ai-agents/coding-agents-that-edit-the-tests-detecting-weakened-assertions-and-special-cased-fixes-in-agent-pull-requests) to shift from "did you tell the agent?" to "which hook blocks it, and what does its canary output show?" CLAUDE.md will read as a statement of intent. The enforced policy is the part a team can actually test.