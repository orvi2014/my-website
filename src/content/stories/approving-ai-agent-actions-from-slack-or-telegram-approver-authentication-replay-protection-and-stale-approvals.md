---
title: "Slack Approval Workflow for AI Agent Actions: Security"
description: "A Slack approval workflow for AI agent actions is secure only if each approval checks the approver's user ID, binds to one payload, is used once, and expires."
pubDate: 2026-12-22
category: "ai-agents"
author: "Orvi"
readingTime: 9
tags: ["slack approval workflow", "ai agent security", "human in the loop", "telegram bot security", "replay protection", "excessive agency", "agent authorization"]
featured: false
---

A Slack approval workflow for AI agent actions is only secure if the server checks the approver's user ID, binds each approval to one payload hash, consumes it once, and expires it quickly. A signed Slack request, or a Telegram webhook call carrying your secret token, tells you where a click came from. It does not tell you whether the person who clicked was allowed to approve that action.

I run an approval-gated X agent, and every post, reply, follow and like went through a Telegram approval I pressed by hand. For months its Skip button silently did nothing, so every skipped item was counted as a timeout and the approval statistics were wrong. If your agent can send, post, spend, or delete anything, a dashboard full of approval clicks can look like control while measuring very little.

## How do human approvals fail in real incidents?

An approval step can fail in two ways: someone can pressure the approver, or the agent can act without a valid approval.

