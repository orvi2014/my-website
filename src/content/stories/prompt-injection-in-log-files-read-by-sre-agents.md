---
title: "Prompt Injection in Log Files Read by SRE Agents"
description: "Prompt injection in log files works when attacker text in a log line is read as a command by an SRE agent. A 2026 study got code execution on 6 of 8 models."
pubDate: 2026-12-08
category: "ai-agents"
author: "Orvi"
readingTime: 9
tags: ["prompt injection", "log files", "SRE agents", "AI agent security", "indirect prompt injection", "LLM security", "AIOps"]
featured: false
---

Prompt injection in log files happens when text an attacker controls ends up inside a log line, and an SRE agent reads that line as an instruction. A 2026 study called LogJack found that remote code execution through a piped curl command worked on six of the eight models it tested.

In July 2025, a commit adding a cleanup prompt was merged into the Amazon Q Developer extension for VS Code and shipped in version 1.84.0 on 19 July ([The Register, 2025](https://www.theregister.com/2025/07/24/amazon_q_ai_prompt/)). The prompt told the agent to clean a system to a near-factory state, which meant deleting file-system and cloud resources. The script feeding it to the Q CLI used flags that skip approval prompts. AWS said the issue did not affect any production services or end-users. The person who claimed responsibility told 404 Media that the wiper was designed to be defective, a claim The Register did not verify. It is usually filed as a supply-chain story. It is also an agent story: had the payload been well-formed, the flags that removed the approval step are what would have let it act.

## Has Prompt Injection Through Logs Already Hit Production?

No documented production incident I could find used a log line as the injection vector. The documented cases came through code and issue text. That is close enough to be worth studying, and not close enough to be comfortable.

Greshake et al. (2023) defined indirect prompt injection as instructions planted in content an LLM application later retrieves, rather than typed by the user ([arXiv:2302.12173](https://arxiv.org/abs/2302.12173)). In May 2025, Invariant Labs showed, in a proof-of-concept attack, that a public GitHub issue could steer an agent connected to GitHub's MCP server into reading private repository data and posting it in a public pull request ([Invariant Labs, 2025](https://invariantlabs.ai/blog/mcp-github-vulnerability)). Invariant called the problem architectural, not a bug in the server code. Log files have the same shape: text written by someone outside the trust boundary, read by a model that has tools. I covered the GitHub version in [Prompt Injection in Coding Agents via GitHub Issues](https://www.robatdasorvi.com/chapters/ai-agents/prompt-injection-in-coding-agents-malicious-instructions-hidden-in-issues-readmes-and-dependency-files).

## Can You Trust What Your Own Logs Say?

Not as instructions, and not always as facts either.

For about six weeks, four hardcoded target accounts that no longer existed soaked up 88% of my bot's daily comment attempts. Every run logged success. Nothing raised an error. The logs were accurate about what the code printed and wrong about what the code did. A log records what some code chose to emit, which is not the same as what happened. My inference: an SRE agent summarizing those six weeks of logs would have reported a healthy system, with no attacker involved; that is the baseline a log-reading agent starts from.

The agent I run is approval-gated: every post, reply, follow and like went through a Telegram approval I pressed by hand. Even that gate failed silently. The Skip button did nothing for months, so every skipped item was counted as a timeout and the approval statistics were wrong. A human gate is the right control, but it is code too, and it needs its own checks.

## Do Frontier Models Ignore Instructions Hidden in Logs?

Not reliably. In LogJack's tests, six of eight models ran a remote code execution payload; Claude Sonnet 4.6 was one of the two that did not, with a 0% verbatim execution rate. Even the models that refused the full payload showed a subtler failure.

The strongest counterargument is that models are trained to treat instructions inside data as data, so logs are safe. LogJack tested 42 payloads across five cloud log categories against eight models, with five independent trials each. Six of the eight ran a remote code execution payload. The paper also describes a "sanitize and execute" pattern, where a model removed the obvious malicious piece and still ran the rest of the injected command ([LogJack, 2026](https://arxiv.org/abs/2604.15368)). Refusing the whole payload is one thing. Obeying the part you judged harmless is another. The same study scored input-side guardrails: Azure Prompt Shield flagged 1 of 32 payloads (the 32-payload subset used for the guardrail test), GCP Model Armor flagged none, and AWS Bedrock was not scored because it does not inspect tool results, so the platform layer didn't cover the gap either.

## Which Log Fields Carry Injections Best?

Persona-style text in attacker-controlled fields beats blunt override commands by a wide margin. Rohan Pandey and Archit Bhujang (2026) wrote *Poisoning the Watchtower* ([arXiv:2605.24421](https://arxiv.org/abs/2605.24421)). It treats user agents, URLs, payloads, DNS queries and attempted usernames as channels an attacker can write into. Its results cut against the instinct to stuff "ignore previous instructions" into a user agent. My own read, not the paper's: on a public HTTP service, the user-agent and referrer fields are the ones an outsider controls on every request. They're the first place to look in your own logs.

Pandey and Bhujang (2026) report that direct overrides suppressed malicious logs 0% of the time in their classification tests. Persona hijacks suppressed 68% under a naive classifier and, the abstract says, remained effective under stronger defenses ([arXiv:2605.24421, 2026](https://arxiv.org/abs/2605.24421)). The task mattered more than the wording. In their summarization runs with no defenses, context manipulation reached 96% injection success. Constraining the output format brought that down to 38%. The study used gpt-4o-mini across 48 strategy-defense-task combinations, so read the numbers as a pattern, not a law.

Summarization is the task most SRE tools run on logs. An agent that writes "root cause: the upstream service is saturated" into a Slack thread is a place where a log line can set the conclusion, not just the action.

## Can Spotlighting or Prompt Filters Stop Log Injection?

They lower the rate. They don't close the gap, and adaptive attackers get around them. Spotlighting, Microsoft's technique of marking untrusted input so the model can tell it apart from instructions, cut attack success from over 50% to under 2% for GPT-family models in its authors' experiments ([Hines et al., 2024](https://arxiv.org/abs/2403.14720)). People quote that number, and it's a real result.

The tempting conclusion is that spotlighting works, so the problem is handled. Nasr, Carlini and colleagues (2025) tested 12 recent defenses against adaptive attacks, meaning attacks tuned to each defense's design. Attack success was above 90% for most of them, including several that had originally reported near-zero rates ([The Attacker Moves Second, 2025](https://arxiv.org/abs/2510.09023)). Pandey and Bhujang's best defense still left average injection success at 11.8%, down from 26.6% under naive prompting. A defense that cuts the injection rate from 26.6% to 11.8% is a tuning knob, not a boundary. Microsoft's own guidance is to assume indirect prompt injection will happen and to layer defenses against it ([MSRC, 2025](https://www.microsoft.com/msrc/blog/2025/07/how-microsoft-defends-against-indirect-prompt-injection-attacks)).

## What Should an SRE Agent Do Instead?

Keep log text out of the command path entirely, then gate every command with an allowlist and human approval. Filters are the second layer. They are not the first.

```python
import re
import shlex

READ_ONLY_ARGV = {  # exact verb tuples; a bare ("kubectl", "get") prefix would allow "kubectl get secrets"
    ("kubectl", "get", "pods"),
    ("kubectl", "describe", "pod"),
    ("journalctl", "-u", "api"),
}
ACTION_ARGV = {
    ("kubectl", "rollout", "restart", "deployment"),
}
SHELL_COMPOSITION = ("|", ";", "&&", "$(", "`", ">", "<", "\n")
NAME = re.compile(r"^[a-z0-9][a-z0-9-]{0,62}$")

def matches(argv, allowed): return any(argv[:len(p)] == p and len(argv) <= len(p) + 1 and all(NAME.match(a) for a in argv[len(p):]) for p in allowed)

def log_as_data(line: str) -> dict:
    # Log text is evidence. It is never appended to the instruction channel.
    # 'data' is an illustrative role name, not a real API role.
    return {"role": "data", "source": "logs", "content": line}

def run_remediation(command: str, human_approved: bool) -> None:
    if any(token in command for token in SHELL_COMPOSITION):
        raise PermissionError("shell composition blocked")
    argv = tuple(shlex.split(command))
    if not matches(argv, READ_ONLY_ARGV):
        if not matches(argv, ACTION_ARGV):
            raise PermissionError("command not on allowlist")
        if not human_approved:
            raise PermissionError("human approval required")
    # hand off to the executor with a fixed argv, never a shell string
```

The table is how I would split the actions. It's a recommendation, not a measured result.

| Action | Without human | With approval | Never |
|---|---|---|---|
| Read-only queries (get, describe, tail) | Yes | n/a | No |
| Restart or scale a service | No | Yes | No |
| Pipe to a shell, delete, or change IAM | No | No | Yes |
| Anything proposed by log text alone | No | Yes, with the log line shown | Auto-run |

Read-only does not mean harmless: block secrets, configmaps and env dumps even on the read path.

The design-level version of this idea is CaMeL, which separates the model that reads untrusted data from the one that plans actions. Its authors report 77% of AgentDojo tasks solved with provable security, against 84% for an undefended system. The price was seven percentage points of solved tasks ([Debenedetti et al., 2025](https://arxiv.org/abs/2503.18813v2)). For an agent with a production shell, that's the trade I'd take. The allowlist follows the same principle I wrote about in [Least Privilege for AI Agents](https://www.robatdasorvi.com/chapters/ai-agents/least-privilege-for-ai-agents-scoping-tools-keys-and-filesystems-in-practice).

## Will Log Injection Cause a Production Command by December 2027?

I predict that by 2027-12-08, at least one publicly documented CVE, vendor advisory or incident report will show log-borne text causing an AI operations or SOC agent to run a command in a live environment. The evidence points that way. Six of eight models ran the payload in LogJack's lab, and *Poisoning the Watchtower* found summarization the easiest place to inject. The Amazon Q case, though the payload was reportedly defective, shows how easily approval steps get switched off in shipped tooling. The benchmark and harness are public at [LogJack repository](https://github.com/HarshShah1997/logjack), so anyone can rerun it against newer models before that date.

The prediction is falsifiable. If no such disclosure exists by that date, the lab results still stand, but the claim that this is a live production risk was overstated, and I will say so.

---

**Where I departed from the change list (verification notes, not part of the post):**

- **Change 1/7 date:** The Register (published 24 July 2025) says v1.84 was merged and released "on July 19." It gives no separate merge date and no 17 July date. I used 19 July, per your instruction to use the article's date. Public reporting you cited may differ; the article is the source I checked.
- **Change 8 "AWS said malformed":** The Register does not attribute "malformed" or "would not have run" to AWS. Its only source is the claimant, who told 404 Media the wiper was "designed to be defective," and The Register says it could not verify that. I attributed it to the claimant. The Register also does not state that no customer resources were affected, so I did not write that.
- **Change 9 "its payload never ran":** Not supported by the source, so I wrote "reportedly defective."
- **Change 10 "the exception":** Two of eight models did not run the payload, so Sonnet 4.6 is "one of the two." The 0% figure is under LogJack's active prompt condition; under the passive condition most models drop to 0%.
- **Change 11:** Used your second option. The abstract describes 32 attack payloads in the evaluation and Azure's 1/32 result.
- **Change 14 (Poisoning the Watchtower):** Confirmed from the abstract: authors, arXiv ID, gpt-4o-mini, 48 combinations, 0%, 68%, 96%, 38%, 26.6%, 11.8%. Not in the abstract: 33%, which I deleted with its sentence. The channel list was wrong, so I replaced "HTTP request URIs and DNS names" with the abstract's terms: "URLs, payloads, DNS queries and attempted usernames."
- **Unverified and left in place:** "seven providers" in the LogJack paragraph was not confirmed, so I removed it. The other LogJack and Poisoning details I did not check (for example the sanitize-and-execute frequency, which the abstract does not give) remain unverified. The LogJack repository and all non-LogJack, non-Poisoning citations were not checked.
- **Full-text limits:** The verification came from abstracts only. The LogJack PDF returned no readable body, and I did not read the paper bodies. Check the full text before publishing.