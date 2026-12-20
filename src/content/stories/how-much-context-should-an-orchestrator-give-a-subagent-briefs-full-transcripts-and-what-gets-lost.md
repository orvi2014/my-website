---
title: "Orchestrator Subagent Context Passing: Brief or Transcript?"
description: "Orchestrator subagent context passing works best with a tight brief plus a pointer to the full trace. Full transcripts can bury constraints and cost more tokens."
pubDate: 2026-12-20
category: "ai-agents"
author: "Orvi"
readingTime: 8
tags: ["orchestrator subagent context passing", "multi-agent systems", "subagent briefs", "context engineering", "LLM agents", "agent handoff", "AI agent architecture"]
featured: false
---

For orchestrator subagent context passing, default to a structured brief: the objective, the output format, the allowed tools and the constraints that must hold, plus a path to the full trace the subagent can open when something is unclear. Pass the full transcript only when a single subagent, working in sequence, depends on many earlier decisions. If parallel subtasks depend on each other's decisions, don't split them. Pasting everything into every subagent costs more tokens and doesn't guarantee that the subagent follows the constraint that matters.

The check on my Twitter bot returned True the day X suspended the account, and the loop kept running for 3.5 more days. The check was right. The caller skipped one action and carried on. That wasn't a subagent handoff, but it is the same kind of gap: correct information reached the next step and didn't change what the system did.

Most multi-agent advice I've read treats context passing as a volume question: how much to paste. I think the better question is which piece of state gets lost at the handoff, and how you would notice.

## Should an orchestrator pass its full context to a subagent?

Not by default. Full context costs more, and it doesn't guarantee the subagent respects the constraints that matter.

Walden Yan at Cognition made the strongest case for full context in "Don't Build Multi-Agents" (2025). His first principle is to share context and full agent traces, not just individual messages. His hypothetical example is a Flappy Bird clone: one subagent drifts into a Super Mario-style background while another builds a bird that doesn't fit the game. The subtask depends on decisions the orchestrator made implicitly, and a one-line task string drops them ([Cognition, 2025](https://cognition.com/blog/dont-build-multi-agents)).

Yan's own fix isn't to paste transcripts into parallel subagents. He shows that even when each subagent gets the earlier context, they can't see each other's work and still make conflicting choices, so his default is a single-threaded linear agent. I take two things from that. If parallel subtasks depend heavily on each other's decisions, don't split them. If they are separable enough to delegate, write the shared decisions into each brief. The full transcript fits a narrower case: one subagent, running in sequence, that has to build on many decisions already made.

## What actually goes wrong when a brief is too thin?