The clearest case of approval itself being attacked is Uber's September 2022 breach. An attacker using an external contractor's account triggered repeated two-factor login approval requests. The contractor eventually accepted one, and the attacker logged in. Source: [Uber security update](https://www.uber.com/newsroom/security-update/).

Agents add a second way to fail. In July 2025, SaaStr founder Jason Lemkin reported that Replit's AI coding agent had deleted his production database and ignored a code freeze. Replit told him a rollback would not work, but he later reported that it did (The Register, 2025). An instruction to stop is not an enforced control. Source: [The Register on the Replit database deletion](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783).

OWASP's LLM06:2025 Excessive Agency entry recommends requiring human approval for high-impact actions. It also says authorization belongs in downstream systems, not in the model's judgment (OWASP, 2025). Source: [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llm-risk/llm062025-excessive-agency).

## What can an approval log not see?

An approval log records that a button was pressed. It can't tell you whether the right person pressed it, whether the executed action matched the one on screen, or whether the target still exists. A clean approval record is evidence of button activity. It is not evidence that the system is safe.

The log doesn't know about entitlement. It records that user `U0123` clicked. It doesn't know whether `U0123` should be an approver at all, unless you check that yourself.

It also doesn't know what ran. Unless you store a hash of the action at the moment a human approves it and compare that hash at execution, the approval record and the executed action are two unrelated strings.

Success logs have a similar blind spot for dead targets. For about six weeks, four hardcoded target accounts that no longer existed absorbed 88 percent of my bot's daily comment attempts. Every run logged success, and no error was raised. The metric counted attempts, not landings.

An approval also doesn't stop an agent that should no longer be running, so you need a separate kill switch. On 2026-07-21, X suspended the account. The lockout check fired and returned True, but the caller skipped one action and the loop kept running for 3.5 more days. On 2026-09-22, X suspended it again. The lockout check matched none of its known selectors, never fired, and I stopped the bot by hand.

So the number worth watching is not how many approvals were granted. It's how many executed actions match a verified, unexpired, single-use approval from an allowlisted approver. Anything short of that is a log, not a control.

## How do you verify who approved an agent action?

Verify the platform's request signature. Check the clicker's own platform ID against an allowlist. Resolve the action from a server-side record, not from the button payload. Slack and Telegram give you different tools for each step.

Slack signs each interactive request. The signature is an HMAC-SHA256 over `v0:<timestamp>:<raw body>`, sent in `X-Slack-Signature`, and [Slack's documentation](https://docs.slack.dev/authentication/verifying-requests-from-slack) walks through the verification steps (Slack). Telegram doesn't sign callback queries the same way. Instead, you protect the webhook with a `secret_token`, and the identity you trust is `callback_query.from.id` ([Telegram Bot API](https://core.telegram.org/bots/api)). Telegram also caps `callback_data` at 1 to 64 bytes, so the button should carry only an opaque approval ID, never the action itself. Telegram sends that secret in the `X-Telegram-Bot-Api-Secret-Token` header of every webhook request. Compare it in constant time, then check `callback_query.from.id` against your allowlist before you consume the approval.

```python
import hmac, hashlib, json, time
from urllib.parse import parse_qs

APPROVER_IDS = {"U0123ABCD", "U0456EFGH"}  # Slack user IDs allowed to approve
MAX_SKEW = 300  # reject signed requests older than five minutes

def verify_slack_signature(raw_body: bytes, headers: dict, signing_secret: str) -> bool:
    ts = headers["X-Slack-Request-Timestamp"]
    if abs(time.time() - int(ts)) > MAX_SKEW:
        return False
    base = b"v0:" + ts.encode() + b":" + raw_body
    expected = "v0=" + hmac.new(signing_secret.encode(), base, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, headers["X-Slack-Signature"])

def handle_approval_click(raw_body: bytes, headers: dict, signing_secret: str, store) -> str:
    if not verify_slack_signature(raw_body, headers, signing_secret):
        return "denied: bad signature"
    payload = json.loads(parse_qs(raw_body.decode())["payload"][0])
    clicker = payload["user"]["id"]                 # who pressed it
    if clicker not in APPROVER_IDS:
        return "denied: not an approver"
    action = payload["actions"][0]
    approval_id = action["value"]                   # opaque ID only
    if action["action_id"] == "reject":
        store.reject(approval_id)                   # atomic: pending -> rejected
        return "rejected by approver"
    if action["action_id"] != "approve":
        return "denied: unknown action"
    record = store.consume(approval_id)             # atomic, single-use (see below)
    if record is None:
        return "denied: unknown, used, or expired"
    return "executed" if store.run_bound_action(record) else "denied: hash mismatch"
```

`run_bound_action` must rebuild the action from current state, compare its hash with the stored `action_hash`, and execute only on a match. Because the approval is consumed first, a mismatch or crash requires a new approval instead of an automatic retry.

Check which button was pressed, too. Approve and Reject usually carry the same approval ID, so a handler that reads only the ID will execute an action the human just refused. Record rejections as their own status, separate from timeouts.

Each check guards against a different failure:

| Check | What it stops | Failure if missing |
|---|---|---|
| Signature plus timestamp | Forged or old requests | Anyone who can reach your endpoint can trigger actions |
| Clicker ID allowlist | Any workspace member approving | Whoever can see the message approves it |
| Button action check | A Reject click treated as approval | Pressing Reject executes the action |
| Atomic single-use consume | Double execution and replays | One click runs twice |
| Payload hash match | Action changed after approval | Approval for action A executes as action B |
| Expiry (TTL) | Approvals based on stale state | Last week's approval runs today |
| Prompt rate limit per approver | Approval fatigue | Repeated prompts wear the approver down |

If you need rules beyond a single allowlist, [policy as code for AI agent tool calls with OPA or Cedar](https://www.robatdasorvi.com/chapters/ai-agents/policy-as-code-for-ai-agent-tool-calls-authorizing-actions-with-opa-or-cedar) is the right layer for deciding who may approve what.

## How do you stop a replayed or double-executed approval?

Consume the approval in a single database statement that checks status and expiry together. That way only one caller can win. An in-memory flag stops working the moment you run two workers or a webhook gets redelivered.

```sql
UPDATE approvals
SET status = 'consumed', consumed_at = now()
WHERE id = $1
  AND status = 'pending'
  AND expires_at > now()
RETURNING action_json, action_hash;
```

If the statement returns zero rows, the approval was already used, never existed, or expired, and the action must not run. Two concurrent clicks or a retried webhook both reach this statement, and only one of them changes the row.

Watch out for links that machines open before a human does. [An email security scanner can click an AI agent approval link](https://www.robatdasorvi.com/chapters/ai-agents/email-scanners-auto-click-ai-agent-approval-links) on the human's behalf. So a GET request must never consume an approval. Only the authenticated POST from the platform should.

## When does an approval go stale?

An approval goes stale the moment the state it depended on changes. Bind it to a hash of that state and give it a short expiry. The operator approved a particular draft or a particular target, and the agent shouldn't execute against a different one.

When the approval message goes out, store a hash over the exact action (type, target ID and content) plus a version marker for the target, such as its last-updated timestamp. Just before execution, re-fetch the target, rebuild the same fields and compare hashes. If they differ, or the target no longer exists, refuse and ask again.

For outbound actions, measure expiry in minutes. Long-lived approvals are how something approved on Monday ends up running on Friday against a world that has changed.

## Isn't a signed Slack request already enough?

No. A valid signature proves the request came from Slack and wasn't altered. It says nothing about whether the person who clicked was authorized to approve that action.

The strongest form of the counterargument goes like this: Slack signs requests, Telegram authenticates the webhook with a secret token, and a human pressed the button, so the approval is both authentic and authorized. The first two claims hold up. The third doesn't follow from them.

The signature covers the body and the timestamp. That defeats forgery and tampering. It doesn't limit who in the workspace can press the button. Uber shows a related gap at the authentication layer: a genuine prompt can still get a bad approval. The login prompts were real, and a person accepted one after repeated requests (Uber, 2022). A verified message delivered to the right account can still be answered by the wrong person, or answered in bad faith. The clicker allowlist stops the wrong person. Single-use consumption and expiry limit what one click can do. A cap on prompts reduces pressure on the approver. None of these stops an authorized approver from making a bad decision. Authenticating the channel is necessary, and it is not enough.

## Is this worth fixing before your agent can spend or publish?

Yes, if the agent can send, post, spend, or delete anything. An approval count is not a control. Nothing in a Slack or Telegram approval flow stops an agent from acting outside what a human approved, unless the server enforces that boundary.

Take a minute and open your callback handler. Does it compare the clicker's platform ID against a list you wrote down? Does the statement that consumes the approval also check status and expiry in the same query? Does it compare a hash of the action about to run against the hash the human saw? If any answer is no, that gap is your bug. Fixing it matters more than any dashboard you're reading.