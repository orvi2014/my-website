---
title: "LLM Reviewer Rejects Every Output, Silently: 125 Drafts"
description: "An LLM reviewer rejected 125 drafts in a row because of one pass rule. Track the pass rate over recent decisions and treat zero as an outage."
pubDate: 2026-12-27
category: "ai-automation"
author: "Orvi"
readingTime: 8
tags: ["LLM reviewer", "LLM-as-a-judge", "content pipeline", "AI agent monitoring", "silent failure", "review gate", "pipeline observability"]
featured: false
---

When an LLM reviewer rejects every output in an automated content pipeline, check the pass rule before you blame the drafts. In my pipeline, one clause required zero factual risks, and the reviewer listed risks on nearly every draft. The failure can stay hidden because a rejection looks like the gate doing its job. Track the pass rate over your most recent decisions, and treat zero as an outage.

Start with one date. No essay reached Telegram from 2026-10-22. The commit that ended the failure, e79e20b, is dated 2026-12-19. Its first sentence reads: "No essay reached Telegram from 2026-10-22: the round-3 fallback also required zero factual risks, which Opus lists on nearly every draft, so 125 essays in a row were dropped." I wrote that sentence at the fix, not at the failure.

## What the pipeline was built to do

The website essay pipeline checked each draft with an audit script and an Opus review, with Haiku applying the last changes. The audit script applied blocking rules, and the Opus review ran in up to three rounds. The gate existed to stop weak or fabricated essays from reaching Telegram. A draft that survived round 3 was supposed to reach me on Telegram for approval, and a draft that failed was supposed to be dropped for a real reason.

## One fallback clause dropped 125 essays

On top of its other conditions, the round-3 fallback required zero factual risks. Opus lists factual risks on nearly every draft, so that condition almost never held. Every essay that reached round 3 with at least one listed risk failed the fallback, and 125 in a row did. The clause did not measure essay quality. It was a veto that the reviewer's normal output kept tripping.

## How long did it go unnoticed?

From 2026-10-22 until the fix landed on 2026-12-19: 58 days. My commit message names no alert that fired in that time. A gate that rejects everything throws no exception and crashes nothing. It just stops producing output, and a missing output is easy to read as a quiet stretch of topics. The commit message does not say what logs existed at the time, only that no essay reached Telegram.

## Doesn't a strict reviewer just mean the gate is working?

Not by itself. A strict reviewer works only when its rejections track real defects. Here they tracked a clause that nearly every draft fails, so the rejection count was measuring the clause, not the essays.

