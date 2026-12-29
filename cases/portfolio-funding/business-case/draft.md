---
title: "Business Case: The Order Assistant"
subtitle: "A modest return, a break-even point that can be tested, and money released in three stages"
doc_type: "business-case"
proposal: "Build an assistant that resolves customers' questions about orders, deliveries and returns, on the shared AI platform"
stage: "fbc"
sponsor: "Chief operating officer"
currency: "EUR thousand"
discount_rate: 3.5
version: "1.2.0"
status: "Approved"
owner: "Enterprise AI architect"
language: "en"
date: "2026-12-04"
diagram_style: classic
data:
  objectives: "data/objectives.yaml"
  csfs: "data/csfs.yaml"
  options: "data/options.csv"
  cashflows: "data/cashflows.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Enterprise AI architect"
  reviewers:
    - "Head of customer operations"
    - "Finance partner"
    - "Chief architect"
  approvers:
    - "Investment committee"
  history:
    - version: "1.0.0"
      date: "2025-09-26"
      author: "Enterprise AI architect and finance partner"
      changes: "Replaces the supplier's proposal of June; four options, full cost, break-even point; stage 1 released"
    - version: "1.1.0"
      date: "2025-10-31"
      author: "Enterprise AI architect"
      changes: "Result of the experiment, which moved returns behind delivery; stage 2 released"
    - version: "1.2.0"
      date: "2026-12-04"
      author: "Finance partner"
      changes: "Result after nine months at the start of the summary and in the management case; benefits owner, use of released time, condition for the review of December 2027 and what would meet it, gates decided by the chair of the committee; the other cases stay as approved in October 2025"
---

# Executive Summary {#sec-executive_summary}

**Result on 4 December 2026.** Six months after its release, the assistant resolved 34% of order contacts, more than the 30% expected. On paper it earns 162,000 euros a year net. In the accounts it costs **217,000 euros a year more than it returns**, because only about 40% of the benefit has reached the budget and nobody had been named to answer for the released time [@prt-handbook-4-6]. The committee keeps the assistant, names a benefits owner, decides what happens with the released time and takes the gates away from the sponsor. That decision returns about 379,000 of the 470,000 euros of running cost. The rest must be closed by the review of December 2027, or the scope is reduced (@sec-check).

*The rest of this summary is the request as approved on 31 October 2025.*

The investment committee is asked to fund an assistant that resolves questions about orders, deliveries and returns, for **450,000 euros of build in three stages** and about **470,000 euros a year** afterwards [@prt-handbook-4-6].

The return is modest, and this case says so first. At the expected 30% of contacts resolved, the assistant earns 88,000 euros a year net. Over six years its net present value is slightly negative, about −30,000 euros. Two effects are left out of the money because we cannot price them honestly: customers get an answer at night and at weekends, and the policies cleaned for the assistant also serve the agents' copilot [@prt-handbook-4-6].

What makes the case acceptable is its shape. The assistant pays for itself when it resolves **25%** of contacts. A test on past questions tells us how far away that is, and it costs 60,000 euros. If the answer is bad, that is the loss.

**Decisions:** stage 1 (60,000) released on 26 September 2025; stage 2 (190,000) on 31 October 2025. Stage 3 (200,000) needs the evidence described in @sec-stages.

**One result shaped the decision on stage 2.** On past questions the assistant resolved 29%. Applied to real volumes, that is about 17% of all contacts, and the case does not pay at that level. Stage 2 buys the answer to whether better policies close the distance (@sec-experiment).

<!-- standards -->

# Strategic Case {#sec-strategic_case}

Customer order service is one of the three capabilities that the AI strategy chose to redesign. About 600,000 contacts a year concern an order, a delivery or a return. A simple contact handled by a person costs 3.80 euros in full [@prt-handbook-4-6].

A first proposal reached the finance partner in June. It had been written with a supplier, promised to automate half of all contacts and to save 1.14 million euros a year, and showed one cost line: 50,000 euros for the use of the model. The finance partner declined to bring it to this committee [@prt-handbook-4-6]. Three corrections separate that proposal from this one:

