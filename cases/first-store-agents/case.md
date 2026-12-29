---
title: The first store agents
summary: Three agents may act in 24 stores, each within a short written mandate. Two of them raise the waste that they should lower, and no alarm is raised. The documents show the mandate after the event, the review without blame and the sheet that the board reads.
source:
  title: Enterprise AI Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
  section: "19.6, 21.5, 22.6"
---
# The first store agents

This is the brief that the head of store replenishment, the head of store operations and the analyst of
the AI governance office work from. Facts marked *(handbook 19.6)* or similar come from the section of
the *Enterprise AI Governance Handbook* named in brackets; figures marked *(assumed)* are illustrative
and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs 220 stores, 40 of them from an acquired chain. In the second year of its
AI programme it has a register, a gateway and a governance board, told in the earlier cases. Order
proposals for fresh goods have worked since the summer of 2026, and an employee confirms each of
them.

## 2. Business context and drivers

- **Too many confirmations.** A store would have to confirm 240 proposals a day *(handbook 19.6)*.
- **Three candidates.** One agent orders fresh goods, one reduces prices close to the expiry date, and
  one orders repairs for refrigerators *(handbook 19.6)*.
- **Four reports.** The board of directors receives four reports on AI with 23 different numbers *(handbook 22.6)*.
- **A ceiling made for refunds.** The board of directors allows an agent to commit the company to 20 euros per case and 5,000 euros a day *(handbook 2.2)*. No agent can fill the shelves of 24 stores with that.

## 3. Current state

| Area | January 2027 |
| --- | --- |
| Agents found with effects on business systems | 15, six of them never called agents *(handbook 19.1)* |
| Authority of the three candidates | Proposals only |
| Tests | Each agent alone, with good results *(handbook 19.6)* |
| Effort for reports to the board | 31 working days a quarter *(handbook 22.6)* |

## 4. The problem

*How can an enterprise let software act on its behalf, remain responsible for the result, and tell its
board the truth about it on one sheet?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Relief | Hours a week per store for orders and labels | Before the pilot | 5 fewer *(target assumed)* |
| Less waste | Fresh food thrown away | Before the pilot | 10% less *(target assumed)* |
| Control | Actions that employees can reverse | None | All with two taps, orders until the supplier accepts *(handbook 19.6; condition assumed)* |
| One truth | Days of work for a quarterly report | 31 | 4 *(handbook 22.6)* |

## 6. Scope

**In scope:** three agents in 24 stores, their mandates, the event of May 2027, the first common report.

**Out of scope:** the architecture of the control point, which belongs to the *AI Systems Architecture
Handbook*; security incidents with agents, told in the detection and response examples; agents of
customers.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of store replenishment | Full shelves | Owns the order agent (A) |
| Owner of the price agent | Little waste | Owns the price agent (A) |
| Head of store operations | Stores that work | Owns the waste per store after the event (A) |
| Store managers | Control over their own store | May stop an agent in the store (R) |
| AI governance board | Limits that hold | Approves mandates (A) |
| Works council | Rights of employees | Agreed to a pilot of six months (C) |
| Board of directors | Goals, limits, duties | Sets the ceiling for what agents may commit; decides on requests (A) |

## 8. Requirements

1. State in writing what an agent may do, who answers for it and how it is stopped.
2. Explain the event without blame, with causes that lead to actions.
3. Report to the board on one sheet with an appendix, including something that went badly.

## 9. Constraints

- Limits are enforced outside the model *(handbook 19.3)*.
- On 20 January 2027 the board of directors set a separate ceiling for the three agents, in at most 24 stores and until 31 January 2028 *(decision assumed)*: orders of 300 euros per article and 4,000 euros per store and day, price reductions of 1,500 euros per store and day, repairs of 200 euros each. The mandates may go lower and never higher.
- The pilot lasts six months *(handbook 19.6)*, and the board and the works council extended it to the
  end of September *(assumed)*.
- The report is ready within five working days after the quarter *(handbook 22.6)*.

## 10. Assumptions and open questions

Dates, the limits beyond those of the handbook, the parts of the loss, the thresholds and six of the
twelve measures are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the authors

1. An **agent mandate** for ordering fresh goods, corrected after the event.
2. A **postmortem** of the event.
3. A **report to the board** for the quarter.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Agent mandate | Requirement 1 |
| Postmortem | Requirement 2 |
| Report to the board | Requirement 3 |

## Trade-offs accepted

- In 24 stores, the order agent may commit up to 96,000 euros a day, almost twenty times the general ceiling. The board of directors accepted this for one year, in writing and for these stores only *(assumed)*.
- Small errors below the limit are accepted, because 240 confirmations a day would control nothing
  *(handbook 19.3, 19.6)*.
- After the correction, shelves are empty a little more often *(assumed)*.
- The handbook's report has one page. Here two events went badly and the form needs both sides of a
  sheet *(assumed)*.
- One sheet leaves things out. The dashboard remains as an appendix for those who want more
  *(handbook 22.6)*.

## What happened

- **The stores.** Order and price agent did not meet in a loop again *(assumed)*. By the end of the second year, 19
  agents were registered, and a monthly page shows which of them influence the same data
  *(handbook 19.5)*.
- **The requests.** The board of directors had the data protection authority informed, set the limit for losses at 100,000 euros a quarter and ended the two uses. It left the 60 stores open until it had read a corrected report *(assumed)*, for the reason that follows.
- **The first line of the report was wrong.** The team of the order assistant was invited to the board
  meeting. In the same week the head of store operations reported that the service desks were busier
  than ever. Of the customers whose contact counted as solved, 20% came back within seven days through
  another channel, usually a store. A year earlier it had been 9% *(handbook 22.6)*.
- **The cause was a button.** The new design of June had moved "speak to a person" from the first level
  into a menu. The test for the button was still passed. Without repeated contacts, the assistant had
  solved 37% and not 46% *(handbook 22.6)*. The cost per solved contact was wrong with it: about 2.04
  euros and not 1.64 *(calculated)*.
- **The clue was on the page.** The appendix says that the measure counts messages and telephone only.
  Nobody asked what that leaves out *(assumed)*.
- **What was done.** The button returned on the same day. The next report began with the correction, and
  each main measure now has a counterpart. The head of store operations, who had not been on the
  distribution list, receives the page in advance *(handbook 22.6)*.
- **The same lesson twice.** In May, an average hid nine stores. In October, a definition hid a channel.
  Both times a person in a store knew before the numbers did.

## Provenance

The facts come from Sections 2.2, 11.1, 13.6, 19.1, 19.3, 19.5, 19.6, 21.5, 22.2 and 22.6 of the *Enterprise AI
Governance Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Delegated authority for the contact-centre agent](https://cesarcastrocuba.github.io/docforge-security-architecture/site/contact-centre-agent/index.html)
- *Detection and incident response cases*: [When the agent is the incident](https://cesarcastrocuba.github.io/docforge-detection-response/site/agent-incident/index.html)
- *AI systems architecture cases*: [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html)
