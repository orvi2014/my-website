---
title: "How to Handle Change Requests in a Client Portal"
description: "Handle change requests in a client portal by logging each one, pricing it and recording the client's written approval before any out-of-scope work starts."
pubDate: 2026-12-28
category: "building"
author: "Orvi"
readingTime: 8
tags: ["client portal", "change requests", "scope creep", "change orders", "agency operations", "project management", "software design"]
featured: false
---

Log each change request as a record, price it, and get the client's written approval in the portal before anyone touches it. The two exceptions are a small logged allowance you choose to absorb, and urgent work the client has authorized up to a fixed cap.

Construction contracts already separate agreeing a price from ordering the work. A change order records an agreed price; a change directive starts urgent work while the price is still open.

A client portal has the same problem, just in a different shape.

## Sort every request into one of four paths

The thresholds below are my recommended split, not an industry standard. What matters is that each path has a named signer and a stated start condition.

| Request | Path | Signer | Work starts when |
|---|---|---|---|
| Already inside signed scope | Not a change; schedule it as normal | None | Per the project plan |
| Outside scope, within a one-hour total allowance per project | Absorb and log | None; logged on the project | Immediately |
| Outside scope, beyond the allowance | Change order with estimate | Client | Written approval is recorded |
| Urgent, price still open | Directive with a hard cap | Client, capped in advance | Directive is issued; spend stops at the cap |

## What to put in the change request

The client should be able to decide from one screen, so each request shows:

- What was asked for, in the client's words.
- Why it falls outside the signed scope, citing the scope line.
- The price.
- The effect on the delivery date.
- An approve or decline action that records the person's name and the time.

For example, a hypothetical request might read: "Add a French version of the pricing page. The signed scope covers English only. $400, moves delivery from Friday to Tuesday."

## What happens after the client answers

If the client approves, add the price to the next invoice, move the delivery date and schedule the work. If they decline, keep the record with their name and the date, and carry on with the original scope. If they don't reply, the request stays priced and the work stays unstarted. Silence isn't approval. Put an expiry date on the price so an old quote can't be accepted months later.

## How did construction contracts solve scope creep first?

