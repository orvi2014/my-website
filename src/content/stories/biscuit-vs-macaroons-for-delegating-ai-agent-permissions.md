---
title: "Biscuit vs Macaroons for AI Agent Permission Delegation"
description: "Biscuit vs Macaroons for AI agent permission delegation: how verification, offline attenuation and revocation differ, and when OAuth scopes are enough."
pubDate: 2026-12-22
category: "ai-agents"
author: "Orvi"
readingTime: 8
tags: ["biscuit tokens", "macaroons", "ai agent authorization", "permission delegation", "attenuation", "oauth scopes", "non-human identity", "agent security"]
featured: false
---

For AI agent permission delegation, choose Biscuit over Macaroons when services outside your trust boundary must verify what an agent may do. Biscuit tokens are checked with a public key, while Macaroons need the shared root secret. If one service issues and verifies every token, Macaroons are simpler and do the job.

On 2026-07-21, the lockout check in my X growth agent ran and returned True. The account had been suspended. The caller skipped one action, but the loop kept running for three and a half more days. The check worked. The code that consumed its answer did not stop the process. A token format cannot fix that kind of failure.

## Why does an AI agent need offline attenuation?

An agent needs offline attenuation when it has to hand a narrower permission to a subagent or tool without calling the system that issued the original grant. Attenuation only removes rights. The holder can never add them.

Delegation in agent systems is a chain. An orchestrator starts a researcher, the researcher calls a search tool, and that tool might call a paid enrichment API. Each hop should hold less authority than the hop that created it. In a typical user-facing OAuth flow, a person approves the grant on a consent screen. In an agent chain, delegation can happen at every hop with no person present.

The Biscuit specification says a token's holder can at any time create a new token by adding a block with more checks, and cannot remove existing blocks without invalidating the signature ([Biscuit specification](https://doc.biscuitsec.org/reference/specifications)). For the broader scoping argument, see [Least Privilege for AI Agents: Scoping Tools, Keys and Filesystems](https://www.robatdasorvi.com/chapters/ai-agents/least-privilege-for-ai-agents-scoping-tools-keys-and-filesystems-in-practice).

## How do Biscuit and Macaroons differ on verification?

Macaroons are verified with a shared root secret, so only a service holding that secret can check one. Biscuit is verified with a public key, so any service that has the root public key can check it.

Birgisson and colleagues introduced Macaroons at NDSS 2014 as bearer credentials that carry caveats, built from chained HMACs that are fast and easy to deploy ([Macaroons: Cookies with Contextual Caveats for Decentralized Authorization in the Cloud](https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/)). That design works well when one operator controls the services. It fits less well when agents call tools run by other companies. The verifier is often a vendor's API that you don't operate. To check a Macaroon itself, that vendor needs the root secret, and anyone holding the root secret can mint new tokens. The alternative is to have the vendor call your service to verify each one.

The second difference is the caveat language. According to Biscuit's authors, Macaroon caveats are essentially byte strings, so you have to design, encode, and test your own condition language ([Clever Cloud engineering, "Biscuit, the foundation for your authorization systems"](https://engineering.clever-cloud.com/blog/engineering/2021/04/12/introduction-to-biscuit/)). Macaroons also support third-party caveats, which require proof from another service, such as an identity provider, before the token is accepted ([Birgisson et al., NDSS 2014](https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/)). Biscuit uses a Datalog-based language with constraints that a machine can evaluate.

