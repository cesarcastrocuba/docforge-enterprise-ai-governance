---
title: Flows that nobody had ordered
summary: A helper built in an afternoon sends quotations with last year's prices. The company then finds 140 agents and flows built by employees. The documents choose where such flows may run, who may build them and which risks remain.
source:
  title: Enterprise AI Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
  section: "13.1, 19.1, 19.2, 19.3, 19.4, 19.5"
---
# Flows that nobody had ordered

This is the brief that the head of digital workplace, the enterprise AI architect and the security
architect work from. Facts marked *(handbook 19.1)* or similar come from the section of the *Enterprise
AI Governance Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs 220 stores, 40 of them from an acquired chain. In 2026 it introduced an
office suite whose tools let every employee draw a flow or describe an agent, without code. Nobody
had planned for what came next, because nothing had been bought for it.

## 2. Business context and drivers

- **One quotation too many.** A sales assistant for business customers built an agent that answered
  enquiries with quotations. It took the prices from a table of the previous year *(handbook 19.1)*. In
  five weeks it sent 43 quotations, and nine were accepted. It was stopped on 5 October 2026, the day on
  which it was found *(assumed)*.
- **Not an exception.** A search in the administration reports found 140 personal agents. Most of them
  sorted e-mails *(handbook 19.1)*.
- **A real need.** The builders had asked the IT department for help and had been given a date in the
  following year *(assumed)*. Blocking everything would remove the help and keep the need.
- **Many offers.** Four kinds of platform had already been proposed or were in use, each with a
  different supplier *(assumed)*.

## 3. Current state

| Area | End of October 2026 |
| --- | --- |
| Agents and flows built by employees | 140 *(handbook 19.1)* |
| Only sort or summarise the builder's own mail | 96 *(assumed)* |
| Only work on the builder's own files | 27 *(assumed)* |
| Used by others, or write to another system or to the outside | 17 *(assumed)* |
| With a named owner other than the builder | 0 *(assumed)* |
| Rules for building | A sentence in the acceptable use policy *(assumed)* |

## 4. The problem

*How can employees automate their own work quickly, without the company depending on flows that nobody
knows, nobody tests and only one person can repair?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target for June 2027 |
| --- | --- | --- | --- |
| Help quickly | Working days from idea to a permitted personal flow | Unknown, no rule | 1 *(assumed)* |
| Know | Flows of the team and enterprise zone with owner and deputy | 0 of 17 | All 13 that remain *(assumed)* |
| Limit | Flows that write to the outside without a person | 6 | 0 *(assumed)* |
| Stop | Time to stop one flow without its builder | Not tested | 15 minutes *(assumed)* |

## 6. Scope

**In scope:** flows and agents that employees build without code, the platforms for them, the zones and
the risks of the first half-year.

**Out of scope:** agents with a mandate, told in the case on the first store agents; coding agents of
developers; agents of customers.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of digital workplace | A tool that people use | Owns the platform and the zones (A) |
| Enterprise AI architect | Few platforms, clear limits | Recommends the platform (R) |
| Security architect | No keys in unknown places | Approves connectors (A) |
| Head of business customers | Correct quotations, quick answers | Owns the quotation flow (A) |
| Builders in the departments | Less copying by hand | Build within their zone (R) |
| AI governance board | An overview | Approves the frame (A) |
| Works council | No observation of individuals | Consulted on run histories (C) |

## 8. Requirements

1. Choose the kind of platform for each use, and name what happens to the others.
2. Say who may build what, with which connections and for whom, so that the platform can enforce it.
3. Give each of the 17 far-reaching flows a future: keep, rebuild or end.
4. Name the risks that remain, with owners and dates.

## 9. Constraints

- A platform may not be used for company data if connections cannot be restricted centrally
  *(assumed; after handbook 19.2)*.
- Outside the personal zone, an agent that causes effects needs an owner, an identity and a mandate
  *(handbook 19.2, 19.3)*. For the team zone, a standard mandate is enough *(handbook 19.2)*.
- One or two platforms for general use, others only with a reason and an end date *(handbook 19.5)*.
- No new purchase before the next budget year begins in October 2027. The suite and the integration
  platform are licensed *(assumed)*.

## 10. Assumptions and open questions

Dates, the division of the 140 flows, the damage, scores and thresholds are illustrative;
`assumptions.yaml` lists them. **Products appear only as examples of a kind of platform.** What is said
about them comes from their public documentation, read in November and December 2026 and checked again
until 25 December. They were not tested, and the
scores rate the kind of platform in Quillmere's situation and not the products.

## 11. What is asked of the authors

1. A **technology evaluation** of four kinds of platform.
2. An **operating model** with the zones and the future of the 17 flows.
3. A **risk register** for the first half-year.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology evaluation | Requirement 1 |
| Operating model | Requirements 2 and 3 |
| Risk register | Requirement 4 |

## Trade-offs accepted

- The chosen platform is weak on exit. Drawings cannot be moved to another platform, so rules and test
  cases are kept outside it.
- Personal flows receive no individual check. A collective rule and technical limits replace it.
- Builders lose the connection to the outside. Five flows write only drafts from 21 December 2026, the
  quotation flow among them, and a person sends the messages.

## What happened

- **The trial.** Four statements held at the first attempt. The fifth failed: a personal flow could still
  send through a connector that a colleague had built. Such connectors were blocked in the personal zone,
  and the repeated test held on 2 February. Since a statement had failed, the board had to decide again.
  It saw both results on 3 February and agreed to open the zones on 8 February *(assumed)*.
- **The measures in June 2027.** A permitted personal flow took one day. All 13 flows had an owner and a
  deputy, none wrote to the outside without a person, and the last exercise of stopping took nine
  minutes *(assumed)*.
- **The quotations.** All nine accepted quotations were honoured, for 6,800 euros less than the current
  prices *(assumed)*. The flow now drafts the text, and the price comes from the price service
  *(assumed)*.
- **The question every six months.** In August 2027, the first confirmation of need was due. For about one
  flow in seven, the click never came *(after handbook 19.2)*, and those flows were paused. Two people
  complained *(assumed)*.
- **The flow that nobody missed for a quarter.** One paused flow prepared figures for a yearly report.
  Its owner had not entered the longer rhythm, although the rule existed. The start page now asks for it
  *(assumed)*.
- **The queue moved.** Builders now wait for connectors and not for the IT department. The security
  architect answers within five working days, and in March 2027 it was eleven *(assumed)*.

## Provenance

The facts come from Sections 13.1, 19.1, 19.2, 19.3, 19.4 and 19.5 of the *Enterprise AI Governance
Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html)
- *Security architecture cases*: [Delegated authority for the contact-centre agent](https://cesarcastrocuba.github.io/docforge-security-architecture/site/contact-centre-agent/index.html)
