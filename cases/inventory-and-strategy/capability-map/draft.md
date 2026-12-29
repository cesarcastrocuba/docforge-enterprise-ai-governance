---
title: "AI Capability Map: Quillmere Retail Group"
subtitle: "What we can do with AI according to evidence, and what the funded uses need first"
doc_type: capability-map
scope: "The twelve enterprise AI capabilities of Quillmere Retail Group; the business capability map is a separate document"
heat: "maturity"
language: en
date: "2025-12-12"
diagram_style: classic
data:
  capabilities: "data/capabilities.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Enterprise AI architect"
  reviewers:
    - "Owners of the nine reviewed uses"
    - "Chief architect"
    - "Finance partner"
  approvers:
    - "Chief operating officer"
  history:
    - version: "0.9.0"
      date: "2025-11-28"
      author: "Enterprise AI architect"
      changes: "Evidenced levels shown to the nine use owners and the twelve capability owners for correction"
    - version: "1.0.0"
      date: "2025-12-12"
      author: "Enterprise AI architect"
      changes: "Two reasons corrected, no level changed; targets, increments and the foundation budget added"
---

# Purpose and Scope {#sec-purpose_and_scope}

Four of our twelve funded AI uses are waiting for something. The questionnaire of this autumn cannot say for what: eleven managers rated our AI abilities, and the average was a comfortable 2.9 of 5 [@inv-handbook-3-2]. The chief operating officer did not believe it and asked for a profile that could carry the foundation budget of the next 18 months. This document is that profile. It rests on nine uses that we visited, and its average is **1.8** [@inv-handbook-3-6].

The map holds twelve abilities to direct, enable and assure the use of AI. It says nothing about what the retailer sells or plans; that is the business capability map. The two meet in one place: each focus capability of the business names the AI capabilities it depends on.

## How the levels were found {#sec-method}

We chose nine uses: both high-risk ones, four elevated and three minimal. For each claimed level the architect asked for one case that shows it [@inv-handbook-3-6]. A document that exists counts for little, a document in use counts for more, and an effect that somebody can show counts most.

| Level | Meaning in this map | Example: evaluation |
| :--- | :--- | :--- |
| 1 Ad hoc | Depends on individuals | Somebody tries a few questions before launch |
| 2 Repeatable | Done in several uses, each in its own way | Some teams keep test sets |
| 3 Defined | One agreed way, used by all relevant uses | Every elevated use has an owned test set and thresholds |
| 4 Managed | Measured and steered by results | Release depends on results; trends are reviewed |
| 5 Adaptive | Improves from experience and outside change | New failures enter the test sets within days |

