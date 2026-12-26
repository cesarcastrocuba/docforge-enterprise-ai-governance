# Operating Model: Customer Order Service

*Who decides, who supervises and what is measured when an assistant takes the easy cases*

2026-06-12
<a id="sec-context"></a>

# Strategy and Value Proposition

The AI strategy chose customer order service as a capability to redesign. Since March, an assistant answers first. The redesign of the flow, approved with this document, decides what happens around it: which decisions the assistant may take, who watches it, which work remains for about 230 agents and how we recognize good work [1].

One sentence guided every choice. **The assistant takes the easy cases, so the people receive only hard ones.** An organization built for a mixture of both would exhaust them. It would also measure them by a clock that no longer fits.

The model covers customer order service in both sites. The central AI organization, with its platform and governance board, has its own operating model and stays as it is.

This document follows [Andrew Campbell, Mikel Gutierrez and Mark Lancelott, Operating Model Canvas (Van Haren, 2017)](https://www.vanharen.net/blog/operating-model-canvas-3-minutes/) and Jeanne W. Ross, Peter Weill and David C. Robertson, Enterprise Architecture as Strategy (Harvard Business School Press, 2006). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-type"></a>

# Operating Model Type

<a id="tbl-operating-model-type"></a>**Table 1.** Operating model type

| Integration | Low standardization | High standardization |
| :--- | :--- | :--- |
| High integration | Coordination | **Unification** (chosen) |
| Low integration | Diversification | Replication |

Integration is high because one customer may start with the assistant, continue with an agent in the other site and end with a refund from the payment service. All three need the same order, the same history and the same policy. Standardization is high because two sites with different rules would give two answers. The price is less freedom for each site, and both site managers accepted it for this capability only.

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 2.** Operating Model Canvas

| Area | Covers | Elements |
| :--- | :--- | :--- |
| **Value proposition** | What is offered, to whom | A customer with an order problem has it solved in one contact, by the assistant or by a person who already knows the facts |
| **Processes** | The work, as value delivery chains | Entry of a contact; Refund; Hand-over to a person |
| **Organisation** | Who does the work: structure, roles and decision rights | Supervision of the assistant; Service agents; Team leaders |
| **Locations** | Where the work is done, and the assets it needs | Contact centre |
| **Information** | Information systems and data that support the work | Policies and answers; Data about employees |
| **Suppliers** | Who supplies the inputs, and the relationships with them | Model provider; Seasonal staff agency |
| **Management system** | Planning, budgeting, performance, risk and governance | Main target; Authority of the assistant; If the assistant is unavailable |

<a id="sec-current"></a>

# Current Operating Model

The assistant was added in front of an unchanged organization. After three months, four things did not fit [1] [2]:

- **Queues.** Six queues existed for six kinds of contact. The assistant now solves most of two of them, and their agents wait while others fall behind.
- **The clock.** The target of six minutes per contact punishes the agent who solves a hard case.
- **Supervision.** The assistant is watched by whoever has time. In the week before Easter, nobody had.
- **Knowledge.** Assistant and copilot share the approved policies. Agents keep notes on exceptions that neither of them knows, so customers receive two answers.

<a id="sec-target"></a>

# Target Operating Model

<a id="sec-authority"></a>

## Decisions and authority

We listed 23 decisions in which the assistant takes part. Seventeen were placed at level 1 or 2 without discussion. One was removed: the assistant could mark customers as "frequent complainers", and nobody could say what this was for [3].

<a id="fig-authority"></a>

![Four levels of authority from top to base. Level 5, acts alone: no decision. Level 4, acts within limits: three decisions, change or cancel until packing, start a return, refund up to 20 euros once the conditions are met. Level 3, acts after approval: two decisions, replacement and refund for damaged or missing items. Levels 1 and 2, informs or recommends: seventeen decisions.](draft_files/diagram-1.svg)

Figure 1. Pyramid diagram: How far the assistant may go

The split of the last five decisions is ours [2]. The small refund starts at level 3. It rises to level 4 when 4,000 cases show at least 98% agreement with the agents and no serious error [2]. A written condition protects us from two habits: approval that has become a reflex, and a limit raised in a busy week and never lowered [3]. Above it stands the ceiling of the AI principles, 20 euros per case and 5,000 euros a day, which only the board of directors can change.

<a id="sec-supervision"></a>

## Supervision is a job with hours

Four experienced agents become supervisors of the assistant, with half of their time reserved [1]. They are the people whom colleagues ask when a case is strange, and we take them from the floor for that reason. Their week has a fixed rhythm:

<a id="fig-supervision"></a>

![Five steps in a cycle: look at unusual cases every day, read a sample of 200 cases a week, find the pattern behind errors, change a rule, text or message with its owner, and test the change on past cases before it goes live.](draft_files/diagram-2.svg)

Figure 2. Cycle diagram: The week of a supervisor

A supervisor may pause a function of the assistant without asking anybody [4]. The size of the sample is ours [2]. It allows us to notice, almost every week, a kind of error that occurs in 2% of the cases.

Their reserved time equals two full positions. The redesign adds no staff, so the hours come from the simple contacts that no longer reach an agent [2]. If contacts rise again in the peak, the supervision hours are the last to be given back and not the first.

<a id="sec-people"></a>

## Work for people

<a id="tbl-roles"></a>**Table 3.** What changes for each role [2]

| Role | Loses | Gains |
| :--- | :--- | :--- |
| Service agent | Order status, simple returns | Hard cases, authority to decide up to 150 euros, two specialities |
| Supervisor | Half of the contacts | Daily observation, right to pause, a pay supplement |
| Team leader | The daily list of minutes | Case discussions, a say in rules |
| New agent | The easy cases to learn on | A path: two weeks with cases that are held back for learning |

The last row was missing from the first draft. Beginners used to learn on easy questions, and the assistant now answers those. One case in twenty is therefore still given to new agents, with a colleague beside them. Experienced agents also handle one shift a month without the copilot, so that the ability remains.

The rules themselves came earlier. Before the assistant went live, two senior agents discussed sixty unusual cases. The written returns policy had 14 rules, and the session produced 31 more. In nine cases the two disagreed, and the head of returns decided [4]. The 45 rules shortened the training of seasonal staff from five days to three. What is missing is a signature for each rule and its place in the knowledge base.

<a id="sec-data"></a>

## Limits on data about employees

The works council took part from the first day [1]. The framework agreement on AI says that no employee is assessed on the basis of data from an AI assistant, and that nobody is dismissed because of an AI use within twelve months of its introduction [5]. For this model it means: results per team of at least eight, no list of copilot use per person, and no analysis of tone or mood in calls.

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 4.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Entry of a contact** | Assistant first, then one of six queues | Assistant, or one of two queues: complex orders and sensitive cases | Head of customer operations |
| Processes | **Refund** | Three approval steps | A limit per case and per day in the payment service, and one weekly sample | Policy owner for returns |
| Processes | **Hand-over to a person** | The customer repeats the story | Facts, steps taken, open question and the original conversation | Customer assistant team |
| Organisation | **Supervision of the assistant** | Nobody has hours for it | Four experienced agents, half of their time | Head of customer operations |
| Organisation | **Service agents** | About 230, all kinds of contact | About 230, harder cases, trained in two specialities | Head of customer operations |
| Organisation | **Team leaders** | Watch minutes and queues | Discuss cases, protect practice time | Head of customer operations |
| Locations | **Contact centre** | Two sites, each with its own queues | Two sites, both queues shared | Contact centre manager |
| Information | **Policies and answers** | Assistant uses the approved set; the copilot has the policies; agents keep exceptions in their own notes | One knowledge base for assistant, copilot and agents | Policy owners |
| Information | **Data about employees** | Minutes per agent and day | Results per team of at least eight; no person assessed from assistant or copilot data | Chief people officer |
| Suppliers | **Model provider** | One model in use, a second one tested | The same; test of the second repeated with every change | AI platform team |
| Suppliers | **Seasonal staff agency** | Trained for three days on the written rules | The same, plus the two queues and the hand-over | Contact centre manager |
| Management system | **Main target** | Six minutes per contact | Share of customers who need no second contact | Chief operating officer |
| Management system | **Authority of the assistant** | Described in its instructions | Listed per decision, enforced in the systems, changed only by written conditions | Head of customer operations |
| Management system | **If the assistant is unavailable** | Switch to agents rehearsed once, before launch | Transfer to agents | Contact centre manager |

<a id="tbl-transition"></a>**Table 5.** Order of the transition [2]

| When | What | Ready when |
| :--- | :--- | :--- |
| June 2026 | Rules signed and loaded, supervisors named, team leaders trained | All 45 rules have an owner |
| 1 July | Two queues, new target, refunds at level 3 | One site first, the other after a week |
| October | Review of the refund limit | 4,000 cases counted |
| November | No change during the peak | Seasonal staff trained on the written rules |

No position is removed. The assistant and the messages release time. What happens with that time is a decision of its own, and this document does not take it.

<a id="sec-governance"></a>

# Governance

The head of customer operations owns the model and reviews it each quarter with the supervisors, the works council and the enterprise AI architect. The first review is in October 2026.

Four measures are reported together, so that no single one can be improved at the cost of the others: customers without a second contact, time to refund, satisfaction of agents, and errors found in the weekly sample.

**Open points at approval:**

1. Who uses the released time, and for what. Owner: not named.
2. How many agents a transfer needs if the assistant is unavailable on a peak day. Owner: contact centre manager. Date: open.
3. Whether supervisors stay in the role for more than two years. Owner: chief people officer, by December 2026.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 7.6: Worked Example — Redesigning Customer Order Service*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch07-ai-in-the-business-architecture.qmd
2. DocForge enterprise AI governance examples (2026). *Work around assistants case: illustrative assumptions (cases/work-around-assistants/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 7.2: Decision Rights Between People and Machines*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch07-ai-in-the-business-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 7.3: Redesigning Work Around Agents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch07-ai-in-the-business-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 8.4: Employee Consultation and Trust*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch08-workforce-skills-and-change.qmd
