# AI Principles: Quillmere Retail Group

*What we hold to when we use AI, what we never do, and how anyone can check it*

2026-03-13
<a id="sec-purpose"></a>

# Purpose and Scope

Most companies have published AI principles, and most lists look alike. The words are right, and they decide nothing [1]. This document is written to be used in a meeting where somebody wants a yes. It holds seven principles, four red lines and five statements on risk, and says for each one who checks it.

Every principle passed one test: **could a sensible competitor choose the opposite?** "We obey the law" fails, because nobody would choose otherwise. "We tell applicants that AI contributed to a decision, even when the law does not ask for it" passes. It has a cost, and it has already changed a design.

The OECD AI Principles [2] served as the reference for content. We kept what we can act on and added what is specific to a retailer. The enterprise architecture principles continue to apply; where an AI use touches a system of record or an interface, they decide.

This document follows [TOGAF Standard, 10th Edition, architecture principles](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-principles"></a>

# Principles

The principles below are generated from the data file that also feeds the use record and the release checklist, so all three quote the same words.

## AIP-01 · People decide about people

**Domain:** Business

### Statement

A decision on hiring, dismissal, pay, access to credit or a complaint is taken by a named person who has read the case. An AI system may prepare it and may not take it.

### Rationale

These decisions change someone's life and are hard to reverse. In August 2025 a feature that nobody had approved ordered the applications for two vacancies.

### Implications

The person sees the case before the system's opinion. Time for reading is planned and paid for. A use whose value depends on nobody reading is refused. Some processes stay slower than a competitor's.

### Status

Approved

## AIP-02 · Customers and applicants know

**Domain:** Business

### Statement

We tell people when they deal with an AI system, and when AI contributed to a decision about them, even where the law does not require it. A person is always reachable.

### Rationale

We compete on reliability. Customers forgive a slow answer more easily than a confident false one that nobody admits to.

### Implications

A notice at the start of each conversation and a hand-over in every channel. Letters on a decision name the part AI played. Some customers will choose a person, and the contact centre is staffed for them.

### Status

Approved

## AIP-03 · Every use has an owner in the business

**Domain:** Business

### Statement

No AI use runs without one named business owner who answers for its value and its harm.

### Rationale

In June 2025 only 5 of 12 known systems had an owner. Without one, a technical team decides what an acceptable error is, because somebody must.

### Implications

The register refuses an entry without an owner. When the owner leaves, the role's successor confirms within 30 days or the use stops. IT cannot own a use on behalf of a department.

### Status

Approved

## AIP-04 · Data stays within its purpose

**Domain:** Data

### Statement

Data reaches an AI system only for the purpose it was collected for, through an approved route with a contract behind it.

### Rationale

Nine tools were in use without approval, some with customer text pasted into them. A purpose that stretches with each new idea is a promise broken in small steps.

### Implications

Each model has a list of permitted data classes. Service recordings do not become training data without a new assessment. Some useful data stays out of reach.

### Status

Approved

## AIP-05 · We own the data, the process and the test

**Domain:** Data

### Statement

Models, platforms and applications may be bought. The data, the design of the process and the definition of a good result remain ours.

### Rationale

A supplier that also writes the quality report decides what success means, which is a deeper dependency than any contract clause.

### Implications

Business experts have released time to write and judge test cases. Prompts, logs and test sets are exportable by contract. We pay for evaluation that a supplier would have included.

### Status

Approved

## AIP-06 · Measured before release, and after

**Domain:** Application

### Statement

An AI use is released on results against test cases that its business owner has signed, and stays released only while the results hold.

### Rationale

A demonstration shows the best case. Our customers will bring the others.

### Implications

No launch date without a threshold. A change of model or prompt repeats the test. A use whose results fall below its threshold loses scope until they recover.

### Status

Approved

## AIP-07 · The smallest model that passes

**Domain:** Technology

### Statement

We use AI sustainably: of the approved models, a use takes the smallest one that passes its evaluation.

### Rationale

Version 1.0.0 said only that we use AI sustainably. It had no requirement, no measure and no owner, so it decided nothing. Smaller models use less energy and cost less.

### Implications

The release record names the smaller model that was tried and why it failed. A team that prefers a larger model shows the case it wins. Teams spend an extra test run on each release.

### Status

Approved, reworded in 1.1.0

<a id="sec-red_lines"></a>

# Red Lines

A red line is a use that we will not pursue, whatever its value. There is no exception route. Two lines come from the law, and two are our own choice, agreed by the board of directors because they give up value on purpose.

<a id="tbl-red-lines"></a>**Table 1.** Red lines

| Line | We do not | Source | How it is checked |
| :--- | :--- | :--- | :--- |
| RL-1 | Manipulate people, or exploit age, disability or a difficult situation, to change what they do | Law: Article 5(1)(a) and (b) [3] | First question of the intake page |
| RL-2 | Build face databases by scraping images from the internet or cameras without a target, or sort people by sensitive traits from biometric data | Law: Article 5(1)(e) and (g) [3] | Intake page; supplier questionnaire |
| RL-3 | Set prices by person | Our choice; our data policy already said so [1] | Price engine accepts no customer attribute |
| RL-4 | Analyse emotions in calls or in stores | Our choice; the law prohibits it at work and in education, medical and safety reasons apart. For customers it is not prohibited, but high-risk (Annex III, point 1(c)) and subject to notice (Article 50(3)) [3] | Supplier release notes, each quarter |

**RL-4 was tested within five months.** A supplier of contact-centre software offered a mood score for each caller at no extra cost. The operations director turned it off in one afternoon and referred to this page instead of asking for a meeting [1]. The feature also scored the agents' voices, which Article 5(1)(f) prohibits at work [3].

<a id="sec-appetite"></a>

# Risk Appetite

The board of directors agreed five statements with the strategy. The AI governance board may propose changes and may not make them [4]. The last row limits caution, because a board that says only what must not go wrong has asked for inaction [5].

<a id="tbl-appetite"></a>**Table 2.** Five statements on risk

| What may go wrong | Statement |
| :--- | :--- |
| Harm to people | No AI system decides alone on hiring, dismissal or access to credit |
| Wrong information to customers | Wrong answers on a policy stay below 0.5% of the sampled answers per topic over the last four weeks, or the topic goes to a person |
| Loss of confidential data | No personal data to a model without an approved contract |
| Financial loss | An agent may commit us to at most 20 euros per case and 5,000 euros a day |
| Missed opportunity | Up to 15% of the AI budget goes to experiments that are allowed to fail |

The values in the second and fourth rows are set per use at release and may only be lower [6]. The fourth was written for payments to customers. An agent that has to buy goods needs a decision of the board of directors first.

<a id="sec-applying"></a>

# Applying the Principles

<a id="sec-path"></a>

## From a principle to a check

A principle has an effect when somebody can point to the control that would disappear without it. [Figure 1](#fig-principle-path) shows the path, with AIP-01 as the example.

<a id="fig-principle-path"></a>

![Four steps. The principle is that people decide about people. The guardrail is no automated decision on employment. The present control is that the ranking function is off; before any return, the score must be hidden until the recruiter opens the file. The check each quarter is that the function is still off, and after a return a sample of files.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: From a principle to a check

In December the enterprise AI architect asked of each principle: which control would disappear if we deleted this one? For two of the seven the answer was "none" [7]. AIP-07 had no content, and with this version it has a rule. AIP-05 had no control, because no contract mentioned test sets; one entered the supplier clauses that procurement has used since January.

For AIP-01 the answer was a switch: the ranking function of the human resources suite is off. That protects applicants only as long as nobody asks for the function again. We therefore state now what a return requires. The score stays hidden until the recruiter has opened the file, and the suite cannot do this today.

<a id="tbl-controls"></a>**Table 3.** The question, the control and the check behind each principle

| Principle | Review question | Control | Check |
| :--- | :--- | :--- | :--- |
| AIP-01 | Who decides, and what do they see first? | Today: ranking function off. Required before any return, and not available in the suite today: score hidden until the file is open | Each quarter: function still off; after a return, a sample of files |
| AIP-02 | How does the person find out, and how do they reach us? | Notice at the start; hand-over in every channel | Test calls each month |
| AIP-03 | Who answers for the harm? | Register refuses an entry without an owner | Owners confirmed each quarter |
| AIP-04 | For which purpose was this collected? | Gateway policy per data class, for the uses connected to it | Automated test and log review |
| AIP-05 | What do we keep if the supplier leaves? | Contract clause on test sets, prompts and logs | Procurement review at signature |
| AIP-06 | Which result would stop this release? | Release needs signed thresholds | Release record; daily sample afterwards |
| AIP-07 | Which smaller model did you try? | Field in the release record | Release record |

<a id="sec-conflicts"></a>

## When principles pull against each other

A list suggests that all principles can be satisfied together. Teams find out otherwise, and settle it silently in code. We record each conflict with who decided and why, and we do not rank the principles [1].

- **Fair treatment against AIP-04.** To see whether the candidate ranking treats groups equally, we need data that applicants gave for another purpose. *Decided by the board:* the test may use a voluntary, separate sample with its own notice; the attributes never enter the tool.
- **AIP-01 against speed.** Applicants wait 23 days for a first answer [8], and automatic refusals would cut that to one. *Decided by the human resources director with the works council:* no automatic refusal. Speed is sought in how files reach the recruiter.
- **AIP-02 against fraud prevention.** An honest explanation of a refused refund can teach a fraudster the rule. *Decided by the head of customer operations:* the customer learns that an automated check took part and how to reach a person, not which signal decided.
- **AIP-07 against AIP-06.** The smallest model that passes leaves little margin. *Decided by the board:* passing includes the margin that the owner signed. Whoever finds the margin thin asks for a new threshold.

<a id="sec-usage"></a>

## The record of the first five months

From October to February the board and the portfolio meetings logged 24 decisions that cited a principle [6].

<a id="tbl-usage"></a>**Table 4.** Principles cited in decisions, October 2025 to February 2026

| Principle | Times cited | What it changed |
| :--- | ---: | :--- |
| AIP-03 Owner | 9 | Four proposals waited until a department named someone |
| AIP-04 Purpose | 6 | Two uses lost a data source; one tool moved to the approved route |
| AIP-06 Measured | 5 | Two launch dates moved; one pilot ended |
| AIP-01 People decide | 2 | Automatic refusal of applicants rejected; ranking feature stays off |
| AIP-02 Customers know | 2 | Notice text rewritten; hand-over added in the app |
| AIP-05 Our test | 0 | No control behind it until January |
| AIP-07 Smallest model | 0 | No content until this version |

The two zeros are the two principles without a control. A principle that is still at zero next March is merged or removed.

<a id="sec-standards"></a>

# Standards and Guidelines

The principles say what we hold to. Requirements live in documents that specialists can change without a decision of the executive committee.

<a id="tbl-standards"></a>**Table 5.** Documents that carry the detail

| Document | Principles | Status |
| :--- | :--- | :--- |
| Risk tiers and one page of controls per tier | AIP-01, AIP-02, AIP-06 | Mandatory since January 2026 |
| Approved models and the data classes each may receive | AIP-04, AIP-07 | Mandatory; enforced at the gateway for the uses connected to it |
| Supplier clauses: notice before activation, export of tests and logs | AIP-05 | Mandatory in new contracts |
| Evaluation guideline: test sets, thresholds, margins | AIP-06 | Guideline until the evaluation service covers all elevated uses |
| Rules for employees on one page | AIP-03, AIP-04 | Draft |

<a id="sec-exceptions"></a>

# Exceptions and Waivers Process

1. The business owner asks, naming the principle, the use, the reason and the end date. A project cannot ask for itself.
2. The AI governance board decides, since exceptions from controls are one of its nine decisions [4].
3. An exception carries a compensating measure and lasts six months at most, with one extension [9]. An expired one is a finding.
4. No exception exists for red lines or for legal duties [9].

The register holds three open exceptions [6]. The first has no second extension: the payment provider signs the clause or the use returns to the portfolio meeting.

<a id="tbl-exceptions"></a>**Table 6.** Open exceptions on 13 March 2026

| Exception | Principle | Use | Compensating measure | Expires |
| :--- | :--- | :--- | :--- | :--- |
| AIX-01 | AIP-05 | Fraud score of the payment provider | Our own monthly sample of refused payments | 2026-08-31 |
| AIX-02 | AIP-06 | Translation of internal notices | Reader feedback button; no customer text | 2026-06-30 |
| AIX-03 | AIP-07 | Contract comparison in procurement, on the largest model | Smaller model tested again at the next release | 2026-07-31 |

<a id="sec-review"></a>

# Governance and Review

The board owns this document, and the enterprise AI architect maintains it. Three dates keep it alive:

- **Every quarter:** open exceptions, and the checks in [Table 3](#tbl-controls) that failed.
- **Every March:** the count of uses. A principle that decided nothing is rewritten or removed.
- **Every two to three years:** the question whether the list still says who we are.

The principles are published to employees now. They go to customers when each of them has a working control, and not before: when a journalist asks how the fifth is applied, the answer should take one sentence. Anyone, employee or customer, may report a use that breaks a principle to the board's address, and receives an answer within ten working days.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.5: AI Principles and Strategic Guardrails*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
2. OECD (2024). *Recommendation of the Council on Artificial Intelligence (OECD AI Principles), as revised in 2024*. https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449
3. European Union (2024). *Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act)*. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 9.6: Worked Example — Setting Up the AI Governance Board*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch09-ai-governance-operating-model.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.2: Ambition, Horizons and Risk Appetite*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
6. DocForge enterprise AI governance examples (2026). *Inventory and strategy case: illustrative assumptions (assumptions.yaml)*.
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 14.1: From Principles to Controls*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch14-responsible-ai-policies-and-controls.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.6: Worked Example — Assessing Candidate Screening*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 20.4: Exceptions, Debt and Waivers*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch20-architecture-governance-for-ai.qmd
