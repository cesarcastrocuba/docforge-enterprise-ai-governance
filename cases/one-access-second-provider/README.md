# One access to models, and a second provider behind it

This is the brief the enterprise AI architect, the head of the AI platform team and the finance
partner work from. Facts marked *(handbook 18.6)* or similar come from the section of the *Enterprise
AI Governance Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group funded twelve AI uses in November 2025, a decision told in *From 31 proposals
to 12 funded uses*. Its developer platform, data platform, integration platform and store edge work
well *(handbook 15.6)*. AI has no place among them. Two uses have already begun, and each has found
its own way to a model.

## 2. Business context and drivers

- **Five doors.** The digital team, marketing, the data team, a subsidiary and a supplier reach
  models in their own ways, with three contracts and 23 keys. One key was public for two days
  *(handbook 16.6)*.
- **One supplier.** Eight of the twelve uses depend on the same model provider *(handbook 18.6)*.
- **Limited hands.** The architect has eight weeks and one colleague. The platform team has four
  people for the consolidation *(handbook 15.6, 16.6)*.

## 3. Current state

| Area | At the start |
| --- | --- |
| Blocks shared by AI uses | First versions of gateway, evaluation and policy base; no description of who uses what *(dates assumed)* |
| Time from funding to a version in the test environment | 11 weeks for the first uses *(handbook 15.6)* |
| Ways to a model | Five, with 23 keys *(handbook 16.6)* |
| Share of calls to the first provider | 91% *(handbook 18.6)* |
| Critical uses with a tested alternative | 0 of 6 at another provider *(handbook 18.6)* |

## 4. The problem

*How do twelve uses share one access to models without depending on one supplier, and what happens on
the day when the shared access or the supplier fails?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Start faster | Weeks from funding to a test version | 11 | 4 *(handbook 15.6)* |
| One access | Model calls outside the gateway | Not known | None by 30 June 2026 *(date assumed)* |
| Independence | Critical uses with a tested second provider | 0 of 6 | 6 of 6 *(handbook 18.6)* |
| Continuity | Time to switch | Not possible | Within an hour *(handbook 18.6)* |
| Limited price | Additional contracts a year | None | At most 90,000 euros *(handbook 18.6)* |

## 6. Scope

**In scope:** the shared blocks for AI, the gateway, the choice of providers for critical and
sensitive uses, continuity of six uses.

**Out of scope:** the design of the gateway as a system, which the *AI Systems Architecture Handbook*
covers; continuity of order, stock and payment systems, told in the enterprise architecture examples;
AI inside purchased products.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| AI governance board | No use that stops with one supplier | Approves the providers (A) |
| Enterprise AI architect | Few blocks, used by all | Owns the reference architecture (R) |
| AI platform team | A service that lets it sleep at night | Runs the gateway (R) |
| Use teams | A quick start, no surprises | Co-authors; may deviate with a reason (C) |
| Finance partner | A price that is called a price | Checks the calculation (C) |
| Contact centre manager | Enough people when the assistant is silent | Owns the manual mode (R) |
| Board of directors | Sovereignty | Informed; set the wish (I) |

## 8. Requirements

1. Describe the shared blocks, who owns them and what a team may expect from each connection.
2. Choose providers for critical uses and for sensitive data, and record why.
3. Show what the choice costs, also in work, and what it does not bring.
4. Say what happens when a model, a provider or the gateway does not answer, and prove it.

## 9. Constraints

- Existing platforms are used wherever possible *(handbook 15.6)*.
- No use in operation is interrupted by the consolidation *(handbook 16.6)*.
- Processing in the EU and support for nine languages *(handbook 18.6)*.
- The selection takes at most four months *(handbook 18.6)*.

## 10. Assumptions and open questions

The calendar, the values of the connections, the list of critical uses, the cost of an outage and the
results of two exercises are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **reference architecture** for AI.
2. An **architecture decision record** on the providers.
3. A **total cost of ownership** over three years.
4. A **continuity plan** for the critical uses.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Reference architecture | Requirement 1 |
| Architecture decision record | Requirement 2 |
| Total cost of ownership | Requirement 3 |
| Continuity plan | Requirement 4 |

## Trade-offs accepted

- The two sensitive uses have no second provider. They can wait, and people can do the work *(assumed)*.
- One gateway means one place at which everything can stop. The retailer took the risk and gave the
  gateway the care of a critical system *(handbook 16.2)*.
- The second provider costs more than the outages it avoids. The AI governance board bought it as an insurance and
  said so *(calculation assumed)*.
- The board of directors preferred a European provider for all uses and accepted it for two, since three languages
  missed the threshold *(handbook 18.6)*.

## What happened

- **Both providers were silent.** Seven months after the selection, on a Thursday at 10:20, the first model stopped
  answering. The gateway switched as planned, and provider B did not answer either. Order assistant,
  copilot and store assistant were unavailable for two hours and 40 minutes. Manual mode worked, and
  waiting time rose to 22 minutes *(handbook 18.6)*.
- **The missing question.** A network failure in one cloud region was the cause. The first provider ran
  its European service there, and provider B came through a platform in the same region. Both had
  answered "in the EU", and both answers were correct. The matrix had 34 criteria for each provider
  and none for the combination *(handbook 18.6)*. The same three words stand in the decision record,
  in its diagram and in the continuity plan.
- **What was done.** The access to B moved to another region within a week and at no cost. The yearly
  exercise now switches off a region and no longer a model. In the first one, the gateway itself turned
  out to run there. That was corrected before the next failure *(handbook 18.6)*.
- **The layers were counted.** The retailer's 31 suppliers of AI had looked diverse. Twenty-two of them
  rested on two model providers, and 26 ran in the same cloud region *(handbook 18.4)*.
- **The platform earned its place.** Of 14 uses examined after a year, nine followed all blocks, and
  the first provider's share of calls fell to 58%, also because new uses chose among three contracts *(handbook 15.6, 18.6; reason assumed)*.

## Provenance

The facts come from Sections 15.1 to 15.6, 16.2, 16.4, 16.6, 18.4 and 18.6 of the *Enterprise AI
Governance Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [An open model in product search](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/open-model-search/index.html)
- *AI systems architecture cases*: [Every target was met](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/speed-cost-continuity/index.html)
- *AI software engineering cases*: [Unknown is a value](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/order-assistant-component/index.html)

## Documents

- [A Second Provider for Six Critical Uses and a Third for Sensitive Data](adr/0001-second-provider-for-six-critical-uses/draft.md)
- [Continuity Plan: Six Critical AI Uses](bcdr/draft.md)
- [Reference Architecture: AI on Four Existing Platforms](reference-arch/draft.md)
- [Total Cost of Ownership: A Second Model Provider](tco/draft.md)

Source: [Enterprise AI Governance Handbook](https://cesarcastrocuba.github.io/handbook-enterprise-ai-governance/manuscript/chapters/ch18-sourcing-models-and-vendors.html), section 15.6, 16.6, 18.6.
