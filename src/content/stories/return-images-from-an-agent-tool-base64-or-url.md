---
title: "Return Images From an Agent Tool: Base64 or URL?"
description: "Return images from an LLM agent tool call as native image blocks, not base64 text: one report estimated 15,000–25,000 tokens versus about 1,600."
pubDate: 2026-12-23
category: "ai-automation"
author: "Orvi"
readingTime: 9
tags: ["ai-agents", "tool-calling", "multimodal-llm", "mcp", "base64", "claude-code", "token-cost", "llm-agents"]
featured: false
---

When an LLM agent makes a tool call that should return an image, send the image back as a native image block, not as text. Base64 or URL depends on the layer: an MCP server uses base64, because the MCP image block has only a base64 `data` field. If you build the tool result yourself for the Claude Messages API, base64 and URL sources both work: use a URL when the image is already hosted where the API can reach it, and base64 when it is private or short-lived, or when you call Claude through Amazon Bedrock or Claude Models on Google Cloud, which accept only base64. The expensive mistake is putting either one in a text block. One Claude Code report estimated 15,000–25,000 tokens per image for base64 sent as text, against about 1,600 for a native image.

On 5 March 2026, someone filed a bug against Claude Code titled "MCP ImageContent returned as text in tool results instead of native image blocks (10-20x token waste)" ([Claude Code issue #31208](https://github.com/anthropics/claude-code/issues/31208)). The MCP server had returned a real picture. The client saved the base64 bytes into a text file and handed the model a long run of letters, digits and plus signs. The model got a paragraph of noise where a picture should have been. The reporter estimated roughly 15,000–25,000 tokens per image, against about 1,600 when the same image arrives as a native block.

## Should an agent tool return base64 or a URL for an image?

It depends on which layer you control. An MCP tool returns base64 in an image block. Code that calls the Claude Messages API directly can put either a base64 or a URL source in the image block.

The protocol already defines the native block. The MCP 2025-11-25 schema gives image content a fixed `type` of "image", a `data` string carrying base64, and a required `mimeType` ([MCP specification, schema 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/schema)). Anthropic's vision docs list base64, URL and Files API references as image sources ([Claude Platform vision docs](https://platform.claude.com/docs/en/build-with-claude/vision)). Those URL and file options belong to the Messages API, not to the MCP image block. The failure happens between the tool and the model, where a client can flatten the block into text.

The agent loop should fail loudly when that mapping breaks. This sketch is illustrative and not taken from any product. The tool returns an MCP content list in the 2025-11-25 image block shape, and the agent builds a Messages API `tool_result` with a native image block:

```python
import re

mcp_content = [
    {"type": "text", "text": "Chart rendered, 1024x768"},
    {"type": "image", "data": png_b64, "mimeType": "image/png"},
]

def to_tool_result(tool_use_id, mcp_content):
    blocks = []
    for block in mcp_content:
        if block["type"] == "image":
            blocks.append({
                "type": "image",
                "source": {"type": "base64",
                           "media_type": block["mimeType"],
                           "data": block["data"]},
            })
        elif block["type"] == "text":
            blocks.append({"type": "text", "text": block["text"]})
        else:
            raise ValueError(f"unsupported MCP content type: {block['type']}")
    # Looks for a long base64 run; that usually means image bytes serialized as text.
    if any(re.search(r"[A-Za-z0-9+/]{2000,}", b.get("text", "")) for b in blocks):
        raise ValueError("long base64 run in text block: image may have been serialized as text")
    return {"type": "tool_result", "tool_use_id": tool_use_id, "content": blocks}
```

This article covers MCP and the Claude Messages API. Other model providers define their own tool-result formats, so check their documentation before reusing the code.

## Why does base64 in a tool result cost so many tokens?

A client that serializes the bytes as text bills them as text, and text tokens scale with characters. A native image bills by pixels. The gap is big enough to change the architecture.

Anthropic's current vision docs count an image as ⌈width/28⌉ × ⌈height/28⌉ visual tokens ([Claude Platform vision coordinates](https://platform.claude.com/docs/en/build-with-claude/vision-coordinates)). The standard tier allows a maximum of 1,568 and the high-resolution tier allows 4,784; the docs list which models use each ([tier list](https://platform.claude.com/docs/en/build-with-claude/vision)). By that formula, a 1024×768 image costs 37 × 28 = 1,036 visual tokens. That's my arithmetic from the formula, not a measurement.

Two reports show the size of the gap. Claude Code issue #31208 (2026) describes roughly 15,000–25,000 tokens per base64 image, against about 1,600 natively. In a LibreChat discussion opened in October 2025, one commenter reported in March 2026 about 214,000 text tokens for an image that should cost about 1,200, and traced it to LibreChat code that turned the message history, image data included, into plain text. The commenter limited the bug to thinking-enabled models that call a tool without first producing a thinking block, and the maintainer replied with a fix in danny-avila/agents PR #71 ([LibreChat discussion #9961](https://github.com/danny-avila/LibreChat/discussions/9961)).

## So why does base64 still look like the safe choice?

Base64 needs no second network hop. It looks self-contained and portable. That's true for transport and false for the model, because self-contained bytes still need a native block to reach it.

Anthropic's changelog for 18 December 2026 says that, before the change, images returned by remote MCP servers through the Messages API's MCP connector reached Claude only as a line of text saying an image had been returned. The connector now passes the image through. The fix is in beta, enabled by the beta header `mcp-client-2026-11-21`, which must be the only MCP beta header sent ([Claude changelog, 18 December 2026](https://claude.com/changelog/mcp-tool-images-on-the-messages-api)). So on that path, the picture never reached the model. The model saw a note that one existed.

## Does a URL avoid the problem entirely?

Only if it goes in an image block. In the Messages API, an image block with a URL source gives the model the picture. The same URL pasted into a text block is just text, and the model sees the address, not the image.

The best case for URLs is real. They're small, they keep the request payload small, and they skip base64 encoding. The Messages API documents URL sources for image blocks ([Claude Platform vision docs](https://platform.claude.com/docs/en/build-with-claude/vision)). That depends on the platform: on Amazon Bedrock and on Claude Models on Google Cloud (Google managed), the same docs say only base64 sources are available. An organization admin can also turn off images by URL, in which case a Messages API request with a URL source fails ([Claude Platform vision docs](https://platform.claude.com/docs/en/build-with-claude/vision)).

URLs carry their own risks. A signed URL can also expire mid-run, which is the stale-reference problem covered in [API Pagination Cursor Expired Mid-Run in an Agent Tool](https://www.robatdasorvi.com/chapters/ai-automation/api-pagination-cursor-expired-mid-run-in-an-agent-tool).

## Which path actually reaches the model?

Only a native image block that the client maps reaches the model as a picture. The other paths deliver text instead of the picture, or the picture plus a duplicate of it as text.

| Path the client takes | What the model receives | Evidence |
|---|---|---|
| Native image block, mapped by the client | The picture, billed by pixels | [MCP schema 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/schema), [Claude Platform vision docs](https://platform.claude.com/docs/en/build-with-claude/vision) |
| Image serialized as base64 text | Text the model cannot see as a picture; about 15,000–25,000 tokens per image, by the reporter's estimate | [Claude Code #31208](https://github.com/anthropics/claude-code/issues/31208) (2026) |
| Base64 duplicated in structured content | Picture plus duplicate text, which can exceed the 25,000-token tool-output cap | [Claude Code #70280](https://github.com/anthropics/claude-code/issues/70280) (2026): claude.ai web handled the server correctly, Claude Code 2.1.170 did not |
| URL placed in a text block | A string, not an image | Follows from the block type; no incident cited |
| Messages API MCP connector, before 18 December 2026 or without the beta header | A text note that an image was returned | [Claude changelog](https://claude.com/changelog/mcp-tool-images-on-the-messages-api) (2026) |
| Image block with a URL source (Messages API) | The picture | [Claude Platform vision docs](https://platform.claude.com/docs/en/build-with-claude/vision) |

In #70280, the reporter found that FastMCP copied the image into structuredContent because the tool had a return type annotation. Setting structured_output=False on that tool stopped the duplicate text, and the image still rendered. Both #31208 and #70280 were closed as not planned, so readers should not assume a fix shipped.

## What can the failure data not see?

Bug trackers only record failures someone noticed and filed. They can't count silent substitution, and they can't tell you whether the model read the picture correctly. The token counts from bug reports are individual reporters' figures, not controlled benchmarks.

Silent substitution matters most, because it may raise no error at all. A tool can return an image, a client can swap it for text, and both sides finish without an error. The fault is not always in the client. In the original LibreChat post, the server had put the PNG inside a text block, and the maintainer pointed out that it should have been an image block.

The sources contain no controlled benchmark of model accuracy on base64-as-text versus native images. Token counts tell you what you pay, not what the model understands. That gap changes the conclusion. Picking a carrier by token cost tests the wrong thing. The expensive failure can announce itself: #31208 and #70280 both quote a token-limit message. The cheap one, where a short line of text replaces the picture, can look like success in a log. The check that catches it is end to end: send an image whose answer only the picture can give, and fail the build when the model gets it wrong. I have seen the same pattern in my own X agent: for about six weeks, four hardcoded target accounts that no longer existed absorbed 88% of its daily comment attempts, and every run logged success. This is the same silent-failure pattern as in [Agent Rule Conflicts: Why AI Pipelines Fail Silently](https://www.robatdasorvi.com/chapters/ai-automation/agent-rule-wars).

The sketch below is a canary test: each run draws a new random code into card.png, and the test asserts that the code appears in the reply. Keep the answer out of the filename, the tool name and any text block, or the model can pass without seeing the image. `render_code_card` and `agent.call_tool_returning_image` are placeholders for your own renderer and agent harness. The alphabet leaves out lookalike characters such as O and 0, so a misread is less likely to look like a missing image.

```python
import random

def test_tool_image_reaches_model(agent):
    code = "".join(random.choices("ACDEFHJKMNPRTUVWXY34679", k=5))
    render_code_card(code, "card.png")
    reply = agent.call_tool_returning_image("render_test_card", "card.png")
    assert code in reply, (
        "model answered without seeing the image; check the client's image mapping"
    )
```

## Which should you use?

- MCP server: base64 in an image block.
- Direct call to Anthropic's own Messages API with a hosted image: URL source in an image block. On Amazon Bedrock or Claude Models on Google Cloud (Google managed), use base64.
- Private or short-lived image: base64 source in an image block.

Run the canary test against each client you support.