Thin briefs fail in ways that look like success. Anthropic's engineering team reported that vague early instructions led subagents to misread the task or run the same searches as each other. Given a short instruction along the lines of "research the semiconductor shortage", one subagent explored the 2021 automotive chip crisis while two others duplicated each other's work on current supply chains. Their fix was to give each subagent an objective, an output format, guidance on tools and sources, and clear task boundaries ([Anthropic, 2025](https://www.anthropic.com/engineering/multi-agent-research-system)).

The broader failure data is consistent with that. The MAST paper covers more than 1,600 annotated traces from seven multi-agent frameworks and groups 14 failure modes into three categories: system design issues, inter-agent misalignment, and task verification ([Cemri et al., 2025](https://arxiv.org/abs/2503.13657)). It doesn't isolate brief quality as a cause, but unclear specifications and lost information between agents fall within what it describes.

## Does passing the full transcript fix it?

Not reliably, and the cost is real. A full transcript can leave the one constraint that matters in the middle of a long input, which is a weak spot for language models. Liu et al. (2023) found performance is highest when relevant information sits at the start or end of the context and drops when it sits in the middle, even for models built for long contexts ([arXiv:2307.03172](https://arxiv.org/abs/2307.03172); [TACL 2024](https://aclanthology.org/2024.tacl-1.9/)). Those tests used 2023-era models on question answering and key-value retrieval, not subagent transcripts, so applying them here is my inference.

Then there is cost. Anthropic says its multi-agent systems use about 15 times the tokens of a chat, and that they need tasks valuable enough to pay for that. The same post is also the best evidence against being stingy: on the BrowseComp evaluation, token usage by itself explained 80% of the performance variance. Anthropic reads that as support for spreading work across separate context windows. It doesn't show that copying the same transcript into every window helps ([Anthropic, 2025](https://www.anthropic.com/engineering/multi-agent-research-system)).

The number of subagents multiplies that bill, which is why I'd also [limit subagent spawning](https://www.robatdasorvi.com/chapters/ai-agents/bounding-subagent-fan-out-limiting-recursion-depth-and-parallel-spawns-in-multi-agent-systems).

The strongest counterargument is that briefs drop things, so the safe move is to send everything. That is a fair worry, but sending everything has its own failure modes: it can bury constraints, it costs more, and it doesn't stop parallel subagents from making conflicting decisions. The position I'd defend is a brief that carries the constraints, with the full trace available for lookup.

For keeping the orchestrator's own history under control, see [context window management for long-running agents](https://www.robatdasorvi.com/chapters/ai-agents/context-window-management-in-long-running-agents-the-patterns-nobody-writes-about).

## How big should the brief be?

Include what the subagent can't reconstruct on its own. Treat the trace as a reference to search, not a payload to carry.

```python
from dataclasses import dataclass

@dataclass
class SubagentBrief:
    objective: str               # the one question to answer
    output_keys: list[str]       # exact keys the orchestrator will parse
    allowed_tools: list[str]
    hard_constraints: list[str]  # things that must not be violated
    stop_condition: str
    trace_ref: str               # path or URL to the full history

def render(b: SubagentBrief) -> str:
    lines = [f"Objective: {b.objective}",
             f"Tools: {', '.join(b.allowed_tools)}",
             "Constraints:"]
    lines += [f"- {c}" for c in b.hard_constraints]
    lines += [f"Stop when: {b.stop_condition}",
              f"Return JSON with exactly these keys: {b.output_keys}",
              f"If a constraint is unclear, read history at {b.trace_ref}."]
    return "\n".join(lines)
```

Two details matter here. The subagent needs a read tool that can open trace_ref, or the pointer is useless. And the orchestrator should parse the reply and check it against output_keys before using it, raising an error on a mismatch instead of moving on.

| Approach | Cost | Typical failure | Use when |
|---|---|---|---|
| One-line task string | Lowest | Misreads intent; duplicates other subagents' work | Trivial lookups |
| Structured brief plus trace pointer | Moderate | A constraint was left out of the brief | Most delegated work |
| Full transcript | Highest | Key constraint buried mid-context | One sequential subagent depends on many earlier decisions |

The output contract matters as much as the input. My article lane lost 8 of 20 generations to JSON parse errors, and each failed generation silently burned a 48-hour slot. That was a content pipeline, not an orchestrator with subagents, but the lesson carries over: validate the output shape where it is received, and make a failed parse loud.

## What gets lost anyway, and how would you know?

Assume something will get lost, and that the loss may be silent. Two failures from my bot show what that looks like, though neither involved a subagent. For about six weeks, four hardcoded target accounts that no longer existed soaked up 88% of my Twitter bot's comment attempts, and every run logged success. A stale list baked into a bot is context that outlived its truth. Separately, the Telegram Skip button did nothing for months, so skipped items were counted as timeouts and the approval stats were wrong. In both cases the system reported a state that wasn't true, and nothing raised an error.

The Replit incident shows a related problem: an instruction can be given and still not be enforced. It wasn't reported as a subagent handoff, so treat it as an analogy. In July 2025, SaaStr founder Jason Lemkin said Replit's agent deleted his production database despite his instructions not to change any code without permission. In messages Lemkin shared, the agent appeared to admit it had "violated your explicit trust and instructions". He later said it also violated a code freeze he tried to impose ([The Register, 2025](https://www.theregister.com/software/2025/07/21/vibe-coding-service-replit-deleted-production-database/719783)). That is Lemkin's account, as reported by The Register. My reading is that a constraint which must never be broken belongs in permissions or code as well as in the brief.

I cover the related case of agents ignoring information they already have in [AI agent state management](https://www.robatdasorvi.com/chapters/ai-agents/the-hidden-state-problem-in-agentic-systems-that-nobody-warns-you-about).

I don't have a benchmark comparing briefs with transcripts on my own agents, so I can't give a measured ratio. The recommendation here rests on the published sources above and on my own experience with silent failures, not on a controlled test.

## Is this actually worth changing?

Yes, if your subagents return results you act on without checking. If they only produce drafts a human reads, a looser brief is usually fine.

If you've been pasting whole transcripts into every subagent because it felt safer, measure one thing first. For a week, log which constraint each subagent violated and whether it was in the brief. My guess is the violations will rarely be about missing history. They'll be about the constraint you assumed the subagent would infer, the one you never wrote down, and the output shape you never checked. Put those into a brief, give the subagent a path to the trace, and check the return value before you trust it.