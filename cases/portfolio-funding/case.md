---
title: From 31 proposals to 12 funded uses
summary: The retailer collects every AI idea in the company, tests eighteen, stops six in public, and funds twelve in an order that its foundations and its people can carry.
source:
  title: Enterprise AI Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
  section: "4.6, 5.6, 6.6"
---
# From 31 proposals to 12 funded uses

This is the brief the enterprise AI architect and the finance partner work from. Facts marked
*(handbook 5.6)* or similar come from the section of the *Enterprise AI Governance Handbook*
named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group approved its AI strategy on 12 September 2025: three capabilities in
depth, which are order service, forecasting and product content, and a list of what will not be
done now. The first case, *From 12 known uses to 47*, tells how it got there. The strategy
raised a practical question on the next working day. Every sponsor with an AI idea now had a
direction to quote and a budget to ask for.

## 2. Business context and drivers

- **Ideas everywhere.** AI proposals waited in e-mails, project plans, supplier offers and three
  different forms. The oldest was fourteen months old *(handbook 5.6)*.
- **Answers nowhere.** The median wait for an answer was nine weeks *(handbook 5.3)*.
- **A case nobody believed.** The first proposal for the order assistant promised to automate half
  of all contacts, with one cost line of 50,000 euros. The finance partner declined to present it
  *(handbook 4.6)*.
- **More wishes than money.** The seven uses in the focus capabilities asked for 2.6 million euros.
  The strategy gave them 1.8 million *(handbook 6.6)*.

## 3. Current state

| Area | September 2025 |
| --- | --- |
| Proposals waiting | 31, of which 19 name a product and no problem *(handbook 5.6)* |
| Proposals with a baseline | 16% *(handbook 5.6)* |
| AI budget | 3.0 million euros a year: 1.8 focus, 0.75 foundations, 0.45 literacy and experiments *(handbook 6.6)* |
| Order contacts answered by staff, web shop and app | About 600,000 a year; a simple one costs 3.80 euros in full, 3.10 avoidable *(handbook 4.6)* |
| Model access | One supplier for eight uses, reached through five accesses under three contracts *(handbook 6.2)* |
| Testing capacity | Three uses at the same time *(handbook 6.6)* |

## 4. The problem

*Which AI ideas deserve money, how much must each one prove before it gets more, and in which order
can we deliver them?* A score alone cannot answer. It rates a use that needs a missing foundation as
if it stood alone, and it gives a promise the same weight as a measurement.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Answer every idea | Median time to an answer | Nine weeks | Ten working days *(handbook 5.3)* |
| Pay for evidence first | Uses funded without a test or a check with real users | Not known | None *(target assumed)* |
| Keep the focus | Share of AI money on focus capabilities | About 20% | 60% *(handbook 2.6)* |
| Finish what is started | Median time from funding to first release | 31 weeks | 20 weeks *(target assumed)* |
| Turn effect into money | Uses with a baseline and a benefits check | One use of nine reviewed | All *(target assumed)* |

## 6. Scope

**In scope:** the triage of the 31 proposals; the business case of the order assistant; one of the
eighteen tests in full; the order, the money and the conditions of the twelve funded uses.

**Out of scope:** the design of the order assistant, which the
[enterprise architecture examples](https://github.com/cesarcastrocuba/docforge-enterprise-architecture)
cover; the change of the service process, which is the next case; the reference architecture of the
AI platform.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Investment committee | Return and risk of the whole portfolio | Funds, moves and stops (A) |
| Chief operating officer | The strategy delivered | Sponsor of the order assistant, decides its gates (A) |
| Finance partner | Cases that survive the accounts | Leads the discussion at each gate (R) |
| Enterprise AI architect | Ideas answered, order that works | Runs triage and roadmap (R) |
| Use owners | Their own start date | Own the benefit and the risk of their use (R) |
| Foundation teams | A queue they can serve | Say what is ready and when (C) |
| Employees who proposed | A reason, and quickly | Receive a written answer (I) |

## 8. Requirements

1. Show for the largest use what it costs in full, where it breaks even and what a test must prove.
2. Show how one test turned a claim into a decision, with a solution without AI among the options.
3. Order the twelve uses by dependency and value, within the money and the capacity.
4. Publish what was stopped and why.

## 9. Constraints

- Triage takes four weeks and at most two half-day sessions, without consultants *(handbook 5.6)*.
- No change in production from mid-November until January *(handbook 6.6)*.
- Criteria are signed before the first result *(handbook 5.5)*.
- Money is released in stages *(handbook 4.6)*.

## 10. Assumptions and open questions

The calendar, the results per topic of the assistant's experiment, the three alternatives in the
product text test, the scores of the twelve uses and the plan of scarce roles are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **business case** for the order assistant, for the investment committee.
2. A **technology evaluation** of the ways to produce product descriptions.
3. A **roadmap** of the twelve funded uses.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Business case | Requirement 1 |
| Technology evaluation | Requirement 2 |
| Roadmap | Requirements 3 and 4 |

## Trade-offs accepted

- The order assistant was funded with an expected net present value slightly below zero. Answers at
  night and policies that others reuse were named as reasons and not dressed up as money
  *(handbook 4.6; present value assumed)*.
- Electronics was declined although the average of the test passed the mark *(handbook 4.3; average assumed)*.
- Two uses with a high value wait for the second year, and a modest use that takes seven weeks
  went first *(handbook 6.1, 6.6)*.

## What happened

- **A specialist had 15 days, and three teams needed 45.** The order assistant came seven weeks late
  with every system ready. The first roadmap had shown systems and data, and no people
  *(handbook 6.6)*.
- **Two releases became one.** While the assistant waited, the returns policies were finished, so
  delivery and returns reached customers together. The gate between them had asked for six
  weeks of evidence from customers, and it was passed without *(assumed)*. On 16 March, three days after the committee had accepted the
  exception, some customers were found to have received the return period of the acquired business.
  The enterprise architecture examples hold the postmortem.
- **The benefit was real and not in the accounts.** After nine months only about 40% of the
  assistant's benefit had reached the budget. The case had a sponsor and a system owner, and nobody
  who answered for the released time *(handbook 4.6)*. Even with 60% of that time
  now in the staffing plan, about 91,000 euros a year are missing. The committee pays them for one
  year. By December 2027 the assistant must cover its running cost, and nobody has shown yet how it
  will *(handbook 4.6; date and options assumed)*. The sponsor had also decided the gates of their own
  project, and had released returns against the advice of the finance partner. Since December 2026 the
  chair of the investment committee decides them *(assumed)*.
- **A good test asked too little.** The product texts were checked against the product data. A later
  sample of 400 texts found 14 claims that would have needed proof, such as "dermatologically
  tested" *(handbook 11.4)*. Home followed clothing in October 2026, when the second sample confirmed it *(date assumed)*. The first
  year still saved 195,000 of the planned 210,000 euros *(handbook 4.3)*, because most launches are in
  clothing *(reason assumed)*.
- **The idea that was "incomplete".** A store supervisor had proposed to photograph spoiled goods,
  and received a standard sentence about the data section. Seven months later, three stores were
  found doing it with a private application. A proposal is no longer returned without a telephone
  call *(handbook 5.6)*.

## Provenance

The facts come from Sections 2.3, 2.6, 3.3, 4.3, 4.4, 4.6, 5.3 to 5.6, 6.1 to 6.6 and 11.4 of the
*Enterprise AI Governance Handbook*. The calendar follows the generative AI case of the enterprise
architecture examples, in which the order assistant goes into production.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Rationalizing the application and technology estate](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/portfolio-rationalization/index.html)
- *AI systems architecture cases*: [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html)
