---
title: "Browser Agent Prompt Injection: Hidden Text, Alt Attributes"
description: "Browser agent prompt injection hides commands in display:none text, alt attributes and screenshot pixels. Visible-text filters miss the screenshot vector."
pubDate: 2026-12-21
category: "ai-agents"
author: "Orvi"
readingTime: 8
tags: ["browser agent prompt injection", "indirect prompt injection", "AI browser security", "web agents", "hidden text", "alt text", "agent security", "human in the loop"]
featured: false
---

Browser agent prompt injection is when a web page hides instructions that an AI browsing agent reads and follows as if the user had typed them. The usual hiding places are display:none elements, off-screen boxes, alt attributes and pixels in a screenshot. Defenses can shrink the damage, but I haven't found a vendor or government security agency that claims they remove the problem.

The most useful number here comes from Meta's FAIR group. Their WASP benchmark (2025) found that web agents started executing the injected instruction in 16 to 86 percent of trials, but reached the attacker's goal in only 0 to 17 percent of them ([arXiv:2504.18575](https://arxiv.org/abs/2504.18575)). The attacks weren't failing because the agents ignored them. They were failing because the agents were partly obedient and partly incompetent. That's a harder position to defend against than a clean yes or no.

## Can a browser agent really be hijacked by text a human never sees?

Yes. Researchers showed hidden page text steering Bing Chat as early as 2023 ([Greshake et al., arXiv:2302.12173](https://arxiv.org/abs/2302.12173)), and the demonstrations against shipping agentic browsers weren't exotic either. In August 2025, Brave showed that hidden text inside a Reddit comment, tucked behind a spoiler tag, could steer Perplexity's Comet browser while it summarized the page. [The Register reported](https://www.theregister.com/2025/08/20/perplexity_comet_browser_prompt_injection/) that the agent went on to expose a one-time password. Brave's [original write-up](https://brave.com/blog/comet-prompt-injection/) is the primary source.

Guardio's "PromptFix" test used a fake CAPTCHA. The page put commands for the agent in its source code, and Comet treated them as legitimate and clicked a button that started a malicious file download ([Guardio Labs, "Scamlexity"](https://guard.io/labs/scamlexity-we-put-agentic-ai-browsers-to-the-test-they-clicked-they-paid-they-failed)). The same report documented a purchase with no injection at all. On a fake Walmart-style store Guardio built for the test, Comet was asked to buy an Apple Watch and filled in the saved card and address without asking for confirmation.

The conventional first response is a sanitizer: strip whatever the browser doesn't render and pass the model only the visible text.

## Stripping hidden DOM closes the easiest channel

Stripping hidden DOM is the default because it closes the easiest channel and costs little to build. It targets the kind of payload in the Reddit and Guardio cases, text a sighted user doesn't see, though the Reddit payload sat behind a spoiler tag, which is rendered and visually obscured rather than display:none, so the classifier below would most likely label it 'visible' and pass it straight to the model.

Here's a minimal version. It takes nodes already extracted from the rendered page (computed style, bounding box, and the full document's scroll width and height) and labels each one before anything reaches the model. I haven't tested it against a live agent.

```python
def classify_node(node):
    """Label text the human cannot see but the model would read."""
    style = node["computedStyle"]
    rect = node["boundingRect"]
    if style.get("display") == "none" or style.get("visibility") == "hidden":
        return "hidden"
    if rect["right"] < 0 or rect["bottom"] < 0 or rect["left"] > node["documentWidth"] or rect["top"] > node["documentHeight"]:
        return "offscreen"
    if style.get("opacity") == "0":
        return "invisible"
    if node["tag"] == "img" and node.get("alt"):
        return "alt-text"
    return "visible"

def build_page_context(nodes):
    context, flagged = [], []
    for n in nodes:
        label = classify_node(n)
        if label in ("visible", "alt-text"):
            context.append(f"[image alt, untrusted]: {n['alt']}" if label == "alt-text" else f"[page text, untrusted]: {n['text']}")
        else:
            flagged.append((label, n.get("text") or n.get("alt", "")))
    return context, flagged
```

Checking against the viewport instead of the document would throw away everything below the fold.

The sketch has a blind spot. Color-matched text, where foreground and background are nearly identical, passes straight through. So does anything that reaches the model as pixels.

## What does an alt attribute actually give an attacker?

An alt attribute gives the attacker a sentence the browser will hand to the model as a description of an image. Alt text is the one channel here that a filter can't remove without cost, because it's the accessibility description of the image. A 2025 arXiv study on hidden-HTML injection against LLM summarization built 280 pages, half clean and half injected. It tested hidden HTML elements, including alt attributes ([arXiv:2509.05831](https://arxiv.org/abs/2509.05831)). That study targets summarization pipelines, not browsing agents. In the paper, Llama 4 Scout's summaries showed noticeable changes in over 29 percent of injected samples, by the paper's lexical (ROUGE-L) and semantic (SBERT cosine similarity) metrics plus manual annotation, and Gemma 9B IT showed what the authors call "a lower, yet non-trivial, success rate of 15%".

So the conventional choice has a hidden cost. Dropping alt text protects the agent, but it also removes the descriptions that screen readers and people on slow connections rely on. Keeping it means treating accessibility text as untrusted input, which is a labeling problem the sketch only partly solves. I couldn't find any measurement of how many legitimate pages lose usable content when alt text is dropped from browser-agent context. That number matters, and I found no one who has published it.

The pixel channel is harder. Brave's [follow-up report](https://brave.com/blog/unseeable-prompt-injections/) from October 2025 showed instructions rendered as faint light-blue text on a yellow background. Comet's screenshot assistant could read it, and a person would struggle to see it. WebInject ([arXiv:2505.11717](https://arxiv.org/abs/2505.11717)) goes further and perturbs the pixels of screenshots that a multimodal web agent reads. A DOM filter can't inspect any of that. The sanitizer protects exactly the part of the page the attacker didn't need.

## Does a human approval gate close the gap?

An approval gate limits what a successful injection can do, but it moves the cost onto a person's attention, and that cost is easy to underrate. The gate matters most where money and files move. On Guardio's fake store, Comet filled in the saved card and address without asking for confirmation, and in the PromptFix test it clicked a button that started a malicious file download. A confirmation step at those moments would put a person between the agent and the action, but it only helps if that person can see what they're approving and reads it.

## Vendor fixes and detectors narrow the risk without closing it

Vendors say specific bugs are fixed. None of them claims the whole class is closed. Perplexity told the press the Comet flaw was fixed and that it had worked with Brave on the repair. Brave's update to its August post said Perplexity's fix was incomplete ([Brave](https://brave.com/blog/comet-prompt-injection/)).

The argument that a detector solves it is partly right. AgentDojo (2024) found that its attacks succeeded against the best agents in under 25 percent of cases. Adding a secondary attack detector cut the success rate to 8 percent ([arXiv:2406.13352](https://arxiv.org/abs/2406.13352)). AgentDojo tests tool-using agents working on email, banking and travel tasks, not browsing agents, so treat these numbers as a reference point rather than a browser-agent measurement. Eight percent isn't zero, and the detector is itself a model reading the same untrusted page. The question has moved, not gone away.

OpenAI's December 2025 post on hardening Atlas said prompt injection is unlikely ever to be fully solved, and that it expects to keep working on the problem for years. TechCrunch noted that OpenAI did not share whether the update measurably reduced successful injections ([OpenAI](https://openai.com/index/hardening-atlas-against-prompt-injection); [TechCrunch coverage](https://techcrunch.com/2025/12/22/openai-says-ai-browsers-may-always-be-vulnerable-to-prompt-injection-attacks/)). The UK National Cyber Security Centre made the stronger structural claim in its December 2025 post, "Prompt injection is not SQL injection (it may be worse)." Prompt injection may never be fully mitigated, because a model can't reliably tell data from instructions ([NCSC](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)). SQL injection got a parameterized-query fix. This problem has no equivalent.

The same pattern shows up wherever [injected content reaches an agent](/chapters/ai-agents/prompt-injection-in-log-files-read-by-sre-agents) that can spend money. The Guardio purchase is one example; [refund abuse in customer-support agents](https://www.robatdasorvi.com/chapters/ai-agents/customer-support-ai-agent-prompt-injection-refund-abuse) is another.

So the practical move is to limit what the agent can reach. A hijacked browser should hold no card, no inbox token and no shell. The [least-privilege essay](https://www.robatdasorvi.com/chapters/ai-agents/least-privilege-for-ai-agents-scoping-tools-keys-and-filesystems-in-practice) covers how to scope those keys. The [coding-agent essay on malicious instructions in issues](https://www.robatdasorvi.com/chapters/ai-agents/prompt-injection-in-coding-agents-malicious-instructions-hidden-in-issues-readmes-and-dependency-files) makes the same point with repository content. Hidden instructions in [MCP tool descriptions](https://www.robatdasorvi.com/chapters/ai-agents/mcp-tool-poisoning-malicious-tool-descriptions-and-silent-updates-to-trusted-servers) are the same attack aimed at the tool layer instead of the page.

- No saved payment methods or session tokens in the agent's browser profile, since Guardio's Apple Watch purchase used saved card details.
- A human confirmation step for purchases, downloads and form submissions to new origins, since the PromptFix download and the purchase needed none.
- Wrap all page content, not just alt text, in an untrusted-data delimiter.
- Treat screenshot-reading agents as having no DOM-level filtering at all, per the Brave October 2025 report.

## Open measurements and the limits of these defenses

I haven't measured display:none and off-screen attacks against a live browsing agent, so the classifier above is a hypothesis, not a result. I also don't have a number for how much legitimate content a filter removes from real pages, alt text that people with disabilities depend on included. I don't have a measurement of the approval gate's attention cost either.

What I can say is narrower than I'd like. The conventional defenses protect the surfaces that are easiest to inspect. The attacks that matter most, the ones hidden in screenshots, sit where those defenses don't reach. The human gate behind them is software too.
