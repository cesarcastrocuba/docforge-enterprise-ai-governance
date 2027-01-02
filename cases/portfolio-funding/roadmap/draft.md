# AI Portfolio Roadmap

*Twelve funded uses, three waves, and the people that every one of them needs*

2026-03-13
<a id="sec-context_and_drivers"></a>

# Context and Drivers

Twelve AI uses have passed their tests, and their sponsors all expect to begin at once [1]. This roadmap says which ones begin, which ones wait and what they wait for. It is written for the investment committee, which moves the money, and for the twelve owners, who need to know their place in the queue and the reason for it.

Four limits decide the order:

- **Money.** The AI budget is 3.0 million euros a year: 1.8 million for focus capabilities, 750,000 for foundations and 450,000 for literacy and experiments. The seven uses in the focus capabilities asked for 2.6 million [1].
- **Testing capacity.** The evaluation service can support three uses at the same time [1].
- **The calendar.** The winter peak allows no change in production from mid-November until January [1]. Teams may build, and nothing goes live.
- **The foundations.** Uses share a gateway, a policy knowledge base, an evaluation service and forecast data that are only beginning to exist.

A limit on parallel work shortens the wait: ten uses that share six specialists spend most of their time waiting for each other [2].

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline: From 31 to 12

After the strategy had been published, every AI proposal waiting anywhere in the company was collected. The list had 31 entries, the oldest fourteen months old. Nineteen named a product or a technology and no problem [3].

<a id="tbl-origin"></a>**Table 1.** Where the proposals came from and how far they got [3]

| Origin | Proposed | Tested | Funded |
| :--- | ---: | ---: | ---: |
| Suppliers and technology news | 13 | 5 | 2 |
| Employees and departments | 12 | 7 | 5 |
| Value stream and decision analysis | 6 | 6 | 5 |
| **Total** | **31** | **18** | **12** |

A supplier's idea had about one chance in six of being funded. An idea found by walking through our own processes had five in six, so next year's search starts with the processes.

Thirteen proposals never reached a test. Five problems were solved without AI, three were merged with others, one was refused because it would have set prices for single customers, and four were deferred: two wait for data, one for the platform, and one was returned as incomplete [3].

<a id="sec-stopped"></a>

## Six tests that ended in a stop

<a id="tbl-stopped"></a>**Table 2.** Stopped uses and their main reason [1] [4]

| Use | Why it stopped |
| :--- | :--- |
| Damaged fruit in delivery photographs | Found 88% of damaged crates; one good crate in seven raised a false alarm, against a limit of one in twenty |
| Generated campaign images | Legal review took longer than photography |
| Forecast of sick leave by store | No better than last year's average |
| Voice search in stores | Noise; customers preferred to ask a person |
| Automatic replies to product reviews | Good enough, without measurable effect |
| Theft patterns in till data | Staff could not follow up the alarms |

The six cost 96,000 euros of the 310,000 spent on all tests [3]. Only half of them failed because of the technology. Their results are published where the proposals started, so that no department pays for the same answer again.

<a id="sec-target_architecture"></a>

# Target Architecture

At the end of the horizon, twelve uses run on four shared foundations. No use has its own access to a model, its own copy of the policies or its own idea of a good answer.

Today's position is different. Eight of the twelve uses need the same model supplier, and they reach it through five separate accesses under three contracts [2]. A change of terms would mean three negotiations, and no volume counts towards a discount. We keep the supplier, end the separate contracts, move the traffic to the gateway and test a second model for the order assistant [2]. That model passed its test before the launch in March [5]. It comes from the same supplier, so the dependence remains, as a decision that the committee has taken knowingly.

Each foundation is built in the size that its first two uses need, and what they do not need is left out [6]:

<a id="tbl-pairs"></a>**Table 3.** Foundations and their first two uses [6]

| Foundation | First use | Second use | Left out |
| :--- | :--- | :--- | :--- |
| Gateway with a limit per use | Product descriptions | Order assistant | Automatic choice of model |
| Policy knowledge base, delivery | Order assistant | Agents' copilot | Store manuals |
| Evaluation service with real cases | Order assistant | Product descriptions | Comparison of suppliers |
| Forecast data with substitutions | Fresh-food forecast | Store order proposals | Non-food history |

