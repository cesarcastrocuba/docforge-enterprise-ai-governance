---
title: "Architecture Vision: Artificial Intelligence at Quillmere"
subtitle: "Three capabilities in depth, shared foundations, and a list of what we will not do now"
doc_type: arch-vision
initiative: "Enterprise AI strategy"
sponsor: "Chief operating officer"
version: "1.1.1"
status: "Approved"
language: en
date: "2025-09-19"
diagram_style: classic
data:
  stakeholders: "data/stakeholders.yaml"
document_control:
  version: "1.1.1"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Chief risk officer"
    - "Finance partner"
    - "Head of customer operations, supply chain director and merchandise director"
  approvers:
    - "Executive committee"
  history:
    - version: "1.0.0"
      date: "2025-08-22"
      author: "Chief architect"
      changes: "Three directions, one page each, for the first half-day session of the committee"
    - version: "1.1.0"
      date: "2025-09-12"
      author: "Chief architect"
      changes: "Direction C chosen; the Not now list, its triggers and the risk statements added at the committee's request; approved"
    - version: "1.1.1"
      date: "2025-09-19"
      author: "Chief architect"
      changes: "Agreement of the board of directors to the risk statements and two red lines recorded in the decision; nothing else changed"
---

# Problem and Opportunity {#sec-problem_and_opportunity}

In June, internal audit asked which AI systems Quillmere uses. The answer had 12 entries. Discovery found 47: 19 built or commissioned by us, 19 embedded in products we had bought, and 9 tools that employees used without approval [@inv-handbook-1-6]. We were not short of AI. We were short of a reason for each use, and of anybody who answered for it: 5 of the 12 systems had a named business owner.

The scoping also corrected itself. After six weeks, the first register listed products and had 46 entries. Our human resources suite appeared in it as "text assistance for job adverts", minimal risk. On 8 August a recruiter mentioned that applicants now arrived with a score. The supplier had activated a ranking feature in a regular release, and it had already ordered the applications for two vacancies [@inv-handbook-1-6]. The register now counts **uses**, not products; rebuilt this way it held 47, the ranking among them.

@fig-vision-discovery gives the position on 5 September, after the register had been rebuilt.

```diagram
type: stats
id: fig-vision-discovery
title: "What the register shows"
alt: "Key figures: 12 AI systems known in June, 47 uses found, 28 of them bought or unapproved, 26 pilots running, 2 high-risk uses, and about 20 percent of AI spending on what this vision chooses as the focus."
items:
  - value: "12"
    label: Known in June
    text: "5 with a business owner"
  - value: "47"
    label: Uses in the register
    text: "All with an owner"
  - value: "28"
    label: We did not build
    text: "19 embedded, 9 unapproved"
  - value: "2"
    label: High-risk uses
    text: "Both in human resources"
  - value: "26"
    label: Pilots running
    text: "In every function"
  - value: "20%"
    label: Spent on the focus
    text: "Estimate, all AI cost"
```

The opportunity is narrower than the noise around it. The first draft of this strategy held 22 opportunities sorted by technology. When each author was asked to trace the idea to a strategic goal, nine could not. Six more led to capabilities that we had already decided to buy as standard services. The remaining seven clustered around order service, forecasting and product content [@inv-handbook-2-1]. The focus of this vision comes from that exercise and not from a vote.

<!-- standards -->

# Business Goals and Drivers {#sec-business_goals_and_drivers}

This vision adds no goal of its own. It serves the three goals of the business strategy [@inv-handbook-2-6]:

| Business goal | What holds it back | Where AI can help |
| :--- | :--- | :--- |
| Double online sales | Customers leave when an order is uncertain; launches wait for product texts | Order service; product content |
| Keep the 80% promise from one stock view as the acquired stores join | Stock is in the wrong place, although it exists | Forecasting and replenishment |
| Cut IT cost per order by 20% | The same question is answered by hand, and the same assistant is requested twice | Order service; shared foundations |

