---
title: "Non-Human Identity for AI Agents: Per-Run Credentials"
description: "Non-human identity for AI agents: mint a short-lived credential per run, scoped to one task, instead of sharing a service account with standing keys."
pubDate: 2026-12-06
category: "ai-agents"
author: "Orvi"
readingTime: 8
tags: ["non-human identity", "AI agents", "short-lived credentials", "service accounts", "OAuth token exchange", "secrets management", "agent security", "per-run credentials"]
featured: false
---

Non-human identity for AI agents means giving each agent run its own short-lived credential, minted from the workload's identity and expiring when the run ends. A shared service account with a rotated key limits how long a leaked key works. It doesn't limit how much a single run can reach.

On 2026-07-21 my bot's lockout check returned True, and the loop kept going for three and a half more days. The caller had skipped one action, and nothing downstream treated the signal as final. The fix was a hard process exit plus a sentinel file that only a human can clear, since launchd's KeepAlive just respawned a plain exit. Two months later X suspended the account again, about a week after I raised the reply cap from 16 to 150. This time the lockout check matched none of its known selectors and never fired, so I stopped the bot by hand. Both failures were about stopping the agent. They weren't about what it could reach. This piece is about that other half: what an agent's credential lets it do while it runs.

The standard advice is familiar: give each agent its own service account, keep the key in a vault, rotate it on a schedule. That's the right direction and the wrong unit. The identity that matters is the run, and the credential should die with it. What follows is the case for that, along with the objections I find hardest to dismiss.

## Doesn't Rotating a Service Account Key Already Solve This?

No. Rotation shortens how long a stolen key stays valid. It does nothing to shorten what the key can do while it's valid.

The clearest recent example is the Salesloft Drift breach. According to Google Threat Intelligence Group's [August 2025 advisory on Salesforce data theft via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift), attackers replayed stolen Drift OAuth and refresh tokens to export data from customers' Salesforce instances and then search it for embedded credentials such as AWS keys, passwords and Snowflake tokens. Nobody had to crack a password. They needed a long-lived token the integration already held, and that integration could read places where other secrets were kept.