: Levels that an assessor can confirm or reject {#tbl-levels}

The colour key uses the CMMI names (Initial, Managed, Defined, Quantitatively managed, Optimizing). The table above gives the meaning in this map, and its 'Managed' is CMMI level 4. No bonus and no ranking of departments depends on a level.

<!-- standards -->

# Capability Map {#sec-capability_map}

@fig-capability-map shows the evidenced levels. No capability is above 3, and five of the twelve are at level 1.

```diagram
type: capability-map
id: fig-capability-map
title: "Twelve AI capabilities by evidenced maturity"
alt: "Three columns. Direct: strategy and portfolio at level 3, policy and risk tiers 1, value management 1, sourcing 2. Enable: data and knowledge 2, platform 2, evaluation 1, engineering and delivery 3, skills and change 2. Assure: inventory and classification 3, monitoring and incidents 1, audit and reporting 1."
heat_scale: maturity
legend: auto
capabilities:
  - {id: direct, name: "Direct", level: 1, heat: 2}
  - {id: strategy-portfolio, name: "Strategy and portfolio", level: 2, parent: direct, heat: 3}
  - {id: policy-tiers, name: "Policy and risk tiers", level: 2, parent: direct, heat: 1}
  - {id: value-management, name: "Value management", level: 2, parent: direct, heat: 1}
  - {id: sourcing, name: "Sourcing", level: 2, parent: direct, heat: 2}
  - {id: enable, name: "Enable", level: 1, heat: 2}
  - {id: data-knowledge, name: "Data and knowledge", level: 2, parent: enable, heat: 2}
  - {id: platform, name: "Platform", level: 2, parent: enable, heat: 2}
  - {id: evaluation, name: "Evaluation", level: 2, parent: enable, heat: 1}
  - {id: engineering-delivery, name: "Engineering and delivery", level: 2, parent: enable, heat: 3}
  - {id: skills-change, name: "Skills and change", level: 2, parent: enable, heat: 2}
  - {id: assure, name: "Assure", level: 1, heat: 2}
  - {id: inventory, name: "Inventory and classification", level: 2, parent: assure, heat: 3}
  - {id: monitoring-incidents, name: "Monitoring and incidents", level: 2, parent: assure, heat: 1}
  - {id: audit-reporting, name: "Audit and reporting", level: 2, parent: assure, heat: 1}
```

# Capability Definitions {#sec-capability_definitions}

A capability is written as an outcome, so that buying a tool cannot raise a level by itself [@inv-handbook-3-1].

| Capability | The outcome that shows it works |
| :--- | :--- |
| Strategy and portfolio | Funded uses follow the strategy, and others stop |
| Policy and risk tiers | Teams know what applies to their use without asking |
| Value management | Benefits are measured against a baseline |
| Sourcing | Contracts give the needed rights, data terms and exits |
| Data and knowledge | Uses find authoritative, lawful and current content |
| Platform | Teams reach models and tools through a shared, controlled path |
| Evaluation | Quality is measured before release and afterwards |
| Engineering and delivery | Changes reach users quickly and can be reversed |
| Skills and change | People can use, challenge and improve AI in their work |
| Inventory and classification | Every use is known, owned and tiered |
| Monitoring and incidents | Failures are noticed and handled before they spread |
| Audit and reporting | Claims about AI can be proved to an outsider |

: The outcome of each capability {#tbl-outcomes}

The generated table gives the home, the owner and the tools of each one. The AI hub owns what is scarce and shared, existing functions keep what they already have the authority for, and internal audit never checks its own work [@inv-handbook-3-5].

<!-- capability-definitions -->

# Heat Map Analysis {#sec-heat_map_analysis}

## Claims against evidence {#sec-claims}

| Capability | Claimed | Evidenced | What the nine uses showed |
| :--- | ---: | ---: | :--- |
| Strategy and portfolio | 3 | 3 | Every funded use traces to a goal; pilots outside the focus are ending |
| Policy and risk tiers | 2 | 1 | Tiers exist; no team could say which controls follow from its own |
| Value management | 2 | 1 | One of nine uses had measured the process before the change |
| Sourcing | 4 | 2 | Good contracts on price; no duty to announce new AI features |
| Data and knowledge | 4 | 2 | Good order and stock data; 140 policy documents, several in conflict, few with an owner |
| Platform | 3 | 2 | Two teams on the gateway, the others with their own keys |
| Evaluation | 3 | 1 | Of four elevated uses, one had a test set, one had ten questions in a spreadsheet, two had nothing |
| Engineering and delivery | 3 | 3 | Releases are automated and can be reversed |
| Skills and change | 3 | 2 | Training covers the tool, not when to overrule it |
| Inventory and classification | 3 | 3 | All nine entries matched reality; an outside check found one use that was missing |
| Monitoring and incidents | 3 | 1 | Availability is watched; nobody would notice a wrong answer |
| Audit and reporting | 2 | 1 | No AI use has been audited |

: Claimed and evidenced levels, December 2025 {#tbl-claims}

The levels and the evaluation finding come from the review [@inv-handbook-3-6] [@inv-handbook-3-2]; the notes of the visits support the other findings [@inv-assumptions]. Nobody lied. A manager remembers the policy that was approved and not the project that ignored it. The manager responsible for evaluation thanked us for the 1: two budgets in a row had refused the role that this level explains.

## The four that fell by two {#sec-fell}

Sourcing, data and knowledge, evaluation, and monitoring lost two levels each. Together they explain every waiting use.

| Waiting use | Waits for | Why it cannot go around it |
| :--- | :--- | :--- |
| Order assistant, topic returns | Data and knowledge; evaluation | It would quote whichever return policy it finds. Its returns and refunds questions were judged on contradictory policies, and the owner has not yet signed the release threshold |
| Agent copilot | Monitoring and incidents | A wrong suggestion reaches a customer through a person, and no agreed route says who switches it off |
| Call summaries from a supplier | Sourcing | The contract does not say what the supplier may do with the recordings |
| Product texts | Evaluation | Nobody has defined a usable text, so every reviewer decides anew |

: Funded uses that wait, and the missing ability {#tbl-waiting}

The average hides this. An enterprise with 1.8 everywhere would have a slow, even problem. We have three abilities at 3 and a hole under our four most visible uses.

## What the map does not say {#sec-limits}

A low level is no reason to invest. Audit and reporting is at 1 and gets a target of 2, because 48 uses do not need the apparatus of a bank. Neither does the map prove that higher is better: from now on it is shown next to the number of waiting uses and the time to first release.

The architect who led this review also owns the inventory, and entries drawn from a register cannot reveal what the register lacks. The head of internal audit therefore checked it from outside, with 30 contracts and one week of network records. One use was missing, a translation tool in logistics, and is now registered [@inv-assumptions]. The level stands, with that remark.

The sample is small. Nine of 48 uses can miss a weakness that only a tenth would show, and the three minimal uses told us little about monitoring. The yearly review will draw other uses.

# Application Mapping {#sec-application_mapping}

The last column of the generated table lists the tools in use today. It shows two gaps that no purchase closes by itself. Evaluation ran on spreadsheets in the uses we reviewed, which is acceptable for one team and useless for release decisions across teams. The evaluation service of the portfolio roadmap is being built this quarter, and none of the nine uses is on it yet. Policy knowledge sits on the intranet, where search returns the most visited document and not the valid one.

We looked for a third gap and did not find it. A tool for the inventory was offered by two suppliers this autumn. The architecture repository does the work for 48 uses, and the capability is at its target.

# Recommendations {#sec-recommendations}

## Targets for June 2027 {#sec-targets}

A target is the lowest level that the strategy and the risks require. Three capabilities aim at 4. Evaluation and platform do so because customer-facing uses depend on them: a wrong answer or an unavailable model reaches customers directly. Strategy and portfolio has another reason. The focus is paid for by pilots that end, so stopping has to follow results at every quarterly review, which is what level 4 means here. Two stay where they are, on purpose.

| Capability | Evidenced | Target | First increment | Wave |
| :--- | ---: | ---: | :--- | :--- |
| Evaluation | 1 | 4 | Owned test sets for elevated uses | 1 |
| Data and knowledge | 2 | 3 | Owners for customer policies | 1 |
| Sourcing | 2 | 3 | Notice clause for new AI features | 1 |
| Platform | 2 | 4 | Gateway for all customer-facing uses | 2 |
| Monitoring and incidents | 1 | 3 | AI incident route and definitions | 2 |
| Skills and change | 2 | 3 | Training for supervisors of AI output | 2 |
| Audit and reporting | 1 | 2 | Yearly sample by internal audit | 3 |
| Strategy and portfolio | 3 | 4 | Stop rule at every quarterly review | Rule |
| Policy and risk tiers | 1 | 3 | One page of controls per tier | Rule |
| Value management | 1 | 3 | Baseline before funding | Rule |
| Engineering and delivery | 3 | 3 | None | None |
| Inventory and classification | 3 | 3 | None | None |

: Targets and first increments {#tbl-targets}

## Three waves, never more than three increments {#sec-waves}

Ten gaps closed together would give ten items "in progress" for a year. We run at most three at a time [@inv-handbook-3-4]. The three marked *Rule* need a decision and no team: the board, the chief risk officer and finance adopt them in January.

```diagram
type: timeline
id: fig-waves
title: "Three waves and the use that needs each one"
alt: "Four moments. January 2026: three rules adopted. Wave 1, January to April 2026: test sets, policy owners and notice clauses, needed by the order assistant. Wave 2, May to September 2026: gateway, incident route and supervisor training, needed by the agent copilot. Wave 3, October 2026 to June 2027: feature store and audit sample, needed by forecasting."
items:
  - label: "Jan 2026"
    text: "Three rules: stop rule, controls per tier, baseline"
  - label: "Wave 1, Jan to Apr"
    text: "Test sets, policy owners, notice clauses. For the order assistant."
  - label: "Wave 2, May to Sep"
    text: "Gateway, incident route, supervisor training. For the agent copilot."
  - label: "Wave 3, to Jun 2027"
    text: "Feature store, audit sample. For forecasting."
```

| Increment | In use when | First customer |
| :--- | :--- | :--- |
| Owned test sets | The order assistant's returns topic is released on thresholds that its owner signed | Head of customer operations |
| Owners for customer policies | One valid text each for returns, delivery and refunds, with a named owner | Order assistant |
| Notice clause | The first supplier announces an AI feature before activating it | Human resources director |
| Gateway for customer-facing uses | No customer-facing use calls a model with its own key | Agent copilot |
| AI incident route for all uses | A wrong answer reported on a Saturday reaches a person who can switch the use off | Agent copilot |
| Training for supervisors | A team leader can say when to overrule a suggestion, with an example | Agent copilot |
| Feature store, second increment of data and knowledge | The fresh-food forecast and the store order proposals read the same calculated inputs, and neither team keeps its own copy | Data science lead |
| Yearly sample by internal audit | Audit has followed three released uses from the register entry to the evidence and reported what was missing | Chief risk officer |

: How we will know that an increment works {#tbl-increments}

The order assistant and the copilot launch in March, before wave 2. The architecture review of 10 December therefore made an incident definition and a tested switch a condition of their launch, due on 13 February and delivered by their own project. Wave 2 turns that local answer into a route for every use. Until the evaluation service watches the copilot, two experienced agents also read 50 of its suggestions a day.

**An objection on the record.** The data science lead wanted the feature store first. Only forecasting would use it, and forecasting is approved and has not yet started, so it can wait for wave 3. The written objection is kept with this decision [@inv-handbook-3-4].

## What it costs {#sec-cost}

The foundation budget stays at the 25% that the strategy foresaw: 0.75 million euros a year, about 1.1 million for the 18 months. Its contents change. The draft budget held 0.24 million for a second model platform. That money moves to evaluation (0.15 million, mostly one permanent role) and to released time for policy owners (0.09 million) [@inv-assumptions].

## Decision {#sec-decision}

The chief operating officer approved on 12 December 2025 the targets, the order of the waves and the changed foundation budget. Three measures go to the executive committee each quarter:

1. funded uses that wait for a missing ability: 4 today, at most 1 by June 2026;
2. median time from funding to first release: 31 weeks today, 20 by June 2026;
3. evidenced level of the capabilities with an increment in progress, checked on real cases and never by questionnaire.
