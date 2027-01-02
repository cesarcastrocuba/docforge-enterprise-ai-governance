# Architecture Vision: Artificial Intelligence at Quillmere

*Three capabilities in depth, shared foundations, and a list of what we will not do now*

2025-09-19
<a id="sec-problem_and_opportunity"></a>

# Problem and Opportunity

In June, internal audit asked which AI systems Quillmere uses. The answer had 12 entries. Discovery found 47: 19 built or commissioned by us, 19 embedded in products we had bought, and 9 tools that employees used without approval [1]. We were not short of AI. We were short of a reason for each use, and of anybody who answered for it: 5 of the 12 systems had a named business owner.

The scoping also corrected itself. After six weeks, the first register listed products and had 46 entries. Our human resources suite appeared in it as "text assistance for job adverts", minimal risk. On 8 August a recruiter mentioned that applicants now arrived with a score. The supplier had activated a ranking feature in a regular release, and it had already ordered the applications for two vacancies [1]. The register now counts **uses**, not products; rebuilt this way it held 47, the ranking among them.

[Figure 1](#fig-vision-discovery) gives the position on 5 September, after the register had been rebuilt.

<a id="fig-vision-discovery"></a>

![Key figures: 12 AI systems known in June, 47 uses found, 28 of them bought or unapproved, 26 pilots running, 2 high-risk uses, and about 20 percent of AI spending on what this vision chooses as the focus.](draft_files/diagram-1.svg)

Figure 1. Key figures diagram: What the register shows

The opportunity is narrower than the noise around it. The first draft of this strategy held 22 opportunities sorted by technology. When each author was asked to trace the idea to a strategic goal, nine could not. Six more led to capabilities that we had already decided to buy as standard services. The remaining seven clustered around order service, forecasting and product content [2]. The focus of this vision comes from that exercise and not from a vote.

This document follows [TOGAF Standard, 10th Edition, ADM Phase A: Architecture Vision](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_goals_and_drivers"></a>

# Business Goals and Drivers

This vision adds no goal of its own. It serves the three goals of the business strategy [3]:

<a id="tbl-vision-goals"></a>**Table 1.** From the business goals to three capabilities

| Business goal | What holds it back | Where AI can help |
| :--- | :--- | :--- |
| Double online sales | Customers leave when an order is uncertain; launches wait for product texts | Order service; product content |
| Keep the 80% promise from one stock view as the acquired stores join | Stock is in the wrong place, although it exists | Forecasting and replenishment |
| Cut IT cost per order by 20% | The same question is answered by hand, and the same assistant is requested twice | Order service; shared foundations |

Three drivers explain the timing:

- **AI arrives without a decision.** Nineteen of 47 uses came inside a product. Suppliers will add more with each release.
- **The law has started.** The AI Act's prohibited practices and the duty of AI literacy have applied since 2 February 2025. The duties for high-risk systems listed in Annex III, such as candidate selection, are set for 2 August 2026, together with the duty to tell people that they are dealing with an AI system, which concerns the order assistant [4].
- **Attention is scarce.** The acquisition absorbs the management time that 26 pilots would need [3].

<a id="sec-scope"></a>

# Scope

**In scope:** every use of a system that infers how to produce its output, whichever route it came by: built, bought, embedded or adopted by an employee. The scope covers predictive systems, such as the fraud score, as much as generative ones [5].

**Out of scope:** the approval of single uses, which goes to the portfolio round in October; the controls per risk tier, which the AI governance board decides at its first meeting on 26 September; robotics and rule-based automation without inference.

<a id="sec-stakeholders_and_concerns"></a>

# Stakeholders and Concerns

Twelve interviews fed this vision [3]. The table groups the stakeholders by power and interest.

<a id="tbl-stakeholder-map"></a>**Table 2.** Stakeholder power/interest matrix and engagement strategies

| Quadrant | Strategy | Stakeholder | Power | Interest | Key Concerns |
| :--- | :--- | :--- | :---: | :---: | :--- |
| Manage Closely (High Power, High Interest) | Manage closely | Chief operating officer (sponsor) | High | High | One page the business can own; no request beyond the existing change budget in the first year. |
| Manage Closely (High Power, High Interest) | Manage closely | Chief risk officer | High | High | No use outside the register; law and harm to people settled before a launch. |
| Manage Closely (High Power, High Interest) | Manage closely | Head of customer operations | High | High | Owns the order assistant; fewer repeated questions; answers that the company can stand by. |
| Manage Closely (High Power, High Interest) | Manage closely | Supply chain director | High | High | Forecasts that planners trust; no new tool while the acquisition is integrated. |
| Manage Closely (High Power, High Interest) | Manage closely | Works council | High | High | No system that ranks or measures employees without their knowledge. |
| Keep Satisfied (High Power, Low Interest) | Keep satisfied | Chief executive and board | High | Low | The three strategic goals; no surprise about AI in the press. |
| Keep Satisfied (High Power, Low Interest) | Keep satisfied | Finance director | High | Low | What each euro of the AI budget replaces or earns; when a pilot ends. |
| Keep Informed (Low Power, High Interest) | Keep informed | Human resources director | Low | High | Two high-risk uses in the human resources suite; applicants treated fairly. |
| Keep Informed (Low Power, High Interest) | Keep informed | Marketing director | Low | High | A shopping assistant, which this vision makes wait. |
| Keep Informed (Low Power, High Interest) | Keep informed | Merchandise director | Low | High | Hours per product launch; texts that are correct for technical products. |
| Monitor (Low Power, Low Interest) | Monitor | Department heads outside the focus | Low | Low | Why their idea is not funded, and what their people may use instead. |
| Monitor (Low Power, Low Interest) | Monitor | Suppliers of business suites | Low | Low | Whether new AI features may be activated, and with how much notice. |

Two concerns changed the text. The finance director asked when a pilot ends, so the first year reports the number of active pilots. The works council asked who decides about employees, so that sentence became the first principle.

<a id="sec-constraints"></a>

# Constraints

- The strategy fits on one page and asks for no more than the existing change budget in the first year [3].
- Registering a minimal-risk use takes less than 15 minutes, or people will stop registering [1].
- Customers in the European Union: the AI Act and the General Data Protection Regulation apply to every customer-facing use.
- The four shared platforms (developer, data, integration and store edge) are used as they are; AI adds no fifth copy of customer or order data.
- Teams that integrate the acquired stores carry no AI work before the last store wave in September 2026.

<a id="sec-principles_that_apply"></a>

# Principles That Apply

Seven AI principles and four red lines accompany this vision in their own document. Three of them decide its shape:

<a id="tbl-vision-principles"></a>**Table 3.** Principles that decide this vision

| Principle | What it means here |
| :--- | :--- |
| People decide about people | No AI system decides alone on hiring, dismissal or credit. The two human resources uses stay switched off until the board has assessed them |
| We own the data, the process and the test | Models are bought and exchangeable. The definition of a good answer is never bought |
| Data stays within its purpose | Personal data reaches a model only through an approved route with a contract behind it |

<a id="sec-baseline_architecture"></a>

# Baseline Architecture Summary

The 47 uses share almost nothing. Teams call model providers directly with their own accounts and copy the documents they need. Customer service and e-commerce asked in the same month for two assistants that would answer the same order question [1]. Returns, delivery and refunds are described in 140 documents, and several contradict each other [6]. No team can say how good its answers are in a way that another team would accept.

By risk, no use is prohibited, 2 are high-risk with Quillmere as deployer, 21 are elevated and 24 are minimal [1]. Half of the estate therefore needs little more than an owner and a line in the register, which is what makes depth affordable elsewhere.

<a id="sec-target_vision"></a>

# Target Architecture Vision

<a id="sec-vision_direction"></a>

## The direction

The committee compared three directions, each drafted on one page [3].

<a id="fig-vision-directions"></a>

![Three directions side by side. A, tools for everyone: popular and quick, with no link to the three goals. B, automate the back office: solid savings in capabilities that are parity and mostly in purchased suites. C, three capabilities in depth, chosen: a direct link to the goals that requires saying no to most functions.](draft_files/diagram-2.svg)

Figure 2. Compare diagram: Three directions for AI

**Direction C** was chosen, with a small part of A: basic literacy for everyone and one approved writing tool. Direction A had a precedent that spoke against it. We had bought 400 licences for a writing assistant and reported an adoption of 71%, and nobody could say what had changed [7].

Ambition is set per capability, because the same company can be ready in one place and not in another [8]:

<a id="tbl-vision-ambition"></a>**Table 4.** Ambition, advantage and sourcing per capability

| Capability | Ambition | What stays ours if a rival buys the same model | Sourcing |
| :--- | :--- | :--- | :--- |
| Customer order service | Redesign | Live stock and the right to change an order, not the conversation | Build on bought models |
| Forecasting and replenishment | Redesign | Eight years of sales, substitutions and local events in the 180 own stores, and the 40 acquired ones since 2024 | Own model on rented infrastructure |
| Product content | Assist, in the first year | Nothing: any rival can generate texts, so this is an efficiency use | Buy a standard tool |

The third column asks what would still be ours if a rival bought the same tool tomorrow [9]. Product content failed it and stayed, openly, as an efficiency use with a small budget. No capability is set at *reinvent*. The board receives one option paper a year on that horizon, so that its absence remains a decision [8].

<a id="sec-vision_architecture"></a>

## The architecture

[Figure 3](#fig-vision-context) shows the target. The focus uses share three foundations: one gateway to approved models, one policy knowledge base with owners, and one evaluation service. The register sees every use, including those that arrive inside a purchased suite.

<a id="fig-vision-context"></a>

![Customers and employees use the three focus uses: order service, forecasting and product content. The focus uses read and act through the order, stock and product services, and take models, policies and tests from the shared AI foundations. The foundations call approved external model providers. The focus uses and the purchased suites are recorded in the AI register.](draft_files/diagram-3.svg)

Figure 3. System Context diagram: AI at Quillmere at the end of the strategy

Models are the part that changes fastest, so the vision makes them replaceable: a customer-facing use must be able to change its model within four weeks. The evaluation set makes that possible. With it, a replacement is a comparison [10].

<a id="sec-vision_appetite"></a>

## How much risk we accept

Ambition without a stated appetite leaves every reviewer to apply a private one. Five sentences go to the board of directors with this vision [8]:

1. No AI system decides alone on hiring, dismissal or access to credit.
2. Wrong answers on a policy stay below an agreed rate per topic, or the topic goes to a person.
3. No personal data reaches a model without an approved contract.
4. An agent may commit the company only up to a fixed amount per case and per day.
5. Up to 15% of the AI budget may go to experiments that can fail.

The last one limits caution and matters as much as the others.

<a id="sec-vision_not_now"></a>

## What we will not do now

<a id="tbl-vision-not-now"></a>**Table 5.** Decisions to wait, with their triggers

| Not now | Why | What would change our mind | Who watches |
| :--- | :--- | :--- | :--- |
| Shopping assistant that recommends products | Recommendations need live stock and a way to measure them | One stock view covers 95% of online orders, including the 40 acquired stores, **and** an evaluation method for recommendations exists | Marketing director, twice a year |
| Robots in stores | No link to the three goals | A new business strategy | Store operations director |
| AI in finance beyond the suite's own features | Parity capability | The supplier's features prove insufficient at the yearly check | Finance director |

A proposal that falls in this table gets its answer within ten working days, with a reference to the row.

<a id="sec-value_proposition_and_kpis"></a>

# Value Proposition and KPIs

<a id="tbl-vision-kpis"></a>**Table 6.** Outcomes and signs of concentration

| Measure | Baseline | Target | Counted by |
| :--- | :--- | :--- | :--- |
| Order contacts solved without staff | 0 | One third, six months after release | Customer operations, monthly |
| Forecast error in fresh food | 22% | 15% | Supply chain, weekly |
| Working hours per product launch | 14 | 9 | Merchandising, per launch |
| AI budget on the focus capabilities | About 20% | 60% | Finance, quarterly |
| Active pilots | 26 | At most 12 | AI register, quarterly |

The first three are results for customers and stores. The last two only show whether we are doing what we said. The baselines of those two signs come from the discovery and the budget analysis [3]; the other values are planning assumptions [11] and are measured before each use is funded.

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-vision-risks"></a>**Table 7.** Risks of the vision

| Risk | Mitigation |
| :--- | :--- |
| Suppliers activate features that nobody has assessed, as the human resources suite did | Release notes of the 20 largest products reviewed each quarter; new contracts require notice before activation |
| The Not now list is read as a refusal of whole departments | Each entry has a reason and a trigger; one approved writing tool and basic literacy for everyone |
| The foundations become a platform programme without customers | Every foundation is delivered with a named focus use; foundations stay at 25% of the money |
| Teams rate their own abilities too kindly and the plan rests on it | Evidence review of the AI capabilities before the foundation budget is fixed |
| The approved uses drift from their registration | Release is complete only when the register entry matches the deployed configuration |
| The strategy ages faster than the business strategy, which ends in 2026 while AI targets run to 2027 | Yearly review, and a full review with the successor business strategy; the option paper on *reinvent* forces the question |

<a id="sec-transition"></a>

# Transition and Investment

The AI budget is 3.0 million euros a year and comes from the existing change budget [12]. Sixty per cent goes to the focus capabilities, 25% to foundations and 15% to literacy and experiments that are allowed to fail [3].

<a id="tbl-vision-steps"></a>**Table 8.** Transition steps

| Step | When | What changes | Ready when |
| :--- | :--- | :--- | :--- |
| 1 Order service first | October 2025 to March 2026 | Policies on returns, delivery and refunds get owners; order assistant and agent copilot use the first gateway and the evaluation service | Order status and delivery questions are answered in production with a hand-over to a person |
| 2 Forecasting follows | January 2026 to January 2027 | Fresh-food forecast runs beside the planners; after the last store wave, it orders in 12 pilot stores from October | Forecast error at target in the pilot stores |
| 3 Content and options | Clothing first, in spring 2026; other categories from autumn | Product texts for categories whose data is good enough; first option paper on *reinvent* | Hours per launch at target in two categories |

Order service starts with order status and delivery because these questions depend on data that is ready, while the 140 policy documents are not [6].

<a id="sec-decision_requested"></a>

# Decision Requested

The executive committee is asked to:

1. Approve direction C and the ambition per capability in [Table 4](#tbl-vision-ambition).
2. Approve the Not now list and its triggers.
3. Name the chief operating officer as accountable for the AI strategy.
4. Submit the five statements on risk to the board of directors, together with the two red lines that are our own choice: no personalized prices, and no analysis of emotions in calls or stores. They give up value on purpose, so management should not decide them alone.

**Decision of 12 September 2025:** 1 to 3 approved, 4 submitted. The board of directors agreed to the statements and the red lines on 19 September.

<a id="sec-next_steps"></a>

# Next Steps

1. The AI governance board adopts the tiers, the red lines and the principles on 26 September.
2. The owners of the 26 pilots propose by 10 October to stop, finish or enter the portfolio round.
3. The portfolio round in October compares all proposals with this vision.
4. The enterprise AI architect reviews the AI capabilities with evidence from November, before the foundation budget is fixed.
5. The strategy's five measures are reported each quarter to this committee.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 1.6: Worked Example — Scoping AI Governance for the Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch01-enterprise-ai-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.1: From Business Strategy to AI Strategy*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.6: Worked Example — An AI Strategy on One Page*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
4. European Union (2024). *Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act)*. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 1.2: AI Systems, Models and Agents Defined*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch01-enterprise-ai-foundations.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 3.3: Data, Platform and Skill Readiness*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch03-ai-capability-model-and-maturity.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 1.3: AI as a General-Purpose Technology*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch01-enterprise-ai-foundations.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.2: Ambition, Horizons and Risk Appetite*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.3: Where AI Creates Advantage*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.4: Build, Buy, Partner and Wait*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
11. DocForge enterprise AI governance examples (2026). *Inventory and strategy case: illustrative assumptions (assumptions.yaml)*.
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 6.6: Worked Example — From Thirty-One Proposals to Twelve Funded*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