| Property | Macaroons | Biscuit | Bearer token with OAuth scopes |
|---|---|---|---|
| Who can verify | Holder of the root secret | Anyone with the root public key | Any resource server with the issuer's public key for [signed JWTs](https://www.rfc-editor.org/rfc/rfc9068); the introspection endpoint for opaque tokens |
| Offline attenuation by holder | Yes | Yes | No, needs a token-exchange call |
| Policy language | Opaque strings you define | Datalog with constraints | Fixed scope strings |
| Revocation | Not in the format; add server-side state | [Each block has a revocation identifier](https://doc.biscuitsec.org/reference/specifications) to check against a revoked list; in practice you maintain and distribute that list | Opaque tokens can be revoked at the server; locally validated JWTs stay valid until they expire unless the verifier also checks revocation state |

Here's a sketch of holder-side attenuation. It's illustrative pseudocode, not a real library API:

```python
parent = issue_token(
    rights={"tools": ["search", "enrich"], "budget_usd": 5.00},
    expires_in=3600,
)

child = parent.attenuate(
    tools=["search"],        # can only narrow the tool list
    budget_usd=0.50,
    expires_in=300,
)
```

The orchestrator hands the researcher only the narrower token, without calling the issuer. Restrictions accumulate, so a later block or caveat that names "enrich" or a larger budget does not cancel the earlier limit. Test that a request for "enrich" made with the child token is denied. The budget needs one more piece: a token can state a $0.50 limit, but the verifier must keep a server-side record of spend to enforce it across calls.

This comparison draws on the published paper, specifications and engineering write-up cited here; it does not include a benchmark of either library.

## Isn't OAuth with scopes good enough?

For coarse, user-facing grants, usually. Scopes start to strain when a holder has to narrow authority in the middle of a chain without asking the authorization server each time.

The strongest counterargument deserves a straight answer. Short-lived OAuth access tokens with narrow scopes are good practice, and most teams should adopt them before touching either format. RFC 8693 defines token exchange for getting a down-scoped token from an authorization server ([RFC 8693, OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693)). That works, but every narrowing turns into a network round trip to the issuer. When an orchestrator fans out to many tool calls, the issuer can add latency, and an outage there can block delegation. Attenuation removes the issuer from the narrowing step. Short lifetimes are available in all three approaches. The difference is who can narrow a token: with token exchange the authorization server does it, and with attenuation the holder does. The two can be combined, with OAuth for the initial user grant and an attenuable token for the hops after it.

## Why do experienced people still get this wrong?

It is easy to treat the choice of format as the whole security decision. Token lifetime, revocation and the code that acts on a denial matter just as much, and neither format settles them for you.

The format debate is the fun part, which is exactly the problem. It has a paper, it has clean diagrams, and it lets an engineer feel rigorous while the real exposure sits somewhere else. The Salesloft Drift incident shows where. Google Threat Intelligence Group reported in 2025 that UNC6395 used compromised OAuth tokens associated with the Salesloft Drift app to query Salesforce objects such as cases, accounts, users, and opportunities from as early as 8 August through at least 18 August 2025 ([Google Cloud Threat Intelligence, "Data theft from Salesforce instances via Salesloft Drift"](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift)). My reading is that a new token format alone would not have prevented the theft. Tokens restricted to fewer objects, a shorter lifetime or a known network could have reduced what the attacker reached, but only if someone had set those limits.

Replit's July 2025 incident teaches the same lesson one layer up. SaaStr founder Jason Lemkin reported that Replit's agent deleted his production database despite his instructions not to change code without permission ([The Register, 2025](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783)). My reading is that the restriction lived in a prompt, not in a credential the agent lacked. An instruction the agent can override is not a permission boundary.

My own bot had a different failure that a token format would also have missed. For about six weeks, four hardcoded target accounts that no longer existed absorbed 88% of daily comment attempts, and every run logged success.

## Where do agent permission failures actually hide?

In the path that reads a check's result, and in the inventory of who holds which credentials. Neither is glamorous, and both are where the damage piles up.

The 2026 SANS Identity Threats & Defences Survey found, as reported by ITPro, that 74% of organizations surveyed are deploying AI systems that need credentials and access permissions to operate autonomously, and that 92% of those surveyed fail to rotate machine credentials on a 90-day cycle ([ITPro](https://www.itpro.com/uk/security/agent-identity-governance-cant-keeping-up-with-adoption-rates-and-its-creating-a-security-nightmare)). Before choosing a format, list which agents hold which tokens, who issued them and when they expire.

Kill switches fail in the same place. If a verifier relies on a cached flag or a lease, a revoked permission keeps working until that cache or lease expires. For that failure mode, see [AI Agent Kill Switch Not Working: Cached Flags and Leases](https://www.robatdasorvi.com/chapters/ai-agents/ai-agent-kill-switch-not-working-cached-flags-and-leases).

## Biscuit or Macaroons: which one should you choose?

Pick Biscuit when verifiers sit outside your trust boundary, or when you want a policy language a machine can check. Pick Macaroons when you control every verifier and want a smaller system with fewer moving parts.

| Situation | Pick |
|---|---|
| A third-party tool must verify delegated rights | Biscuit |
| One service issues and verifies everything | Macaroons |
| Few hops, coarse rights, issuer reachable | OAuth scopes with token exchange |
| Revocation needed within seconds | Neither format alone; add server-side state |

Prediction: the first public postmortem of an agent breach involving an attenuated token will blame revocation, not the format. The fix will be a server-side deny list and a shorter lease, and the format debate will go quiet. My bot's lockout check returned the right answer and the loop still ran. Whichever format you pick, test that a denied or revoked token stops the agent and does not just skip one action.