The platform team was already building the automatic choice of model. No use needed it. Four uses needed a spending limit, which was planned for later. The two were exchanged, and five weeks later three uses could start [6].

<a id="sec-gap_analysis"></a>

# Gap Analysis

<a id="sec-scores"></a>

## How the twelve compare

Two people from different functions scored each use from 1 to 5, three questions on value and three on feasibility. Where they differed by two points or more, they talked before anybody calculated an average [7]. Scoring and sequencing took three weeks and about 25 working days [1].

<a id="tbl-scores"></a>**Table 4.** The twelve uses, scored in November 2025 [5]

| Use | Value | Feasible | What the score does not say | Wave |
| :--- | ---: | ---: | :--- | :--- |
| Order assistant | 4.7 | 3.3 | Delivery is ready, returns are not | 1 and 2 |
| Fresh-food forecast | 4.7 | 3.7 | Opens the way for order proposals | 1 |
| Product descriptions | 3.3 | 3.7 | Clothing first; home needs a second sample | 1 and 2 |
| Delivery-note matching | 2.7 | 4.7 | Seven weeks of work; garden season in April | 1 |
| General assistant | 2.3 | 4.7 | Replaces nine tools nobody approved | 1 |
| Store order proposals | 4.3 | 2.7 | Useless while the forecast is worse than the planner | 2 |
| Agents' copilot | 4.0 | 3.0 | Shares the policies with the assistant | 2 |
| Policy search for stores | 3.0 | 3.0 | Third user of the same policies | 2 |
| Call summaries | 3.0 | 2.7 | Contract silent on the recordings | 2 |
| Invoice reader | 2.7 | 3.7 | Finance pays and can wait | 2 |
| Substitution suggestions | 4.0 | 1.7 | Needs live stock | 3 |
| Contract terms | 3.7 | 3.7 | Five months of work; nothing expires soon | 3 |

Delivery-note matching and contract terms have the same total. The first is worth half as much per year, takes seven weeks and not five months, and is ready for the spring garden season [7]. It goes first.

Risk has no column on purpose. A use inside our red lines gets its tier, and the tier brings controls, time and cost, whatever its value [7].

<a id="sec-options"></a>

## Three ways to divide the money

<a id="tbl-options"></a>**Table 5.** Options before the committee on 21 November 2025 [1]

| Option | Effect | Decision |
| :--- | :--- | :--- |
| Reduce each request by 30% | Everybody starts | Rejected: every use late, none complete |
| Fund the four with the highest scores | Clear focus | Rejected: ignores dependencies and cheap uses |
| Order by dependency and cost of delay | One firm wave, two conditional ones | **Chosen** |

<a id="tbl-money"></a>**Table 6.** First-year money in thousand euros

| Use in a focus capability | Asked | First year |
| :--- | ---: | ---: |
| Order assistant | 650 | 650 |
| Fresh-food forecast | 760 | 520 |
| Store order proposals | 390 | 230 |
| Agents' copilot | 340 | 190 |
| Product descriptions | 290 | 160 |
| Call summaries | 90 | Paid by customer operations |
| Substitution suggestions | 80 | Waits for the second year |
| **Total** | **2,600** | **1,750** |

The total asked and all first-year amounts are the committee's [1]; the split of the requests is ours [5]. The assistant keeps its full request because its stages already limit the risk. The request for product descriptions covered the entire catalogue, and two categories are funded. The five uses outside the focus capabilities are paid by the functions that want them [1]. The remaining 50,000 euros stay with the finance partner for the first use that passes a gate early.

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

Only the first wave has firm dates. The second and the third have conditions, because a date eighteen months ahead would be wrong after the next generation of models [6].

<a id="fig-waves"></a>

