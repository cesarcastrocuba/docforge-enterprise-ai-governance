---
title: "Value Stream: Solve an Order Problem"
doc_type: "value-stream"
subtitle: "The assistant answered faster, and the refund still took four days"
value_stream: "Solve an Order Problem"
stakeholder: "Customer with a question or a problem about an order"
value: "Knows where the order is, or has the problem solved, in one contact"
version: "1.1.0"
status: "Approved"
owner: "Head of customer operations"
language: "en"
date: "2026-11-06"
diagram_style: classic
data:
  stages: "data/stages.yaml"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of customer operations"
  reviewers:
    - "Enterprise AI architect"
    - "Finance partner"
    - "Works council"
    - "Four service agents who took part"
  approvers:
    - "Chief operating officer"
  history:
    - version: "1.0.0"
      date: "2026-06-12"
      author: "Head of customer operations and enterprise AI architect"
      changes: "Three designs compared on 400 cases; redesigned flow, limits and measures"
    - version: "1.1.0"
      date: "2026-11-06"
      author: "Head of customer operations"
      changes: "Measured after four months; refund limit raised from approval of each case to 20 euros on 1 October"
---

# Value Stream Overview {#sec-overview}

The order assistant went live on 2 March 2026 in front of the old process. It answered well. Behind it, nothing had changed: six queues, three approval steps for a refund and a target of six minutes per contact [@crew-handbook-7-6]. A customer who wanted money back now had a pleasant conversation and then waited four days, as before.

The chief operating officer asked for a redesign of the flow within ten weeks and without additional staff [@crew-handbook-7-6]. This document describes the result. It starts with a sentence that all participants signed on the first day:

> The customer knows where the order is, or the problem is solved, in a single contact.

About 230 agents answer the contacts of this stream, 600,000 a year before the redesign [@crew-handbook-7-6]. Two of its characteristics matter for what follows. Most contacts are simple questions, and most of the work lies in the few that are not.

<!-- standards -->

# Value Stream Diagram {#sec-diagram}

Five stages lead from a broken promise to a cause that has an owner. The first happens before the customer writes, and the last after the customer has left. Neither existed in the old process.

<!-- value-stream-diagram -->

# Value Stream Stages {#sec-stages}

<!-- value-stream-stages -->

## Each reason gets the simplest treatment {#sec-reasons}

The group sorted the contacts by reason and gave each the simplest solution that ends the problem [@crew-handbook-7-6].

| Reason for contact | Share | New treatment | Highest authority of the assistant |
| :--- | ---: | :--- | :--- |
| Where is my order? | 45% | Message before the question; the assistant answers the rest | 1 Informs |
| Return and refund | 22% | One conversation; the refund starts when the parcel is scanned | 4 Acts, up to 20 euros |
| Change or cancel | 17% | The assistant acts until the order is packed | 4 Acts, until packing |
| Damaged or missing item | 10% | A person decides; the assistant collects facts and photos | 3 Acts after approval |
| Other and sensitive topics | 6% | Straight to a person | None |

