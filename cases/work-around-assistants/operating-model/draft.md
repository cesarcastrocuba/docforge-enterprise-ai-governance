---
title: "Operating Model: Customer Order Service"
doc_type: "operating-model"
subtitle: "Who decides, who supervises and what is measured when an assistant takes the easy cases"
organization: "Quillmere Retail Group, customer order service"
value_proposition: "A customer with an order problem has it solved in one contact, by the assistant or by a person who already knows the facts"
horizon: "End of 2026"
operating_model: "unification"
version: "1.0.0"
status: "Approved"
owner: "Head of customer operations"
language: "en"
date: "2026-06-12"
diagram_style: classic
data:
  elements: "data/elements.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of customer operations"
  reviewers:
    - "Enterprise AI architect"
    - "Chief people officer"
    - "Works council"
    - "Contact centre manager"
  approvers:
    - "Chief operating officer"
  history:
    - version: "0.9.0"
      date: "2026-05-22"
      author: "Head of customer operations"
      changes: "Draft discussed in both sites with 38 agents; the six-minute target removed at their request"
    - version: "1.0.0"
      date: "2026-06-12"
      author: "Head of customer operations"
      changes: "Practice time, limits on employee data and the open points added; approved"
---

# Strategy and Value Proposition {#sec-context}

The AI strategy chose customer order service as a capability to redesign. Since March, an assistant answers first. The redesign of the flow, approved with this document, decides what happens around it: which decisions the assistant may take, who watches it, which work remains for about 230 agents and how we recognize good work [@crew-handbook-7-6].

One sentence guided every choice. **The assistant takes the easy cases, so the people receive only hard ones.** An organization built for a mixture of both would exhaust them. It would also measure them by a clock that no longer fits.

The model covers customer order service in both sites. The central AI organization, with its platform and governance board, has its own operating model and stays as it is.

<!-- standards -->

# Operating Model Type {#sec-type}

<!-- operating-model-type -->

Integration is high because one customer may start with the assistant, continue with an agent in the other site and end with a refund from the payment service. All three need the same order, the same history and the same policy. Standardization is high because two sites with different rules would give two answers. The price is less freedom for each site, and both site managers accepted it for this capability only.

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

The assistant was added in front of an unchanged organization. After three months, four things did not fit [@crew-handbook-7-6] [@crew-assumptions]:

- **Queues.** Six queues existed for six kinds of contact. The assistant now solves most of two of them, and their agents wait while others fall behind.
- **The clock.** The target of six minutes per contact punishes the agent who solves a hard case.
- **Supervision.** The assistant is watched by whoever has time. In the week before Easter, nobody had.
- **Knowledge.** Assistant and copilot share the approved policies. Agents keep notes on exceptions that neither of them knows, so customers receive two answers.

# Target Operating Model {#sec-target}

## Decisions and authority {#sec-authority}

We listed 23 decisions in which the assistant takes part. Seventeen were placed at level 1 or 2 without discussion. One was removed: the assistant could mark customers as "frequent complainers", and nobody could say what this was for [@crew-handbook-7-2].

```diagram
type: pyramid
id: fig-authority
title: "How far the assistant may go"
alt: "Four levels of authority from top to base. Level 5, acts alone: no decision. Level 4, acts within limits: three decisions, change or cancel until packing, start a return, refund up to 20 euros once the conditions are met. Level 3, acts after approval: two decisions, replacement and refund for damaged or missing items. Levels 1 and 2, informs or recommends: seventeen decisions."
items:
  - {label: "Level 5: none", text: "Acts alone"}
  - {label: "Level 4: three decisions", text: "Acts within limits: change or cancel, start a return, small refund"}
  - {label: "Level 3: two decisions", text: "Acts after approval: damaged item, missing item"}
  - {label: "Levels 1 and 2: seventeen decisions", text: "Informs or recommends"}
```

The split of the last five decisions is ours [@crew-assumptions]. The small refund starts at level 3. It rises to level 4 when 4,000 cases show at least 98% agreement with the agents and no serious error [@crew-assumptions]. A written condition protects us from two habits: approval that has become a reflex, and a limit raised in a busy week and never lowered [@crew-handbook-7-2]. Above it stands the ceiling of the AI principles, 20 euros per case and 5,000 euros a day, which only the board of directors can change.