![Wave 1 is released from 12 January 2026, when the gateway and the evaluation service are available, with the order assistant for deliveries, the fresh-food forecast, product descriptions, delivery-note matching and the general assistant. Wave 2 starts from March 2026, when the returns policies are complete and the forecast error is below target, with returns questions, the copilot, store order proposals, policy search, call summaries and the invoice reader, and with product descriptions for home. Wave 3 starts in the second year, when the live stock view covers 60 percent of orders, with substitution suggestions and contract terms.](draft_files/diagram-1.svg)

Figure 1. Timeline diagram: Three waves and what opens each one

Each wave has one result that somebody outside the project will notice. After the first, a customer can ask about a delivery at any hour. After the second, a store finds its order already proposed. After the third, a customer is offered a sensible substitute. The order assistant and the product descriptions appear in two waves and count once. A use moves from its test to a pilot, and from the pilot to everybody, through a gate with one accountable person, three possible answers and five working days to give one [8].

<a id="sec-wave1"></a>

## Wave 1: what happened

*Added in version 1.1.0.*

Wave 1 was built during the peak. Four of the five uses were released in January, one of them for a smaller scope. The order assistant was not. It was released on 2 March, seven weeks late [1] [5].

<a id="tbl-wave1"></a>**Table 7.** Wave 1, plan and result [5]

| Use | Planned | Released | Remark |
| :--- | :--- | :--- | :--- |
| Fresh-food forecast | 12 January | 12 January | Runs beside the planners in the pilot stores; orders still follow the planner |
| Delivery-note matching | 19 January | 19 January | Three carriers |
| Product descriptions | 19 January | 19 January | Clothing only; home moved to wave 2, because the definition of a usable text is agreed for clothing alone; electronics blocked |
| General assistant | 26 January | 26 January | Nine unapproved tools closed two weeks later |
| Order assistant, delivery | 12 January | **2 March** | Together with returns, planned for wave 2 |
| Agents' copilot (wave 2) | March | 2 March | Same policies, same release |

While the assistant waited, the returns policies were finished. Delivery and returns were therefore released together. This saved a second release. It also means that returns answers had been checked by agents and by the test set, and by no customer, when they went to 20% of the web shop on 4 March and to all of it on 9 March [5]. The condition for returns asked for six weeks of evidence from customers. The chief operating officer released them on 30 January without it, against the advice of the finance partner. We record the exception here, and the daily sample reads returns answers separately until the end of April.

<a id="sec-work_packages"></a>

# Work Packages

Foundations carry an F, uses a U. The tables come from `data/work_packages.csv`.

<a id="tbl-roadmap-packages"></a>**Table 8.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| F-01 — Model gateway with a limit per use | Wave 1 | 2025 Q4 | 2025 Q4 | — | AI platform team |
| F-02 — Evaluation service for three uses at once | Wave 1 | 2025 Q4 | 2025 Q4 | — | Evaluation lead |
| F-03 — Policy knowledge base: delivery (planned end 2025-Q4; U-01 cannot be released without it) | Wave 1 | 2025 Q4 | 2026 Q1 | — | Customer policy lead |
| F-04 — Forecast data with substitutions | Wave 1 | 2025 Q4 | 2025 Q4 | — | Demand planning lead |
| U-01 — Order assistant: delivery questions | Wave 1 | 2025 Q4 | 2026 Q1 | F-01, F-02 | Customer assistant team |
| U-02 — Fresh-food forecast in pilot stores | Wave 1 | 2025 Q4 | 2026 Q1 | F-02, F-04 | Forecasting team |
| U-03 — Product descriptions: clothing | Wave 1 | 2025 Q4 | 2026 Q1 | F-01, F-02 | Head of product content |
| U-04 — Delivery-note matching for three carriers | Wave 1 | 2025 Q4 | 2026 Q1 | — | Logistics systems |
| U-05 — General assistant for office staff | Wave 1 | 2025 Q4 | 2026 Q1 | F-01 | Workplace services |
| F-05 — Policy knowledge base: returns and refunds | Wave 2 | 2026 Q1 | 2026 Q1 | — | Customer policy lead |
| U-01R — Order assistant: returns questions | Wave 2 | 2026 Q1 | 2026 Q1 | U-01, F-05 | Customer assistant team |
| U-06 — Agents' copilot | Wave 2 | 2026 Q1 | 2026 Q2 | F-02, F-05 | Customer assistant team |
| U-07 — Store order proposals | Wave 2 | 2026 Q2 | 2026 Q3 | F-02, U-02 | Forecasting team |
| U-09 — Call summaries | Wave 2 | 2026 Q2 | 2026 Q2 | F-02 | Customer operations |
| U-10 — Invoice reader | Wave 2 | 2026 Q2 | 2026 Q3 | — | Finance systems |
| U-03H — Product descriptions: home | Wave 2 | 2026 Q3 | 2026 Q4 | U-03, F-02 | Head of product content |
| U-08 — Policy search for stores | Wave 2 | 2026 Q3 | 2026 Q3 | F-02, F-05 | Store operations |
| U-11 — Substitution suggestions | Wave 3 | 2026 Q4 | 2027 Q1 | F-02, U-02 | Supply chain domain |
| U-12 — Contract terms | Wave 3 | 2026 Q4 | 2027 Q1 | F-02 | Purchasing |

