# Value Stream: Solve an Order Problem

*The assistant answered faster, and the refund still took four days*

2026-11-06
<a id="sec-overview"></a>

# Value Stream Overview

The order assistant went live on 2 March 2026 in front of the old process. It answered well. Behind it, nothing had changed: six queues, three approval steps for a refund and a target of six minutes per contact [1]. A customer who wanted money back now had a pleasant conversation and then waited four days, as before.

The chief operating officer asked for a redesign of the flow within ten weeks and without additional staff [1]. This document describes the result. It starts with a sentence that all participants signed on the first day:

> The customer knows where the order is, or the problem is solved, in a single contact.

About 230 agents answer the contacts of this stream, 600,000 a year before the redesign [1]. Two of its characteristics matter for what follows. Most contacts are simple questions, and most of the work lies in the few that are not.

This document follows [TOGAF Series Guide: Value Streams (G178, The Open Group)](https://pubs.opengroup.org/togaf-standard/business-architecture/value-streams.html) and Business Architecture Guild, A Guide to the Business Architecture Body of Knowledge (BIZBOK Guide), section 2.3 Value Stream Mapping. It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-diagram"></a>

# Value Stream Diagram

Five stages lead from a broken promise to a cause that has an owner. The first happens before the customer writes, and the last after the customer has left. Neither existed in the old process.

<a id="fig-value-stream"></a>

![Elements: Customer with a question or a problem about (value-trigger), Tell First (value-stage), Customer Communication (value-capability), Order Orchestration (value-capability), Understand the Problem (value-stage), Customer Order Service (value-capability), Stock Visibility (value-capability), Act Within Limits (value-stage), Customer Order Service (value-capability), Returns Management (value-capability), Order Payment Handling (value-capability), Decide the Hard Case (value-stage), Customer Order Service (value-capability), Close and Learn (value-stage), Customer Feedback Management (value-capability), Customer Order Service (value-capability), Knows where the order is, or has the problem (value-item). Relations: related; related; related; related; related; related; related; related; related; related; related.](draft_files/diagram-1.svg)

Figure 1. Value stream diagram: Solve an Order Problem

<a id="sec-stages"></a>

# Value Stream Stages

<a id="tbl-value-stream-stages"></a>**Table 1.** Value stream stages

| Value Stream Stage | Description | Participating Stakeholders | Entrance Criteria | Exit Criteria | Value Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tell First** | A delay, a partial delivery or a refund is announced before the customer asks. | Customer, E-commerce operations | An event changes what the customer was promised | The customer knows what happened and what comes next | A question that need not be asked |
| **Understand the Problem** | The assistant finds the order, names the problem and shows the facts with their source. | Customer | The customer writes or calls about an order | The problem and the order are confirmed by the customer | A problem understood once |
| **Act Within Limits** | The assistant changes, cancels or starts a return, up to a limit that the system enforces. | Customer, Warehouse | The problem is one the assistant may solve | The action is done and confirmed, or a limit is reached | A problem solved in the same conversation |
| **Decide the Hard Case** | An agent receives the facts, the steps taken and the open question, and decides. | Customer, Service agent | A limit, a sensitive topic, a third attempt or the customer's wish | The decision is made and explained to the customer | A fair decision by a person |
| **Close and Learn** | The case is closed; supervisors read a sample and change a rule, a text or a message. | Supervisor, Policy owner | The case is solved | The cause is recorded and an owner has it | A problem that will not come back |

<a id="sec-reasons"></a>

## Each reason gets the simplest treatment

The group sorted the contacts by reason and gave each the simplest solution that ends the problem [1].

<a id="tbl-reasons"></a>**Table 2.** Reasons for contact and their treatment [1]

| Reason for contact | Share | New treatment | Highest authority of the assistant |
| :--- | ---: | :--- | :--- |
| Where is my order? | 45% | Message before the question; the assistant answers the rest | 1 Informs |
| Return and refund | 22% | One conversation; the refund starts when the parcel is scanned | 4 Acts, up to 20 euros |
| Change or cancel | 17% | The assistant acts until the order is packed | 4 Acts, until packing |
| Damaged or missing item | 10% | A person decides; the assistant collects facts and photos | 3 Acts after approval |
| Other and sensitive topics | 6% | Straight to a person | None |

Nearly half of the customers ask where the order is, because we knew about the delay and did not say so. A message sent in time makes the question unnecessary.

**How this fits the business case.** The case of October 2025 knew two topics, and its gates rest on them. "Order status and delivery", with 55% of the contacts, holds the first and the fourth row of the table. "Returns and refunds", with 45%, holds the other three [2]. The finer list shows what the two halves had hidden: only 22% of the contacts concern a return, and at least 16% end with a person's decision, however good the assistant becomes. The refunds above 20 euros come on top. They are about two returns in three, or 15% of all contacts, and an agent approves each of them [2].

<a id="sec-return"></a>

## One return, one conversation

[Figure 2](#fig-return) follows the most common case that used to need several contacts. The assistant sends the label. The scan of the parcel starts the refund, and nobody has to remember it. An agent sees the case only when the policy does not cover it or the amount is above the limit.

<a id="fig-return"></a>

![The customer asks for a return. The assistant checks whether the policy covers it. If not, an agent decides. If it does, the assistant sends a label, the warehouse scans the parcel, and the assistant checks the amount. Up to 20 euros the refund is paid at once; above it, an agent approves the refund first.](draft_files/diagram-2.svg)

Figure 2. Swimlane diagram: A return in the redesigned flow

Three approval steps became one limit and one weekly sample [1]. A second limit of 5,000 euros a day, from the AI principles, stops a mistake that repeats itself. Both limits sit in the payment service, because a customer can talk an assistant out of a rule that exists only in its instructions.

<a id="sec-cross_map"></a>

# Capability Cross-Mapping

<a id="tbl-capability-cross-map"></a>**Table 3.** Value stream to capability cross-mapping

| Business capability | Tell First | Understand the Problem | Act Within Limits | Decide the Hard Case | Close and Learn |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Customer Communication | ● |   |   |   |   |
| Order Orchestration | ● |   |   |   |   |
| Customer Order Service |   | ● | ● | ● | ● |
| Stock Visibility |   | ● |   |   |   |
| Returns Management |   |   | ● |   |   |
| Order Payment Handling |   |   | ● |   |   |
| Customer Feedback Management |   |   |   |   | ● |

Customer Order Service enables four of the five stages, so the assistant and the agents need the same knowledge. The agents' copilot had the approved policies from its start in March. The redesign added the unwritten exceptions, and both now use one knowledge base, so a customer hears the same answer in every channel [1].

<a id="sec-assessment"></a>

# Assessment and Opportunities

<a id="sec-designs"></a>

## Three designs, the same 400 cases

<a id="tbl-designs"></a>**Table 4.** Designs compared in April and May 2026 [1]

| Design | Core idea | Result in the comparison |
| :--- | :--- | :--- |
| Assistant in front | Answers first, then the old process | Resolves questions, not problems; refunds still take four days |
| Copilot only | Extend the agents' copilot, in use since March | Accepted by everyone; customers wait as long as before |
| **Redesigned flow** | Prevent, answer, act within limits, hand over | **Chosen:** 60% of cases need no second step |

The first design was what we already had. The second was the favourite of the first meeting, because it asked nobody to change a process. Both speed up one step. The refund did not wait for a slow agent. It waited in a queue for a second signature.

<a id="sec-results"></a>

## What changed after four months

*Added in version 1.1.0. The new flow started on 1 July 2026.*

<a id="tbl-results"></a>**Table 5.** Results of the redesign [1]

| Measure | Before | October 2026 |
| :--- | ---: | ---: |
| Contacts avoided by messages, share of all contacts | 0% | 8% |
| Median time from return request to refund | 4 days | 1 day |
| Customers who needed a second contact | 27% | 16% |
| Average handling time of an agent | 6 min | 6.5 min |

**The last line is a success.** The short contacts no longer reach the agents, so the average case is harder and takes half a minute longer. Under the old target of six minutes, this result would have been reported as a failure. The target was abolished before the start and replaced by the third line of the table [1].

The 27% and the 16% count customers who had to come back for the same problem, at any time and in any channel. The business case of the assistant reports another figure, 9%, which counts contacts repeated within seven days [2]. Both are correct, and they must not appear in the same chart.

**How a refund can take one day.** About six returns in ten are handed in at a store, where the parcel is scanned at the counter, often on the day of the request. Parcels sent by carrier still take three to five days until the scan. The median therefore describes the store returns, and we report both groups separately from November [2].

**Why the messages came late.** The business case of October 2025 had recommended them at once. The carrier events reached the order system only with the spring release, and nobody had been named to push for them earlier [2].

<a id="sec-limit"></a>

## How the limit was raised

From July to September an agent approved every refund that the assistant prepared. For 4,000 refunds of up to 20 euros, drawn by lot, the agent first decided without seeing the proposal. Both agreed in 98.6% [3]. The head of customer operations then allowed refunds up to 20 euros without approval, from 1 October.

The way back is written down too. The limit goes back to zero on the same day if there is an incident, a new model, a new returns policy or a clear change in the type of cases. One supervisor is enough to do it [3] [2].

We looked at the 56 disagreements one by one. In 41 the agent had been more generous than the policy. That is no error of the assistant, and it told the policy owner where the policy is too strict. In the other 15 the assistant had missed a detail in the customer's message, for amounts of 12 euros on average. None met our definition of a serious error [2].

<a id="sec-gaps"></a>

## What still falls short

<a id="tbl-gaps"></a>**Table 6.** Gaps after four months [2]

| Gap | Stage | Next step | Owner |
| :--- | :--- | :--- | :--- |
| One message in five about a delay arrives after the customer has asked | Tell First | Carrier events every 15 minutes, not hourly | E-commerce operations |
| Damaged items need photos twice in one case of six | Understand the Problem | Say at the start which photo is needed | Customer assistant team |
| Causes are recorded, and buyers do not see them | Close and Learn | Monthly list per supplier | Policy owner for returns |

<a id="sec-questions"></a>

# Open Questions

- **Address changes after packing.** Drivers can redirect a parcel, and the assistant cannot ask them. The transport team decides by February 2027.
- **A higher refund limit.** Agents ask for 50 euros. The evidence covers small amounts only, so the answer is a new sample, not an extrapolation. The AI principles allow commitments of 20 euros per case and 5,000 euros a day. The AI governance board can propose a change, and only the board of directors can make it.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 7.6: Worked Example — Redesigning Customer Order Service*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch07-ai-in-the-business-architecture.qmd
2. DocForge enterprise AI governance examples (2026). *Work around assistants case: illustrative assumptions (cases/work-around-assistants/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 7.2: Decision Rights Between People and Machines*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch07-ai-in-the-business-architecture.qmd