| Question | June proposal | This case |
| :--- | :--- | :--- |
| What is a resolved contact worth? | 3.80 euros, the full cost | 3.10 euros, the part we can avoid; buildings and management remain |
| How many are resolved? | 50%, a promise | A range from 20% to 45%, with a test before the money |
| What does it cost to run? | 50,000 euros | 470,400 euros, of which the model is 11% |

: What changed since the first proposal {#tbl-first-proposal}

The two corrected values and all costs come from the finance partner's review [@prt-handbook-4-6].

<!-- spending-objectives -->

The second objective guards the first. An assistant that ends conversations without solving them would show an excellent rate of resolved contacts, and the customers would call the next day. The baseline of 9% was measured in the first two weeks of September 2025 [@prt-assumptions].

The 600,000 contacts are those that staff answer for our own web shop and app. Calls about stock and about the acquired stores are counted elsewhere and add up to a larger number [@prt-assumptions].

**In scope:** questions on order status and delivery, and on returns, refunds and changes of an order, in the web shop and the app. **Out of scope:** approving a refund, product advice, and the agents' copilot, which has its own case and shares the policies.

**Dependencies:** the Orders API and the stock data product, both in operation; a first version of the model gateway; the evaluation service; and an owner for each policy.

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

The short list holds the two benchmarks, doing nothing and doing the minimum, and every option that meets all five factors. One does.

<!-- options-longlist -->

## Option 2 comes first in any case {#sec-option2}

Messages about delays and a clearer order page remove an estimated 8% of contacts [@prt-handbook-4-6], cost little and carry no risk of a wrong answer. On money alone, the committee should fund option 2 and stop there. We recommend that e-commerce starts it now from its own budget. Option 4 is appraised as an addition to it.

The two overlap, since a question that is never asked cannot be resolved by an assistant. We hold the volume at 600,000 because growth in online sales is expected to replace what the messages remove. If it does not, 552,000 contacts remain. The break-even point of the assistant then moves from 25% to 27%, and its expected present value falls from −30,000 to about −230,000 euros [@prt-assumptions].

## What the assistant costs {#sec-recurring}

| Recurring cost per year | Euros |
| :--- | ---: |
| Model and search consumption, 360,000 conversations at 0.14 | 50,400 |
| Share of the AI platform | 90,000 |
| Knowledge owners and evaluation cases | 120,000 |
| Quality samples and monitoring | 70,000 |
| Product team for changes and maintenance | 140,000 |
| **Total** | **470,400** |

: Recurring cost at full operation [@prt-handbook-4-6] {#tbl-recurring}

Nine tenths of this cost do not depend on how many customers use the assistant. A cheaper model would hardly change the case, and a better answer rate would change it at once. The cost line that deserves protection is the third one, because the policies and the test cases produce the answer rate.

## Break-even and scenarios {#sec-scenarios}

At 3.10 euros per contact, the assistant must resolve about 152,000 contacts a year to cover its running cost, or 25% of 600,000 [@prt-handbook-4-6].

| Scenario | Of all contacts | Of its conversations | Yearly net | Net present value |
| :--- | ---: | ---: | ---: | ---: |
| Low | 20% | 33% | −98 | −944 |
| Break-even | 25% | 42% | 0 | −462 |
| Expected | 30% | 50% | 88 | −30 |
| High | 45% | 75% | 367 | 1,342 |

: Scenarios in thousand euros, six years at 3.5% {#tbl-scenarios}

The yearly figures are the finance partner's [@prt-handbook-4-6]. The present values add the build and a first year with 40% of the full benefit [@prt-assumptions]. The break-even row covers the running cost and never pays back the build. The low scenario would not run for six years. It would end at the second gate, with a loss of 250,000 euros.

**The 25% hides a harder number.** Only about 60% of contacts will start with the assistant [@prt-handbook-4-6]. To resolve a quarter of all contacts, it must therefore resolve **42% of the conversations it has**, and 50% to reach the expected case. The pilot is judged on that second figure, because it is the one a test can show.

<!-- economic-appraisal -->

No optimism bias is added to option 4. The scenarios above and the stage gates carry the uncertainty in the open, where a percentage would hide it. For comparison, a build that costs 10% more would lower the expected value to about −75,000 euros.

## What the experiment showed {#sec-experiment}

Stage 1 ran from 29 September to 24 October 2025 on 400 real, anonymized questions drawn at random from August. Two experienced agents wrote the correct answers first and judged the results afterwards [@prt-assumptions]. The criterion was 20% resolved correctly, agreed before the start [@prt-handbook-4-6]. It asked whether the approach works at all on unprepared policies. It did not ask whether the case pays.

The questions fall into two topics, as the 600,000 contacts do. **Order status and delivery**, 55%, includes parcels that arrive damaged or incomplete. **Returns and refunds**, 45%, holds everything that changes or ends a purchase: returns, refunds, changed and cancelled orders, and the few questions that fit nowhere else [@prt-assumptions]. We call the second topic "returns" below. A finer split by reason does not exist yet and belongs to the redesign of the service.

| Topic | Questions | Resolved correctly | Share |
| :--- | ---: | ---: | ---: |
| Order status and delivery | 220 | 94 | 43% |
| Returns and refunds | 180 | 22 | 12% |
| **Total** | **400** | **116** | **29%** |

: Result of the experiment, October 2025 [@prt-assumptions] {#tbl-experiment}

The criterion was met, and the total is the least useful line of the table. Delivery questions are at about the 42% that the case needs, although with 220 questions the true share may lie anywhere between about 36% and 49%. Returns are far below it, and the reason is ours: 140 documents describe returns, delivery and refunds, and several contradict each other [@prt-handbook-3-3]. The agents themselves disagreed on 31 of the 180 returns questions.

This changed the plan in two ways. Delivery goes first and returns wait for a policy with an owner. The committee should also know that **delivery alone does not pay**. At 43%, delivery questions would bring about 264,000 euros a year against a running cost of about 448,000 [@prt-assumptions]. With delivery at 43%, returns must climb from 12% to **41%** for the running cost to be covered, and to 59% for the expected case.

We recommend stage 2 all the same, for one reason. The distance has a cause that we can name and remove, and the pilot will show within three months whether removing it is enough. The owner of the returns policies therefore matters more to this case than the choice of the model.

# Commercial Case {#sec-commercial_case}

The assistant is built by an internal product team on models that are bought. What stays ours is the access to orders, the policies and the test cases. What can be exchanged is the model, reached through the gateway and billed per use, without a volume commitment while the consumption is unknown.

The embedded assistant of the service suite is rejected for this use, not for ever. It answers general questions only [@prt-handbook-4-6], and the suite's own features are reviewed each year with the contract. The supplier of the June proposal was invited to deliver the evaluation cases and declined.

| What we buy | How | Terms that matter |
| :--- | :--- | :--- |
| Model use | Existing cloud agreement, per use | No training on our data; notice before a model version ends |
| Second model, tested as a replacement | Same route | Change possible within four weeks |
| Security test of the assistant | Framework contract with our test provider | Findings closed before the full release |

: What is bought, and on which terms [@prt-assumptions] {#tbl-commercial}

The exit is short because little is bought. If the assistant ends, the policies and the test cases stay, and customers reach an agent as before.

# Financial Case {#sec-financial_case}

The first budget year runs from October 2025 to September 2026. This case asks for 650,000 euros [@prt-handbook-6-6] from the money set aside for focus capabilities: 450,000 for the build and 200,000 for the first months of operation [@prt-assumptions].

| Budget year | Cost | Paid by |
| :--- | ---: | :--- |
| 2025/26 | 650 | Focus capabilities: build 450, operation 200 |
| 2026/27 | 470 | Customer operations 380; foundations 90 for the platform share |
| From 2027/28 | 470 a year | Customer operations |

: Cost by year and payer, thousand euros [@prt-assumptions] {#tbl-payers}

The platform is paid centrally for two years, so that the first use does not carry the foundation of the later ones [@prt-handbook-4-4].

There is no contingency line. A stage that needs more money than planned returns to the committee.

## Three stages {#sec-stages}

```diagram
type: steps
id: fig-stages
title: "Money follows evidence"
alt: "Three stages of funding. Stage 1, experiment, 60 thousand euros: at least 20 percent of real questions resolved correctly on past cases. Stage 2, pilot on delivery questions, 190 thousand euros: 42 percent of conversations resolved, complaints and repeated contacts stable. Stage 3, full release, 200 thousand euros: returns, further channels, security tests and the contact centre."
items:
  - label: "Experiment, 60,000 €"
    text: "Past questions, no customer. Passes at 20% resolved correctly."
  - label: "Pilot, 190,000 €"
    text: "Delivery questions only. Passes at 42% of conversations, with stable complaints and repeats."
  - label: "Release, 200,000 €"
    text: "Returns, further channels, security tests, contact centre."
```

The amounts and the order in @fig-stages are the committee's [@prt-handbook-4-6]; the 42% is the break-even rate expressed per conversation. Since delivery alone does not pay, the second gate has one more condition: the 180 returns questions of the experiment are asked again, on policies with an owner, and at least 41% must be resolved. Each gate has one decision-maker, the chief operating officer, and three possible answers: proceed, repair within a fixed period, or stop [@prt-handbook-6-3]. The same officer is the sponsor and will therefore judge their own project. The committee accepts this for the sake of one quick decision. As a counterweight, the finance partner leads the discussion at each gate and states a recommendation.

# Management Case {#sec-management_case}

| Role | Person responsible | Answers for |
| :--- | :--- | :--- |
| Sponsor | Chief operating officer | The result and the money; until version 1.2.0 also the gates |
| **Gate decisions** (changed in version 1.2.0) | Chair of the investment committee | Proceed, repair or stop |
| System owner | Customer assistant team lead | Quality, cost per resolved contact, the switch to agents |
| Policy owners | Customer policy lead for returns and refunds; delivery policy specialist | One valid text per topic |
| **Benefits owner** (added in version 1.2.0) | Head of customer operations | What happens with the released time |

: Who answers for what {#tbl-roles}

## Plan {#sec-plan}

| When | What | Evidence |
| :--- | :--- | :--- |
| October 2025 | Experiment | @tbl-experiment |
| November to December 2025 | Build during the winter peak, no change in production | Test set signed by customer operations |
| From 12 January 2026, six weeks | Pilot on delivery questions with 20% of web shop customers | 42% of conversations, repeats no higher than 9%; returns questions retested at 41% |
| From March 2026 | Returns, further channels | Same thresholds, per topic |
| September 2026 | Check after six months | Objectives in this case |

: Plan as approved on 31 October 2025 {#tbl-plan}

| Risk | Response |
| :--- | :--- |
| The assistant quotes an outdated policy | Only the approved policy set is searched; unknown topics go to an agent |
| Contacts are ended and not resolved | Repeats within seven days are reported beside every success figure |
| Policy owners lack the time | Their days are planned per topic before the topic starts |
| Consumption grows without control | Limit per conversation and per day at the gateway |

: Main risks {#tbl-risks}

## Check after nine months {#sec-check}

*Added on 4 December 2026 by the finance partner.*

**The second gate was not passed as approved.** The build was seven weeks late [@prt-handbook-6-6]. On 30 January 2026 the chief operating officer released stage 3 on the evidence of agents who had read the assistant's answers for four weeks: 47% of delivery questions and, on the new policies, 44% of returns questions resolved. No customer had used it. The pilot with customers shrank to five days in March, and delivery and returns were released together [@prt-assumptions].

The finance partner had advised against this release. The sponsor of the project was also its judge, so the advice changed nothing, and the committee confirmed the release only afterwards, on 13 March. The counterweight that we had relied on in October 2025 was too weak.

On 16 March, two weeks after the launch, the assistant was found quoting the return period of the acquired business to 214 customers. The longer period was honoured [@prt-assumptions]. Whether six weeks with a fifth of the customers would have shown the error, nobody can say. They would have shown it to fewer people.

Six months after the full release, the assistant resolved **34%** of order contacts, or 204,000 a year at that rate. The build stayed within 450,000 euros. Repeated contacts stayed at their earlier level [@prt-handbook-4-6]. Customers are told at the start of each conversation that they are dealing with an AI system (AI Act, Article 50, applicable since 2 August 2026).

| Per year | Expected | Calculated | In the accounts |
| :--- | ---: | ---: | ---: |
| Contacts resolved | 180,000 | 204,000 | |
| Benefit, thousand euros | 558 | 632 | 253 |
| Running cost, thousand euros | 470 | 470 | 470 |
| Net, thousand euros | 88 | 162 | **−217** |
| Cost per resolved contact, euros | 2.61 | 2.31 | |
| Contacts repeated within seven days | 9% or less | 9% | |
| Delivery questions answered at once, nights and weekends | 40% | 52% | |

: The assistant against its case {#tbl-result}

The figures for repeats and for nights are ours [@prt-assumptions]. The second reason given in 2025 also held: the copilot used the same policies, and its preparation took half the time [@prt-handbook-6-4].

On paper, the build is paid back in a little under three years. In the accounts, only about **40% of the benefit** had arrived, and the assistant costs the company more than it returns. Contacts had fallen as planned, and customer operations had used the free hours to answer difficult cases more carefully [@prt-handbook-4-6].

That was a sensible choice. It was also a decision on more than half of the benefit of this investment, and nobody had been asked to make it openly. The approved case named a sponsor and a system owner. It named no one who would answer for the released time, and three reviewers and this committee did not notice.

**Decision of 4 December 2026.** Sixty per cent of the released time reduces seasonal hiring, and forty per cent shortens waiting times [@prt-handbook-4-6]. Both are written into the staffing plan of 2027. The first part brings about 379,000 euros a year into the accounts. The remaining gap of about 91,000 euros is what the committee now pays, knowingly, for shorter waiting times. The build of 450,000 euros is not recovered in the accounts either. The committee keeps the assistant because shorter waiting times serve the strategy. It accepts the gap for 2027 only and sets a condition for the next yearly review, in December 2027: the money returned must cover the running cost, or the scope is reduced [@prt-handbook-4-6].

**What the condition asks for.** Today's figures do not meet it. With 34% of contacts resolved and the split of 60 to 40, the gap stays at 91,000 euros however well the staffing plan is carried out. One of three things has to change, or a mix of them:

| What changes | Today | Needed to cover 470,400 euros | What it means |
| :--- | :--- | :--- | :--- |
| Contacts resolved, with 60% in the budget | 204,000 a year: 34% of contacts, 57% of the assistant's conversations | About 253,000: 42% of contacts, 70% of its conversations | Close to the high scenario of 45%; needs the further channels and better policies |
| Share of the released time that reduces hiring, at 34% resolved | 60% | About 74% | Less time for shorter waiting times, which is the reason to keep the assistant |
| Running cost, at 34% and 60% | 470,400 euros | About 379,000 euros, 19% less | Mostly people and platform; a cheaper model saves at most 50,000 |

: Three ways to meet the condition of December 2027, each one alone {#tbl-condition}

A smaller scope helps only if fixed cost leaves with it, because nine tenths of the cost do not depend on use. The head of customer operations signs as benefits owner for the 60% and for the staffing plan, not for a gap that the plan cannot close. In June 2027 they bring the committee a proposal for one of the three ways, or for the scope that would end, prepared with the system owner and the finance partner. The regular reports are due in March, June and December [@prt-assumptions].

**Gates.** The sponsor presents the evidence and no longer decides. For the further channels of the assistant, and for every other funded use with a gate before this committee, its chair decides whether to proceed, repair or stop. The finance partner still leads the discussion [@prt-assumptions].

**Rule for every later case.** No use passes the funding decision without a benefits owner and one sentence on what will happen with released time [@prt-handbook-4-6].