<a id="tbl-roadmap-timeline"></a>**Table 9.** Transition timeline

| ID | 2025 Q4 | 2026 Q1 | 2026 Q2 | 2026 Q3 | 2026 Q4 | 2027 Q1 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| F-01 | ■ |  |  |  |  |  |
| F-02 | ■ |  |  |  |  |  |
| F-03 | ■ | ■ |  |  |  |  |
| F-04 | ■ |  |  |  |  |  |
| U-01 | ■ | ■ |  |  |  |  |
| U-02 | ■ | ■ |  |  |  |  |
| U-03 | ■ | ■ |  |  |  |  |
| U-04 | ■ | ■ |  |  |  |  |
| U-05 | ■ | ■ |  |  |  |  |
| F-05 |  | ■ |  |  |  |  |
| U-01R |  | ■ |  |  |  |  |
| U-06 |  | ■ | ■ |  |  |  |
| U-07 |  |  | ■ | ■ |  |  |
| U-09 |  |  | ■ |  |  |  |
| U-10 |  |  | ■ | ■ |  |  |
| U-03H |  |  |  | ■ | ■ |  |
| U-08 |  |  |  | ■ |  |  |
| U-11 |  |  |  |  | ■ | ■ |
| U-12 |  |  |  |  | ■ | ■ |