: From the business goals to three capabilities {#tbl-vision-goals}

Three drivers explain the timing:

- **AI arrives without a decision.** Nineteen of 47 uses came inside a product. Suppliers will add more with each release.
- **The law has started.** The AI Act's prohibited practices and the duty of AI literacy have applied since 2 February 2025. The duties for high-risk systems listed in Annex III, such as candidate selection, are set for 2 August 2026, together with the duty to tell people that they are dealing with an AI system, which concerns the order assistant [@inv-ai-act].
- **Attention is scarce.** The acquisition absorbs the management time that 26 pilots would need [@inv-handbook-2-6].

# Scope {#sec-scope}

**In scope:** every use of a system that infers how to produce its output, whichever route it came by: built, bought, embedded or adopted by an employee. The scope covers predictive systems, such as the fraud score, as much as generative ones [@inv-handbook-1-2].

**Out of scope:** the approval of single uses, which goes to the portfolio round in October; the controls per risk tier, which the AI governance board decides at its first meeting on 26 September; robotics and rule-based automation without inference.

# Stakeholders and Concerns {#sec-stakeholders_and_concerns}

Twelve interviews fed this vision [@inv-handbook-2-6]. The table groups the stakeholders by power and interest.

<!-- vision-stakeholder-map -->

Two concerns changed the text. The finance director asked when a pilot ends, so the first year reports the number of active pilots. The works council asked who decides about employees, so that sentence became the first principle.

# Constraints {#sec-constraints}

- The strategy fits on one page and asks for no more than the existing change budget in the first year [@inv-handbook-2-6].
- Registering a minimal-risk use takes less than 15 minutes, or people will stop registering [@inv-handbook-1-6].
- Customers in the European Union: the AI Act and the General Data Protection Regulation apply to every customer-facing use.
- The four shared platforms (developer, data, integration and store edge) are used as they are; AI adds no fifth copy of customer or order data.
- Teams that integrate the acquired stores carry no AI work before the last store wave in September 2026.

# Principles That Apply {#sec-principles_that_apply}

Seven AI principles and four red lines accompany this vision in their own document. Three of them decide its shape:

| Principle | What it means here |
| :--- | :--- |
| People decide about people | No AI system decides alone on hiring, dismissal or credit. The two human resources uses stay switched off until the board has assessed them |
| We own the data, the process and the test | Models are bought and exchangeable. The definition of a good answer is never bought |
| Data stays within its purpose | Personal data reaches a model only through an approved route with a contract behind it |

: Principles that decide this vision {#tbl-vision-principles}

# Baseline Architecture Summary {#sec-baseline_architecture}

The 47 uses share almost nothing. Teams call model providers directly with their own accounts and copy the documents they need. Customer service and e-commerce asked in the same month for two assistants that would answer the same order question [@inv-handbook-1-6]. Returns, delivery and refunds are described in 140 documents, and several contradict each other [@inv-handbook-3-3]. No team can say how good its answers are in a way that another team would accept.

By risk, no use is prohibited, 2 are high-risk with Quillmere as deployer, 21 are elevated and 24 are minimal [@inv-handbook-1-6]. Half of the estate therefore needs little more than an owner and a line in the register, which is what makes depth affordable elsewhere.

# Target Architecture Vision {#sec-target_vision}

## The direction {#sec-vision_direction}

The committee compared three directions, each drafted on one page [@inv-handbook-2-6].

```diagram
type: compare
id: fig-vision-directions
title: "Three directions for AI"
alt: "Three directions side by side. A, tools for everyone: popular and quick, with no link to the three goals. B, automate the back office: solid savings in capabilities that are parity and mostly in purchased suites. C, three capabilities in depth, chosen: a direct link to the goals that requires saying no to most functions."
items:
  - label: "A. Tools for everyone"
    text: "Licences and training for all office staff. Popular and quick; no link to the three goals."
  - label: "B. Automate the back office"
    text: "Finance, HR and purchasing first. Solid savings; parity capabilities, mostly in purchased suites."
  - label: "C. Three capabilities in depth (chosen)"
    text: "Order service, forecasting, product content. Direct link to the goals; no to most functions."
```

**Direction C** was chosen, with a small part of A: basic literacy for everyone and one approved writing tool. Direction A had a precedent that spoke against it. We had bought 400 licences for a writing assistant and reported an adoption of 71%, and nobody could say what had changed [@inv-handbook-1-3].

Ambition is set per capability, because the same company can be ready in one place and not in another [@inv-handbook-2-2]:

| Capability | Ambition | What stays ours if a rival buys the same model | Sourcing |
| :--- | :--- | :--- | :--- |
| Customer order service | Redesign | Live stock and the right to change an order, not the conversation | Build on bought models |
| Forecasting and replenishment | Redesign | Eight years of sales, substitutions and local events in the 180 own stores, and the 40 acquired ones since 2024 | Own model on rented infrastructure |
| Product content | Assist, in the first year | Nothing: any rival can generate texts, so this is an efficiency use | Buy a standard tool |

: Ambition, advantage and sourcing per capability {#tbl-vision-ambition}

The third column asks what would still be ours if a rival bought the same tool tomorrow [@inv-handbook-2-3]. Product content failed it and stayed, openly, as an efficiency use with a small budget. No capability is set at *reinvent*. The board receives one option paper a year on that horizon, so that its absence remains a decision [@inv-handbook-2-2].

## The architecture {#sec-vision_architecture}

@fig-vision-context shows the target. The focus uses share three foundations: one gateway to approved models, one policy knowledge base with owners, and one evaluation service. The register sees every use, including those that arrive inside a purchased suite.

```diagram
type: c4-context
id: fig-vision-context
title: "AI at Quillmere at the end of the strategy"
alt: "Customers and employees use the three focus uses: order service, forecasting and product content. The focus uses read and act through the order, stock and product services, and take models, policies and tests from the shared AI foundations. The foundations call approved external model providers. The focus uses and the purchased suites are recorded in the AI register."
elements:
  - {id: customer, kind: person, label: "Customer", description: "Asks about an order and may always reach a person", at: [0, 0]}
  - {id: staff, kind: person, label: "Employee", description: "Service agent, planner or product editor who corrects and decides", at: [0, 1]}
  - {id: focus, kind: system, label: "Three focus uses", description: "Order service, forecasting, product content", at: [1, 0]}
  - {id: found, kind: system, label: "AI foundations", description: "Model gateway, policy knowledge base, evaluation service", at: [1, 1]}
  - {id: core, kind: system, label: "Order, stock and product services", description: "Existing APIs and data products", at: [2, 0]}
  - {id: models, kind: system, external: true, label: "Model providers", description: "Approved models, exchangeable", at: [1, 2]}
  - {id: register, kind: system, label: "AI register", description: "Every use, its owner and its tier", at: [2, 1]}
  - {id: suites, kind: system, external: true, label: "Purchased suites", description: "AI features of suppliers", at: [2, 2]}
relations:
  - {from: customer, to: focus, label: "Asks"}
  - {from: staff, to: focus, label: "Reviews, corrects"}
  - {from: focus, to: found, label: "Models, policies, tests"}
  - {from: focus, to: core, label: "Reads, acts"}
  - {from: found, to: models, label: "Sends prompts"}
  - {from: focus, to: register, label: "Registered"}
  - {from: suites, to: register, label: "New features"}
```

Models are the part that changes fastest, so the vision makes them replaceable: a customer-facing use must be able to change its model within four weeks. The evaluation set makes that possible. With it, a replacement is a comparison [@inv-handbook-2-4].

## How much risk we accept {#sec-vision_appetite}

Ambition without a stated appetite leaves every reviewer to apply a private one. Five sentences go to the board of directors with this vision [@inv-handbook-2-2]:

1. No AI system decides alone on hiring, dismissal or access to credit.
2. Wrong answers on a policy stay below an agreed rate per topic, or the topic goes to a person.
3. No personal data reaches a model without an approved contract.
4. An agent may commit the company only up to a fixed amount per case and per day.
5. Up to 15% of the AI budget may go to experiments that can fail.

The last one limits caution and matters as much as the others.

## What we will not do now {#sec-vision_not_now}

| Not now | Why | What would change our mind | Who watches |
| :--- | :--- | :--- | :--- |
| Shopping assistant that recommends products | Recommendations need live stock and a way to measure them | One stock view covers 95% of online orders, including the 40 acquired stores, **and** an evaluation method for recommendations exists | Marketing director, twice a year |
| Robots in stores | No link to the three goals | A new business strategy | Store operations director |
| AI in finance beyond the suite's own features | Parity capability | The supplier's features prove insufficient at the yearly check | Finance director |

: Decisions to wait, with their triggers {#tbl-vision-not-now}

A proposal that falls in this table gets its answer within ten working days, with a reference to the row.

# Value Proposition and KPIs {#sec-value_proposition_and_kpis}

| Measure | Baseline | Target | Counted by |
| :--- | :--- | :--- | :--- |
| Order contacts solved without staff | 0 | One third, six months after release | Customer operations, monthly |
| Forecast error in fresh food | 22% | 15% | Supply chain, weekly |
| Working hours per product launch | 14 | 9 | Merchandising, per launch |
| AI budget on the focus capabilities | About 20% | 60% | Finance, quarterly |
| Active pilots | 26 | At most 12 | AI register, quarterly |

: Outcomes and signs of concentration {#tbl-vision-kpis}

The first three are results for customers and stores. The last two only show whether we are doing what we said. The baselines of those two signs come from the discovery and the budget analysis [@inv-handbook-2-6]; the other values are planning assumptions [@inv-assumptions] and are measured before each use is funded.

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| Suppliers activate features that nobody has assessed, as the human resources suite did | Release notes of the 20 largest products reviewed each quarter; new contracts require notice before activation |
| The Not now list is read as a refusal of whole departments | Each entry has a reason and a trigger; one approved writing tool and basic literacy for everyone |
| The foundations become a platform programme without customers | Every foundation is delivered with a named focus use; foundations stay at 25% of the money |
| Teams rate their own abilities too kindly and the plan rests on it | Evidence review of the AI capabilities before the foundation budget is fixed |
| The approved uses drift from their registration | Release is complete only when the register entry matches the deployed configuration |
| The strategy ages faster than the business strategy, which ends in 2026 while AI targets run to 2027 | Yearly review, and a full review with the successor business strategy; the option paper on *reinvent* forces the question |

: Risks of the vision {#tbl-vision-risks}

# Transition and Investment {#sec-transition}

The AI budget is 3.0 million euros a year and comes from the existing change budget [@inv-handbook-6-6]. Sixty per cent goes to the focus capabilities, 25% to foundations and 15% to literacy and experiments that are allowed to fail [@inv-handbook-2-6].

| Step | When | What changes | Ready when |
| :--- | :--- | :--- | :--- |
| 1 Order service first | October 2025 to March 2026 | Policies on returns, delivery and refunds get owners; order assistant and agent copilot use the first gateway and the evaluation service | Order status and delivery questions are answered in production with a hand-over to a person |
| 2 Forecasting follows | January 2026 to January 2027 | Fresh-food forecast runs beside the planners; after the last store wave, it orders in 12 pilot stores from October | Forecast error at target in the pilot stores |
| 3 Content and options | Clothing first, in spring 2026; other categories from autumn | Product texts for categories whose data is good enough; first option paper on *reinvent* | Hours per launch at target in two categories |

: Transition steps {#tbl-vision-steps}

Order service starts with order status and delivery because these questions depend on data that is ready, while the 140 policy documents are not [@inv-handbook-3-3].

# Decision Requested {#sec-decision_requested}

The executive committee is asked to:

1. Approve direction C and the ambition per capability in @tbl-vision-ambition.
2. Approve the Not now list and its triggers.
3. Name the chief operating officer as accountable for the AI strategy.
4. Submit the five statements on risk to the board of directors, together with the two red lines that are our own choice: no personalized prices, and no analysis of emotions in calls or stores. They give up value on purpose, so management should not decide them alone.

**Decision of 12 September 2025:** 1 to 3 approved, 4 submitted. The board of directors agreed to the statements and the red lines on 19 September.

# Next Steps {#sec-next_steps}

1. The AI governance board adopts the tiers, the red lines and the principles on 26 September.
2. The owners of the 26 pilots propose by 10 October to stop, finish or enter the portfolio round.
3. The portfolio round in October compares all proposals with this vision.
4. The enterprise AI architect reviews the AI capabilities with evidence from November, before the foundation budget is fixed.
5. The strategy's five measures are reported each quarter to this committee.