They split one act into separate documents with separate signers. Article 7 of AIA A201 covers three kinds of change. A change order (G701) is signed by the owner, architect and contractor, and it records an agreed price and time. A construction change directive (G714) needs only the owner's and architect's signatures to take effect, and it orders work while price and time are still to be determined. The contractor can sign to show agreement, but the work doesn't wait for that. An order for a minor change in the work, issued by the architect, adjusts neither. The [AIA's guidance on change orders and directives](https://learn.aiacontracts.com/articles/construction-change-directive-vs-change-order/) explains the difference. [AGC's 2017 commentary on the A201 contract](https://www.agc.org/sites/default/files/AGC%20commentary%20August%208%202017.pdf) notes that a contractor who disagrees with the adjustment method in a directive has to advise the architect, who remains the prime authority on the adjustment.

The directive is for urgency. It is meant for work that can't wait while the cost gets negotiated. An agency that runs every request through one message thread loses that distinction, because a question, an estimate and a yes all look alike there.

## Doesn't a formal change request make clients feel nickel-and-dimed?

It can, if a heavy form with a price shows up out of nowhere. But skipping the process has a cost too. In [Ignition's 2025 survey of 273 agency managers and executives](https://www.ignitionapp.com/news/2025-agency-pricing-cashflow-report), 78% said they rarely or only sometimes charge for out-of-scope work, and 57% said they lose between $1,000 and $5,000 a month to unbilled work. Ignition sells billing software and the figures are self-reported, so treat them as an indication of scale.

I couldn't find a study that measures how clients react to change requests, so the goodwill objection is still a hypothesis. The absorbed cost at least has survey data behind it. The fix for a clumsy request is a clearer request, not no request.

## Why not write a tighter contract and stop there?

A tighter contract can move the cost of out-of-scope work onto the client. It doesn't make the estimate any less wrong. Flyvbjerg, Holm and Buhl (2002) studied 258 transport infrastructure projects in 20 nations and found that nine out of ten had cost escalation. The paper is listed in the World Bank's PPP library as [Underestimating Costs in Public Works Projects: Error or Lie?](https://ppp.worldbank.org/node/6171). Those are public megaprojects, and the authors argue that many of the low estimates were strategic rather than honest mistakes, so this is an analogy for agency work and not evidence about it.

A contract fixes scope on the day it's signed, which is when the estimate is least reliable. The change path is where the baseline gets corrected. Without one, every correction turns into an argument.

## Make approval a state the code checks

A status field is only useful if work refuses to start without it. Here's a minimal sketch of the rule. It's illustrative, not code from AgencyHandy, and it covers only the change order path. It leaves out recording who declined, expiring old prices and locking the price once it's approved; a real version needs all three. A directive would need its own record type with a cap that is checked as time is logged.

```ts
type Status = "requested" | "priced" | "approved" | "in_progress" | "done" | "declined";

interface ChangeRequest {
  id: string;
  projectId: string;
  summary: string;
  status: Status;
  estimateCents: number;   // client-facing price
  scheduleDays: number;    // effect on the delivery date
  approvedBy?: string;     // a user on the client side of the project
  approvedAt?: Date;
}

const NEXT: Record<Status, Status[]> = {
  requested: ["priced", "declined"],
  priced: ["approved", "declined"],
  approved: ["in_progress"],
  in_progress: ["done"],
  done: [],
  declined: [],
};

function transition(cr: ChangeRequest, to: Status): void {
  if (!NEXT[cr.status].includes(to)) {
    throw new Error(`${cr.id}: ${cr.status} -> ${to} is not allowed`);
  }
  cr.status = to;
}

export function approve(cr: ChangeRequest, clientUserId: string): void {
  transition(cr, "approved");
  cr.approvedBy = clientUserId;
  cr.approvedAt = new Date();
}

export function startWork(cr: ChangeRequest): void {
  if (!cr.approvedAt || !cr.approvedBy) {
    throw new Error(`${cr.id}: work needs a written approval on record`);
  }
  transition(cr, "in_progress");
}
```

The caller of `approve` must first check that the user belongs to the client on that project.

The check lives in `startWork`, not in a reminder email. A developer, or an automated agent, that starts work through this function can't skip the approval. Work done outside the portal is still outside its reach.

## Does a portal change the problem or only move it?

A portal changes where the record lives. What follows is a design argument, not documentation of a change-request feature in [AgencyHandy](https://agencyhandy.com). An approved change should be reachable from the project it belongs to, the files it touched and the invoice it adds to. What I haven't settled is whether a change request should be its own object or a task with price and signer fields. Both work on paper. The second is cheaper to build and harder to audit.

If clients can approve from a link rather than a login, the link has to identify who approved, which is why [sharing a portal link without creating an account](https://www.robatdasorvi.com/chapters/building/share-a-client-portal-link-without-creating-an-account) matters here. Approval rights also need enforcing below the application, so that only the project's own client can approve its changes. [Row-level security in Postgres](https://www.robatdasorvi.com/chapters/building/postgres-row-level-security-for-a-multi-tenant-agency-client-portal-design-and-pitfalls) is one way to make that a database guarantee.

## Where the model still breaks

Two gaps remain. First, a threshold invites splitting. A fifty-minute task repeated six times would never cross a per-request line, which is why the allowance above is a running total per project. That only works if every absorbed task is actually logged. Second, a client can say yes in a message thread outside the portal, and then the record describes a process that never happened. A portal can only enforce what passes through it, so the approval habit has to be part of the workflow, not an option sitting beside it.

## What changes if this is right

If the construction answer holds for portals, scope stops being a feeling in a conversation and becomes a dated record with a price and a signer. Invoices follow approvals instead of memory. An agency that wants to absorb a small change can still do it, on purpose and logged, instead of by default.