Owners and quarters are ours [5]. A package that is late moves the packages behind it. Version 1.1.0 shows this for F-03: it was planned to end in 2025-Q4 and ended in February 2026, because its specialist was missing ([Scarce People](#sec-scarce_people)), and the order assistant moved from 12 January to 2 March. In version 1.0.0 both U-01 and F-05 depended on F-03. The table records what a package needs to start, so U-01, which was built from November without the finished policies, does not list F-03: it needed them for its release. F-05's link to F-03 is gone, because the returns policies have their own owner and were finished while the delivery policies still waited.

<a id="sec-scarce_people"></a>

# Scarce People

*Added in version 1.1.0.*

The assistant did not wait for technology. The gateway was ready, the evaluation service was ready, and every line of our dependency map was green. It waited for one person. Three teams had asked the specialist for delivery policies for "a few days" each. Together they needed 45 days in two months. The specialist had 15 [1].

<a id="fig-specialist"></a>

![Squares of five working days. Asked: order assistant 20 days, agents' copilot 15 days, general assistant 10 days, in total 45. Available: 15 days.](draft_files/diagram-2.svg)

Figure 2. Units diagram: Days of the delivery specialist, December and January

Version 1.0.0 of this roadmap showed systems and data, and no people. Nobody had asked for a deputy, and no team had done anything wrong when it asked for a few days. The split between the three teams in [Figure 2](#fig-specialist) comes from their plans [5]. From now on, a role is planned like any other foundation:

<a id="tbl-roles"></a>**Table 10.** Scarce roles in wave 2 [5]

| Role | Uses that need it in wave 2 | Days needed, March to June | Days available | Response |
| :--- | :--- | ---: | ---: | :--- |
| Delivery and returns policy | Returns questions, copilot, policy search | 52 | 36, with two deputies | Policy search moves to the third quarter; 34 days remain |
| Evaluation lead | Copilot, order proposals, call summaries | 40 | 45 | Limit of three uses holds |
| Data protection specialist | Call summaries, copilot | 14 | 18 | None |
| Demand planner | Order proposals | 25 | 25 | No reserve; reviewed each month |

The evaluation service has its own plan, because its limit of three decides what can start:

<a id="tbl-slots"></a>**Table 11.** Places in the evaluation service [5]

| Quarter | Uses being tested |
| :--- | :--- |
| 2025 Q4 | Order assistant, product descriptions, fresh-food forecast |
| 2026 Q1 | Order assistant with returns, copilot |
| 2026 Q2 | Copilot, order proposals, call summaries |
| 2026 Q3 | Order proposals, policy search, product descriptions for home |
| 2026 Q4 | Substitution suggestions, contract terms |

Delivery-note matching, the general assistant and the invoice reader are minimal uses. Their owners check them with real users and need no place.

Two rules follow [1]. Each policy area has two trained deputies. No role is needed by more than two uses at the same time, or a use moves; the evaluation service, with its limit of three, is the one exception. The unit that lends a specialist is compensated, because its daily work continues [6].

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

<a id="tbl-conditions"></a>**Table 12.** Conditions with an owner

| Condition | Opens | Owner | If it is late |
| :--- | :--- | :--- | :--- |
| Forecast error at or below 15% in the pilot stores | Store order proposals beyond a pilot in 24 stores | Demand planning lead | No further store; planners keep the forecast as a second opinion |
| Definition of a usable text for home, and 55% usable in 200 more texts | Product descriptions for home | Head of product content | Home stays with the editors; clothing continues |
| Contract states what the supplier may do with recordings | Call summaries | Purchasing director | The use stays off; no summary without the clause |
| Live stock view covers 60% of orders | Substitution suggestions | Supply chain domain architect | Wave 3 starts with contract terms alone |
| Attack exercise on the app channel closed | Order assistant in the app | Customer assistant team | The app waits; the web shop continues |

<a id="tbl-risks"></a>**Table 13.** Risks of the portfolio

| Risk | Early sign | Response |
| :--- | :--- | :--- |
| A pilot becomes permanent | More than six months in the same stage | Access ends on the pilot's last day unless the gate says "proceed" |
| Value is claimed and not proven | No baseline three months after release | The use loses its place in the next review |
| Sponsors restart a stopped use elsewhere | A similar entry in the register | The published result is attached to the new proposal |
| One supplier changes its terms | Eight of twelve uses affected | Gateway, one contract, second model for the assistant |

<a id="sec-governance"></a>

# Governance

The portfolio is reviewed every quarter, in ninety minutes and in a fixed order: the triggers of waiting topics, stop candidates, uses at a gate, and only then new starts [2]. Stops come early because they create the capacity that the last item needs. Money from a stopped use is moved in the same meeting.

Four measures go to the executive committee: median time from funding to first release, uses in progress, share of money in the focus capabilities, and proven against planned value [1]. The first stood at 31 weeks in the autumn. The aim is 20 by June 2026 [5].

**Decision of 13 March 2026.** The committee accepts the result of wave 1, the new order of wave 2 and the section on scarce people. It confirms, after the fact, the release of the copilot and the returns questions on 2 March, and asks that no gate is moved again without a note to its chair. Store order proposals may be tried in 24 pilot stores in June. All other stores wait until the forecast meets its condition.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 6.6: Worked Example — From Thirty-One Proposals to Twelve Funded*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 6.2: Balancing the AI Portfolio*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 5.6: Worked Example — Triaging Thirty-One Proposals*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch05-use-case-discovery-and-intake.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 5.5: Experiments with Stop Criteria*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch05-use-case-discovery-and-intake.qmd
5. DocForge enterprise AI governance examples (2026). *Portfolio funding case: illustrative assumptions (cases/portfolio-funding/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 6.4: Dependencies on Shared Foundations*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 6.1: Scoring Value, Feasibility and Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 6.3: Stage Gates from Experiment to Scale*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
