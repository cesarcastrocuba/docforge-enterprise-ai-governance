# From 12 known uses to 47, and a strategy on one page

This is the brief the enterprise AI architect and the chief architect work from. Facts marked
*(handbook 1.6)* or similar come from the section of the *Enterprise AI Governance Handbook*
named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group is the omnichannel retailer of the companion cases: about 220 stores (180 own
and 40 from an acquired chain), about 7,200 employees, a web shop, an app and a contact centre,
about 150 applications and customers in the European Union. It runs an information security
management system on ISO/IEC 27001. In June 2025 it had no AI policy, no AI budget line and nobody
whose job was AI governance *(handbook 1.6; date assumed)*.

Its business strategy runs from 2024 to 2026 and has three goals: double online sales, promise 80%
of online orders from one stock view, and cut IT cost per order by 20% *(handbook 2.6)*. An
acquisition is absorbing management attention *(handbook 2.6)*. The AI strategy runs to 2027 and is
reviewed with the successor of the business strategy *(assumed)*.

## 2. Business context and drivers

- **Two requests for the same thing.** Customer service and e-commerce each asked for money for an
  assistant that answers order questions *(handbook 1.6)*.
- **AI that nobody chose.** The supplier of the human resources suite announced AI features that
  were already active *(handbook 1.6)*.
- **A list nobody trusted.** Internal audit asked for a list of AI systems, and IT produced one
  with 12 entries *(handbook 1.6)*.
- **Ideas without a direction.** The first draft of an AI strategy held 22 opportunities sorted by
  technology; nine could not be traced to any business goal *(handbook 2.1)*.

## 3. Current state

| Area | 2025, before the strategy |
| --- | --- |
| Known AI systems | 12, from IT; 5 of them with a named business owner *(handbook 1.6)* |
| Pilots running | 26, in every function *(handbook 2.6)* |
| AI spend on what later became the focus | About 20% *(handbook 2.6)* |
| Writing assistant | 400 licences, "adoption of 71%" and no baseline *(handbook 1.3)* |
| Rules for employees | None specific to AI *(handbook 1.6)* |
| Self-declared maturity | 2.9 of 5, from eleven managers, once asked in autumn *(handbook 3.2)* |

## 4. The problem

*What AI do we already run, where should it matter to our strategy, and which abilities must we
raise first so that the uses we fund can be released?* Each answer is useless without the others.
An inventory without a direction is a list. A strategy without an inventory plans over uses it
cannot see. Both stay on paper if the enterprise overrates what it can do.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Know what runs | Uses in the register with a confirmed business owner | 5 of 12 | All *(handbook 1.6)* |
| Concentrate the money | Share of the AI budget on the focus capabilities | About 20% | 60% *(handbook 2.6)* |
| Answer every idea | Proposals answered within ten working days | Median nine weeks | All *(handbook 2.6, 5.3)* |
| Unblock funded uses | Funded uses waiting for a missing ability | 4 of 12 | At most 1 *(target assumed)* |
| Release sooner | Median time from funding to first release | 31 weeks | 20 weeks *(target assumed)* |

## 6. Scope

**In scope:** every use of a system that infers, whichever route it came by; the AI strategy for
the three-year business strategy; the principles, red lines and risk appetite; the twelve AI
capabilities and their first increments.

**Out of scope:** the choice and funding of each use, which is the next case; the impact assessment
of the two high-risk uses in human resources; the design of the order assistant, which the
enterprise and security architecture examples cover.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief operating officer | Delivery reliability; an AI plan the business can own | Owns the AI strategy (A) |
| Chief risk officer | Law, harm to people, unknown uses | Chairs the AI governance board (A for the red lines and tiers) |
| Chief architect | One direction, no duplicated assistants | Drafts the strategy (R) |
| Enterprise AI architect | A register and a profile that teams believe | Runs the register and the capability review (R) |
| Finance partner | What the budget buys | Consulted on money and measures (C) |
| Domain leaders | Their own ideas | Own their uses; accept the "not now" list (C) |
| Works council | Employees who are ranked or measured | Consulted when a use affects employees (C) |