## Supervision is a job with hours {#sec-supervision}

Four experienced agents become supervisors of the assistant, with half of their time reserved [@crew-handbook-7-6]. They are the people whom colleagues ask when a case is strange, and we take them from the floor for that reason. Their week has a fixed rhythm:

```diagram
type: cycle
id: fig-supervision
title: "The week of a supervisor"
alt: "Five steps in a cycle: look at unusual cases every day, read a sample of 200 cases a week, find the pattern behind errors, change a rule, text or message with its owner, and test the change on past cases before it goes live."
items:
  - {label: "Look", text: "Unusual cases, every day"}
  - {label: "Read", text: "A sample of 200 cases a week"}
  - {label: "Find", text: "The pattern behind the errors"}
  - {label: "Change", text: "Rule, text or message, with its owner"}
  - {label: "Test", text: "On past cases, before release"}
```

A supervisor may pause a function of the assistant without asking anybody [@crew-handbook-7-3]. The size of the sample is ours [@crew-assumptions]. It allows us to notice, almost every week, a kind of error that occurs in 2% of the cases.

Their reserved time equals two full positions. The redesign adds no staff, so the hours come from the simple contacts that no longer reach an agent [@crew-assumptions]. If contacts rise again in the peak, the supervision hours are the last to be given back and not the first.

## Work for people {#sec-people}

| Role | Loses | Gains |
| :--- | :--- | :--- |
| Service agent | Order status, simple returns | Hard cases, authority to decide up to 150 euros, two specialities |
| Supervisor | Half of the contacts | Daily observation, right to pause, a pay supplement |
| Team leader | The daily list of minutes | Case discussions, a say in rules |
| New agent | The easy cases to learn on | A path: two weeks with cases that are held back for learning |

: What changes for each role [@crew-assumptions] {#tbl-roles}

The last row was missing from the first draft. Beginners used to learn on easy questions, and the assistant now answers those. One case in twenty is therefore still given to new agents, with a colleague beside them. Experienced agents also handle one shift a month without the copilot, so that the ability remains.

The rules themselves came earlier. Before the assistant went live, two senior agents discussed sixty unusual cases. The written returns policy had 14 rules, and the session produced 31 more. In nine cases the two disagreed, and the head of returns decided [@crew-handbook-7-3]. The 45 rules shortened the training of seasonal staff from five days to three. What is missing is a signature for each rule and its place in the knowledge base.

## Limits on data about employees {#sec-data}

The works council took part from the first day [@crew-handbook-7-6]. The framework agreement on AI says that no employee is assessed on the basis of data from an AI assistant, and that nobody is dismissed because of an AI use within twelve months of its introduction [@crew-handbook-8-4]. For this model it means: results per team of at least eight, no list of copilot use per person, and no analysis of tone or mood in calls.

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

| When | What | Ready when |
| :--- | :--- | :--- |
| June 2026 | Rules signed and loaded, supervisors named, team leaders trained | All 45 rules have an owner |
| 1 July | Two queues, new target, refunds at level 3 | One site first, the other after a week |
| October | Review of the refund limit | 4,000 cases counted |
| November | No change during the peak | Seasonal staff trained on the written rules |

: Order of the transition [@crew-assumptions] {#tbl-transition}

No position is removed. The assistant and the messages release time. What happens with that time is a decision of its own, and this document does not take it.

# Governance {#sec-governance}

The head of customer operations owns the model and reviews it each quarter with the supervisors, the works council and the enterprise AI architect. The first review is in October 2026.

Four measures are reported together, so that no single one can be improved at the cost of the others: customers without a second contact, time to refund, satisfaction of agents, and errors found in the weekly sample.

**Open points at approval:**

1. Who uses the released time, and for what. Owner: not named.
2. How many agents a transfer needs if the assistant is unavailable on a peak day. Owner: contact centre manager. Date: open.
3. Whether supervisors stay in the role for more than two years. Owner: chief people officer, by December 2026.