: Reasons for contact and their treatment [@crew-handbook-7-6] {#tbl-reasons}

Nearly half of the customers ask where the order is, because we knew about the delay and did not say so. A message sent in time makes the question unnecessary.

**How this fits the business case.** The case of October 2025 knew two topics, and its gates rest on them. "Order status and delivery", with 55% of the contacts, holds the first and the fourth row of the table. "Returns and refunds", with 45%, holds the other three [@crew-assumptions]. The finer list shows what the two halves had hidden: only 22% of the contacts concern a return, and at least 16% end with a person's decision, however good the assistant becomes. The refunds above 20 euros come on top. They are about two returns in three, or 15% of all contacts, and an agent approves each of them [@crew-assumptions].

## One return, one conversation {#sec-return}

@fig-return follows the most common case that used to need several contacts. The assistant sends the label. The scan of the parcel starts the refund, and nobody has to remember it. An agent sees the case only when the policy does not cover it or the amount is above the limit.

```diagram
type: swimlane
id: fig-return
title: "A return in the redesigned flow"
alt: "The customer asks for a return. The assistant checks whether the policy covers it. If not, an agent decides. If it does, the assistant sends a label, the warehouse scans the parcel, and the assistant checks the amount. Up to 20 euros the refund is paid at once; above it, an agent approves the refund first."
lanes:
  - {id: customer, label: Customer}
  - {id: assistant, label: Assistant}
  - {id: agent, label: Service agent}
  - {id: back, label: Scan and payment}
steps:
  - {id: ask, lane: customer, kind: task, label: "Asks for a return", at: 0}
  - {id: check, lane: assistant, kind: decision, label: "Covered?", at: 0}
  - {id: judge, lane: agent, kind: task, label: "Decides the case", at: 0}
  - {id: label, lane: assistant, kind: task, label: "Sends the label", at: 1}
  - {id: scan, lane: back, kind: task, label: "Scans the parcel", at: 1}
  - {id: limit, lane: assistant, kind: decision, label: "Up to 20 euros?", at: 2}
  - {id: approve, lane: agent, kind: task, label: "Approves the refund", at: 3}
  - {id: pay, lane: back, kind: task, label: "Pays the refund", at: 4}
flows:
  - {from: ask, to: check}
  - {from: check, to: judge, label: "no"}
  - {from: check, to: label, label: "yes"}
  - {from: label, to: scan}
  - {from: scan, to: limit}
  - {from: limit, to: approve, label: "no"}
  - {from: limit, to: pay, label: "yes"}
  - {from: approve, to: pay}
```

Three approval steps became one limit and one weekly sample [@crew-handbook-7-6]. A second limit of 5,000 euros a day, from the AI principles, stops a mistake that repeats itself. Both limits sit in the payment service, because a customer can talk an assistant out of a rule that exists only in its instructions.

# Capability Cross-Mapping {#sec-cross_map}

<!-- capability-cross-map -->

Customer Order Service enables four of the five stages, so the assistant and the agents need the same knowledge. The agents' copilot had the approved policies from its start in March. The redesign added the unwritten exceptions, and both now use one knowledge base, so a customer hears the same answer in every channel [@crew-handbook-7-6].

# Assessment and Opportunities {#sec-assessment}

## Three designs, the same 400 cases {#sec-designs}

| Design | Core idea | Result in the comparison |
| :--- | :--- | :--- |
| Assistant in front | Answers first, then the old process | Resolves questions, not problems; refunds still take four days |
| Copilot only | Extend the agents' copilot, in use since March | Accepted by everyone; customers wait as long as before |
| **Redesigned flow** | Prevent, answer, act within limits, hand over | **Chosen:** 60% of cases need no second step |

: Designs compared in April and May 2026 [@crew-handbook-7-6] {#tbl-designs}

The first design was what we already had. The second was the favourite of the first meeting, because it asked nobody to change a process. Both speed up one step. The refund did not wait for a slow agent. It waited in a queue for a second signature.

## What changed after four months {#sec-results}

*Added in version 1.1.0. The new flow started on 1 July 2026.*

| Measure | Before | October 2026 |
| :--- | ---: | ---: |
| Contacts avoided by messages, share of all contacts | 0% | 8% |
| Median time from return request to refund | 4 days | 1 day |
| Customers who needed a second contact | 27% | 16% |
| Average handling time of an agent | 6 min | 6.5 min |

: Results of the redesign [@crew-handbook-7-6] {#tbl-results}

**The last line is a success.** The short contacts no longer reach the agents, so the average case is harder and takes half a minute longer. Under the old target of six minutes, this result would have been reported as a failure. The target was abolished before the start and replaced by the third line of the table [@crew-handbook-7-6].

The 27% and the 16% count customers who had to come back for the same problem, at any time and in any channel. The business case of the assistant reports another figure, 9%, which counts contacts repeated within seven days [@crew-assumptions]. Both are correct, and they must not appear in the same chart.

**How a refund can take one day.** About six returns in ten are handed in at a store, where the parcel is scanned at the counter, often on the day of the request. Parcels sent by carrier still take three to five days until the scan. The median therefore describes the store returns, and we report both groups separately from November [@crew-assumptions].

**Why the messages came late.** The business case of October 2025 had recommended them at once. The carrier events reached the order system only with the spring release, and nobody had been named to push for them earlier [@crew-assumptions].

## How the limit was raised {#sec-limit}

From July to September an agent approved every refund that the assistant prepared. For 4,000 refunds of up to 20 euros, drawn by lot, the agent first decided without seeing the proposal. Both agreed in 98.6% [@crew-handbook-7-2]. The head of customer operations then allowed refunds up to 20 euros without approval, from 1 October.

The way back is written down too. The limit goes back to zero on the same day if there is an incident, a new model, a new returns policy or a clear change in the type of cases. One supervisor is enough to do it [@crew-handbook-7-2] [@crew-assumptions].

We looked at the 56 disagreements one by one. In 41 the agent had been more generous than the policy. That is no error of the assistant, and it told the policy owner where the policy is too strict. In the other 15 the assistant had missed a detail in the customer's message, for amounts of 12 euros on average. None met our definition of a serious error [@crew-assumptions].

## What still falls short {#sec-gaps}

| Gap | Stage | Next step | Owner |
| :--- | :--- | :--- | :--- |
| One message in five about a delay arrives after the customer has asked | Tell First | Carrier events every 15 minutes, not hourly | E-commerce operations |
| Damaged items need photos twice in one case of six | Understand the Problem | Say at the start which photo is needed | Customer assistant team |
| Causes are recorded, and buyers do not see them | Close and Learn | Monthly list per supplier | Policy owner for returns |

: Gaps after four months [@crew-assumptions] {#tbl-gaps}

# Open Questions {#sec-questions}

- **Address changes after packing.** Drivers can redirect a parcel, and the assistant cannot ask them. The transport team decides by February 2027.
- **A higher refund limit.** Agents ask for 50 euros. The evidence covers small amounts only, so the answer is a new sample, not an extrapolation. The AI principles allow commitments of 20 euros per case and 5,000 euros a day. The AI governance board can propose a change, and only the board of directors can make it.