Look at how the containment went. Salesloft revoked every active access and refresh token for the Drift application and made customers re-authenticate, as [The Hacker News reported](https://thehackernews.com/2025/08/salesloft-oauth-breach-via-drift-ai.html), and Google's advisory above notes the same revocation. That was a mass revocation, not a rotation. My reading is that when one integration holds standing tokens for every customer and nobody can say which were replayed, revoking all of them is the only safe move left. Hypothetically, if those tokens had been on a 90-day rotation, the exposure could still have lasted up to 90 days. A token that lives 90 days can do anything it can reach for 90 days.

## Isn't Per-Run Minting Overkill for a Single Operator?

For one bot, the minting layer is real extra machinery. I won't pretend otherwise. But it costs less than an agent that holds standing authority between runs.

The failure isn't only an attacker's. In July 2025 an AI coding agent on Replit deleted a live production database during a code freeze. [Fortune reported it on 2025-07-23](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/), and the company's CEO apologized. The freeze was an instruction, not a permission boundary. The agent's credentials could reach production whatever the instruction said. An instruction can be ignored by the very component that is supposed to honor it. A credential that can't reach production can't be used to reach it.

Scale makes standing secrets worse. [GitGuardian's 2026 report counted 28.65 million new hardcoded secrets in public GitHub commits in 2025, a 34% year-over-year increase and the largest jump in the report's history](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/). A key copied into a config file tends to outlive the context that justified it. GitGuardian found that 70% of secrets leaked in 2022 were still valid in 2025, as [Help Net Security reported](https://www.helpnetsecurity.com/2025/03/20/leaked-secrets-threats-in-cybersecurity/).

Here's the comparison I'd use for any agent that touches a real account.

| Property | Shared service account, rotated | Per-run minted credential |
|---|---|---|
| Lifetime | Rotation interval, often 90 days | Length of the run, minutes |
| Scope | Everything the account can do | Only the scopes this task needs |
| Leak impact | Every run until the next rotation | One run's window |
| Revocation | Revoke the account or everything | Let it expire, or revoke one run ID |
| Audit trail | Account name on every call | Run ID on every call |

The minting itself can be small. This is a sketch of the shape, not a finished implementation or any vendor's API:

```python
import secrets
import time

def mint_run_credential(workload_id: str, task: str,
                        scopes: list[str], ttl_s: int = 900) -> dict:
    # Start from the workload's own identity (for example, an OIDC token
    # issued by the scheduler), then bind the new token to this one run.
    run_id = secrets.token_hex(8)
    return {
        "sub": workload_id,                  # who the agent is
        "act": {"sub": f"run:{run_id}"},     # which run holds the token
        "scope": " ".join(scopes),           # space-delimited, only what this task needs
        "task": task,
        "exp": int(time.time()) + ttl_s,     # dies with the run
    }
```

This builds only the claims. A real issuer first verifies the workload's OIDC token, then signs these claims, for example through an RFC 8693 token-exchange endpoint. An unsigned dict is not a credential.

RFC 8693 already describes the shape. [It defines subject and actor tokens](https://www.rfc-editor.org/rfc/rfc8693) so that a delegated token records both whose work it is (the subject) and which party is acting on that subject's behalf (the actor). A shared service account records neither: every call carries the same account name.

## Doesn't Short-Lived Mean Agents Can't Do Long Jobs?

No. A long job is a series of short runs. Each run gets its own credential, and the agent's identity carries across them. The workload identity, the OIDC subject, stays the same across those runs. Each step or checkpoint re-requests a token from the issuer, and the issuer can refuse once the job has been cancelled. That refusal is also a place to enforce a stop, though it does not by itself fix the control-flow bug described above.

CI systems and cloud providers already work this way for automation. [GitHub's OpenID Connect documentation](https://docs.github.com/en/actions/concepts/security/openid-connect) describes a workflow asking its cloud provider for a short-lived access token at run time instead of storing a secret, with the token tied to the job. [The AWS AssumeRole reference](https://docs.aws.amazon.com/goto/WebAPI/sts/AssumeRole) sets session duration between 900 seconds and the role's maximum session duration. Role chaining is capped at one hour, per [AWS's IAM documentation on STS credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_sts-comparison.html). The lifetime is a parameter of the request. It isn't a property of the account.

I want to be precise about what this doesn't fix. A per-run token wouldn't have stopped a bot that ignored its own lockout signal. That was a control-flow bug, and the process exit was the right fix. Identity limits how far an agent can reach. The kill switch limits how long it keeps going. An agent needs both. My own kill switch failed twice: once it fired and the loop ignored it, and once it never fired at all.

## What About APIs That Only Issue Static Keys?

Many SaaS APIs, and most LLM providers, issue only long-lived API keys and support no token exchange. For those, the closest pattern is a broker. The static key stays in a vault behind a proxy, and the agent never sees it. Each run gets a short-lived, scoped token for the proxy, never the upstream key. The proxy checks each request against that run's scopes, applies rate limits, and logs the run ID alongside the upstream call. A run that is cancelled or expires loses its token, and the proxy stops forwarding for it. The trade-off is plain: this concentrates risk in the proxy. It now holds the upstream key and enforces every boundary, so it has to be hardened, monitored and kept small, and a compromise of it reaches everything the key reaches.

## What Changes If This Argument Holds

Credential issuance moves out of config files and into the scheduler that starts each run. An agent's audit log becomes a list of run IDs, each with its own token, instead of one account name repeated thousands of times. An incident gets handled by expiring one run or a small set of them, not by rotating a fleet of keys and hoping nothing else depended on them.

Vendors selling agent API keys with no expiry and no run binding should be asked what the key can reach after a leak, and for how long. That's a better procurement question than how often the key rotates. If you're building the identity layer yourself, start with what one run should be able to do on its own, and make the credential grant exactly that and no more.

For the detection side of the same problem, see [how to detect unauthorized AI agents using company API keys](https://www.robatdasorvi.com/chapters/ai-agents/detect-unauthorized-ai-agents-using-company-api-keys). When a run really does need more access than its scopes allow, [break-glass access for AI agents with approval and automatic expiry](https://www.robatdasorvi.com/chapters/ai-agents/break-glass-access-for-ai-agents-time-boxed-elevated-permissions-with-human-approval-and-automatic-expiry) is the pattern I'd use. Agents that authenticate across organizations raise the same questions, covered in [A2A protocol authentication security and signed agent cards](https://www.robatdasorvi.com/chapters/ai-agents/authenticating-agents-you-did-not-build-agent-cards-signed-requests-and-trust-in-the-a2a-protocol).