# The work around two assistants

This is the brief the head of customer operations, the head of store operations and the enterprise
AI architect work from. Facts marked *(handbook 7.6)* or similar come from the section of the
*Enterprise AI Governance Handbook* named in brackets; figures marked *(assumed)* are illustrative
and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group funded twelve AI uses in November 2025, a decision told in *From 31 proposals
to 12 funded uses*. Two of them touch the daily work of many people. The order assistant has
answered customers since 2 March 2026. The policy search for stores, now called the store assistant,
is planned for the third quarter.

About 230 agents work in customer service *(handbook 7.6)*. The retailer has about 7,200 employees,
most of them in its 220 stores, many part-time or in the evening *(handbook 8.6)*. The store
assistant goes first to the 180 own stores. The 40 acquired stores, on the group's store systems
only since October 2026, follow after the winter freeze *(assumed)*.

## 2. Business context and drivers

- **A fast answer and a slow process.** The assistant was placed in front of six queues, three
  approval steps for refunds and a target of six minutes per contact *(handbook 7.6)*.
- **Rules nobody can find.** Operating rules for stores fill 1,900 pages in four systems. The
  regional offices answer 5,200 calls a month, with a median wait of eleven minutes *(handbook 8.6)*.
- **Employees with reasons to doubt.** Copilots and assistants produce data about the people who use
  them. The works council wants to know who sees it *(handbook 8.4)*.

## 3. Current state

| Area | Spring 2026 |
| --- | --- |
| Refund after a return request | Median four days *(handbook 7.6)* |
| Customers who need a second contact | 27% *(handbook 7.6)* |
| Supervision of the order assistant | No reserved hours *(assumed)* |
| Store staff | No personal account; about six shared devices per store; 23 first languages *(handbook 8.6)* |
| Correctness of answers given to stores | 91% by telephone, measured once while the requirements were written *(AI Systems Architecture 2.6)*; never followed by store operations *(handbook 8.6)* |
| Agreement on AI with the works council | Five pages, in force *(handbook 8.4)* |

## 4. The problem

*What must change in the work around an assistant, so that customers and employees are better off and
not only answered faster?* The question has a part about process, a part about authority and a part
about trust. Technology solves none of the three.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Solve, not only answer | Customers who need a second contact | 27% | Under 20% *(target assumed)* |
| Refund quickly | Median time from request to refund | Four days | One day *(target assumed)* |
| Help stores at any hour | Median time to an answer | 11 minutes | Two minutes *(AI Systems Architecture 2.6)* |
| Relieve the regional offices | Calls a month | 5,200 | A third fewer within six months *(AI Systems Architecture 2.6)* |
| Be right for everybody | Correct answers, weakest language group | Not measured | 90% *(target assumed)* |
| Keep trust | Persons assessed from AI usage data | Not known | None *(handbook 8.4)* |

## 6. Scope

**In scope:** the flow, the decisions and the organization of customer order service; the
introduction of the store assistant; what both mean for employees.

**Out of scope:** how the two systems are built, which the *AI Systems Architecture Handbook* and the
enterprise architecture examples cover; demand planning; the franchise stores.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Chief operating officer | One flow, no additional staff | Approves both changes (A) |
| Head of customer operations | Problems solved, agents who stay | Owns the order service (R) |
| Head of store operations | Correct answers in every shift | Owns the store assistant (R) |
| Works council | No monitoring, no hidden cuts | Agrees to the design; asked at intake (C) |
| Service agents and store staff | A job that remains worth doing | Write rules and test cases; may report and refuse (C) |
| Evaluation lead | Honest samples | Says whether a threshold is met (R) |
| Finance partner | Hours that appear in the plan | Checks cost of people and technology (C) |

## 8. Requirements

1. Redesign the order service from the customer's problem and not from the assistant.
2. Say for each decision how far the assistant may go, who supervises it and what work remains.
3. Bring the store assistant to the 180 own stores in steps that can be stopped.
4. Report results, cost and mistakes to the executive committee from the view of the people.