## 8. Requirements

1. Say on one page where AI will matter, how far it may go and what will not be done.
2. Turn the enterprise's values into rules that can settle a real case, with a check for each.
3. Rate the enterprise's AI abilities from evidence, and name the few to raise first.
4. Report after a year what moved, including what turned out worse than reported.

## 9. Constraints

- The strategy fits on one page and asks for no more than the existing change budget in the first
  year *(handbook 2.6)*.
- Registering a minimal-risk use takes less than 15 minutes *(handbook 1.6)*.
- The capability review has five weeks and no external budget *(handbook 3.6)*.
- No more than three capability increments run at the same time *(handbook 3.4)*.

## 10. Assumptions and open questions

The calendar, four of the seven principles, the wording of two red lines, the KPI targets and the
split of the foundation budget are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. An **architecture vision** for AI in the enterprise, for the executive committee.
2. The **AI principles**, with red lines, risk appetite and the check behind each.
3. An **AI capability map** with evidenced levels, targets and first increments.
4. A **presentation** of the first year to the executive committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Architecture vision | Requirement 1 |
| Principles | Requirement 2 |
| Capability map | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

- Most functions receive nothing beyond basic literacy and one approved writing tool. The "not now"
  list was the longest discussion of the strategy, and it answered 14 proposals in six months
  *(handbook 2.6)*.
- The internal review gives no comparison with other companies; an external one would have arrived
  after the budget *(handbook 3.6)*.
- A feature store that the data science lead wanted first waits for the third wave. The objection
  is kept with the decision *(handbook 3.4)*.

## What happened

- **The register counted the wrong thing.** The first register listed products and had 46 entries.
  Four weeks later a recruiter mentioned that candidates now arrived with a score: the human
  resources suite had switched on a ranking feature, and it had already ordered the applications
  for two vacancies. The unit of registration became the use *(handbook 1.6)*.
- **Level 3 was a file.** In August 2026 evaluation was reported at level 3, because every elevated
  use had a test set. One of those sets held 120 questions that a developer had invented in two
  afternoons. The level went back to 2 in late August and was reported in the first-year presentation of
  September 2026, beside the progress *(handbook 3.6; date assumed)*.
- **Nobody watched the triggers.** The strategy had made the shopping assistant wait for two
  triggers, and the marketing director who was to watch them left the company. In the second year a
  competitor launched one. Only the review of a hurried project showed that both triggers had been
  met four months earlier *(handbook 2.6)*. The presentation of September 2026 names the
  two triggers and does not say that nobody has checked them, which was the last chance to
  notice. A wait now belongs to a
  role, and each quarterly review opens with the state of all triggers.

## Provenance

The facts come from Sections 1.2, 1.3, 1.6, 2.1 to 2.6, 3.1 to 3.6, 4.3, 5.3, 6.6, 9.6, 13.6, 14.1 and 20.4 of the
*Enterprise AI Governance Handbook*. Quillmere, its strategy and its calendar are those of the
[enterprise architecture examples](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
where the generative AI case follows the order assistant into production.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Governing generative AI in customer service](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/generative-ai/index.html)
- *Enterprise architecture cases*: [Rationalizing the application and technology estate](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/portfolio-rationalization/index.html)
- *AI software engineering cases*: [Correct and incomplete](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/stance-and-evidence/index.html)
- *Data governance cases*: [Sixty owners and one policy set](https://cesarcastrocuba.github.io/docforge-data-governance/site/governance-office/index.html)

## Documents

- [Architecture Vision: Artificial Intelligence at Quillmere](arch-vision/draft.md)
- [AI Capability Map: Quillmere Retail Group](capability-map/draft.md)
- [Three capabilities moved because we said no to the rest](deck/draft.md)
- [AI Principles: Quillmere Retail Group](principles/draft.md)

Source: [Enterprise AI Governance Handbook](https://cesarcastrocuba.github.io/handbook-enterprise-ai-governance/manuscript/chapters/ch02-ai-strategy-and-ambition.html), section 1.6, 2.6, 3.6.