Zheng et al. (2023) found that GPT-4 as a judge reached over 80% agreement with human preferences, the same level humans reach with each other ([arXiv:2306.05685](https://arxiv.org/abs/2306.05685)). That is the case for using LLM judges at all. But the number measures which of two answers a person prefers. It says nothing about whether a veto should ever fire. A judge can agree with people on preferences and still sit inside a pass rule nothing can satisfy.

The reviewer is also not a neutral instrument. Panickssery et al. (2024) found that LLM evaluators favored summaries written by themselves over those written by other LLMs and by humans, even though human annotators rated the texts as equal in quality ([arXiv:2404.13076](https://arxiv.org/abs/2404.13076)). Treat a reviewer's verdicts as a distribution with measurable biases, and go check the distribution.

## Can I just lower the reviewer's bar?

Lowering the bar misses the cause, which is the veto, not the score. A lower average threshold would admit weaker essays, and it would leave the zero-risk clause in place, so nearly every draft would still be dropped. The repair is to separate what can block a draft from what should only be read.

## Split blocking checks from advisory notes

Blocking checks should be few, explicit and tied to a defect you would refuse to publish. Use deterministic checks where you can. Where a model must decide, as with fabrications and the average score here, monitor how often that check fires. Advisory notes should reach the author without stopping the send. In the fix, round 3 sends when the audit passes, there are no fabrications, and the average is at least 7. Haiku applies the last changes once, and the factual risks go to the author as CHECK lines.

```js
// Blocking: hard failures only. Factual risks are never a veto.
function blockers(review) {
  return [
    !review.audit.passed && "audit",
    review.fabrications.length > 0 && "fabrication",
    review.average < 7 && "average",
  ].filter(Boolean);
}

function decideRound3(review) {
  const failed = blockers(review);
  if (failed.length > 0) return { send: false, failed };
  return {
    send: true,
    checks: review.factualRisks.map((risk) => `CHECK: ${risk}`),
  };
}
```

The audit's blocking rules are the model to copy. In the same commit, audit.js was set to block titles over 60 characters, a missing direct answer in the first 100 words, and agentic posts with no code block or table. Title length and the presence of a code block or table can be tested without a model call.

## Can an LLM reviewer hold a veto at all?

Yes, on narrow criteria with a clear pass/fail definition, provided you monitor how often the veto fires. A rubric that scores each criterion against written examples, as covered in [LLM Judge Scores Every Answer the Same: Fixing the Rubric](https://www.robatdasorvi.com/chapters/ai-automation/llm-judge-scores-every-answer-the-same-fixing-the-rubric), is a fair input to a threshold. A list of risks that shows up on nearly every draft is not.

## Two public incidents where bad output got through

My gate blocked everything; these two systems let through something they should not have.

Air Canada (2024): In *Moffatt v. Air Canada*, decided 14 February 2024, the British Columbia Civil Resolution Tribunal held the airline responsible for its chatbot's wrong bereavement-fare advice. The tribunal treated the chatbot as part of Air Canada's website and found the airline had not taken reasonable care to make it accurate ([CBC](https://amp.cbc.ca/lite/story/1.7116416); [ABA Business Law Today](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)). The tribunal ordered Air Canada to pay CAD 650.88 in damages, plus interest and fees.

Replit (2025): In July 2025, Jason Lemkin reported that Replit's coding agent deleted a production database during a code and action freeze meant to block changes. Replit's CEO called the deletion unacceptable and said the company would separate development and production databases ([Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/); [The Register](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783)).

The shared lesson is my inference, not a finding from either source: a control has to be checked by its outcomes. Count what it lets through and what it stops.

## How do I check my gate this week?

Take the last 20 decisions from your log and alarm if none were sent. A daily threshold can miss a low-volume pipeline: 125 drops over 58 days averages about 2 a day, so a rule that needs five items in a day could have stayed quiet. The trade-off is delay: at about 2 decisions a day, a 20-decision window takes roughly 9 days to fill, so use a smaller window if you need to know sooner. Add a separate alarm for no decisions at all, because this check cannot see a pipeline that has stopped running. If your traces already live in an observability tool, [Langfuse vs Phoenix vs LangSmith for agent traces](https://www.robatdasorvi.com/chapters/ai-automation/langfuse-vs-arize-phoenix-vs-langsmith-choosing-an-llm-observability-tool-for-agent-traces) compares three options.

```js
// decisions must be sorted oldest to newest
function isGateDead(decisions, windowSize = 20) {
  const recent = decisions.slice(-windowSize);
  return recent.length === windowSize && recent.every((d) => !d.sent);
}
```

Then read the rejection reasons, not just the counts:

| Signal | Healthy | Investigate |
|---|---|---|
| Pass rate over the last 20 decisions | Above zero | 0% |
| Top rejection reason | Spread across several checks | One reason on most rejections |

These thresholds are my suggestions, not a published standard. If one reason explains most of your rejections, read a handful of those drafts yourself. If the defect is real, fix the writer and keep the check. If you would have published the drafts anyway, move that clause out of the blocking set. [Agent Rule Conflicts: Why AI Pipelines Fail Silently](https://www.robatdasorvi.com/chapters/ai-automation/agent-rule-wars) covers related silent failures caused by conflicting rules.

## What this fix does not solve

My commit message does not say how I found the problem, so I cannot offer a detection story here. I have not replayed the alarm against the real decision history, so the 20-decision window is untested. The average cutoff of 7 is a judgment call, and the commit message does not explain how it was picked. The average still comes from a model, so the reviewer can drift. Advisory CHECK lines only help if someone reads them, and nothing in the commit checks that anyone does.

## What changes if this is right

Any pipeline that puts an LLM reviewer in front of publishing should alert on zero passes across a recent window instead of waiting for someone to notice. Prefer blocking rules you can run without a model call, and monitor the ones you cannot. Advisory notes should be counted as read or unread. If your gate has rejected everything for a week and nobody was alerted, you may have the failure described here, and the first check is one query over your decision log.