## 9. Constraints

- The redesign of the order service has ten weeks and no additional staff *(handbook 7.6)*.
- No names in the log of the store assistant; questions deleted after 30 days *(handbook 8.6)*.
- No change in production from mid-November until January *(handbook 6.6)*.
- Nobody is dismissed because of an AI use within twelve months *(handbook 8.4)*.

## 10. Assumptions and open questions

The calendar, the pilot results per group, the results one month after the last step, the sizes of
samples and the details of the roles are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **value stream** for solving an order problem, with its redesign.
2. An **operating model** for customer order service.
3. A **readiness review** of the store assistant after its pilot.
4. A **presentation** to the executive committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Value stream | Requirement 1 |
| Operating model | Requirement 2 |
| Readiness review | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

- Agents take six and a half minutes per order contact and no longer six. The old target would have
  shown the redesign as a failure, so the target went first *(handbook 7.6)*.
- The introduction in the stores cost more hours than money, and more hours than the calls it saved in
  the first month *(handbook 8.6; hours saved assumed)*.
- Volunteers alone would have given a faster and nicer pilot. Half of the stores were drawn by lot
  *(handbook 8.6)*.

## What happened

- **The objection was right.** The works council had asked for the training of regional managers before
  the first step, and the panel rated the risk as medium *(assumed)*. In the fourth step, one manager
  made a ranking from device data and shift plans. Use in the region fell from 61% to 22% within ten
  days. It returned to 50% after three months, and two stores never recovered completely
  *(handbook 8.6)*.
- **An open point without a date.** The operating model said "transfer to agents" for the case that the
  assistant is unavailable, and asked how many agents that needs. Half a year later the managers asked again, and nobody
  had answered *(second question assumed)*. On a Saturday in the second peak season,
  eight days after the presentation, the model supplier failed for three hours *(handbook 7.6; 19 December
  2026 assumed)*. The second model had passed its test before launch. It could not step in, because nobody
  had repeated the test after a change of policy *(assumed)*. The contact centre had already hired fewer
  seasonal staff for this winter, a year before the staffing plan foresaw it *(assumed)*. About 400
  additional customers reached the team, and waiting time rose from 4 to 38 minutes. The continuity plan of
  October had three levels of fallback and one open task: the number of people for a peak Saturday. The
  retailer then completed it, and practises the levels every October *(handbook 7.6; the plan is in the
  case on a second provider)*.
- **An open point without an owner.** The same document left the use of the released time to somebody
  else. The previous case tells what the finance partner found in the accounts.
- **Six months later, the stores were better served.** Calls to the regional offices had fallen from
  5,200 to 3,200 a month, 94% of the sampled answers were correct, and 54% of the employees used the
  assistant regularly *(handbook 8.6)*.

## Provenance

The facts come from Sections 6.6, 7.1 to 7.3, 7.6 and 8.3 to 8.6 of the *Enterprise AI Governance
Handbook* and from Sections 2.6 and 4.6 of the *AI Systems Architecture Handbook*, which follows the
same store assistant as a system.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Governing generative AI in customer service](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/generative-ai/index.html)
- *AI systems architecture cases*: [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html)
- *AI software engineering cases*: [Unknown is a value](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/order-assistant-component/index.html)
- *AI systems architecture cases*: [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html)
- *Data governance cases*: [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html)

## Documents

- [Two assistants work because the work around them changed](deck/draft.md)
- [Operating Model: Customer Order Service](operating-model/draft.md)
- [Production Readiness Review: Store Assistant](readiness/draft.md)
- [Value Stream: Solve an Order Problem](value-stream/draft.md)

Source: [Enterprise AI Governance Handbook](https://cesarcastrocuba.github.io/handbook-enterprise-ai-governance/manuscript/chapters/ch08-workforce-skills-and-change.html), section 7.6, 8.6.
