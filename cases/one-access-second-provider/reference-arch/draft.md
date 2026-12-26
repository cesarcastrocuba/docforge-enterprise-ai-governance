# Reference Architecture: AI on Four Existing Platforms

*Fifteen blocks, six of them new, and a value on every line*

2026-07-31
<a id="sec-purpose_scope"></a>

# Purpose and Scope

This architecture answers one question for a team with a funded AI use: **what is already there, and what must we build ourselves?** It covers all uses of the elevated and high-risk tiers that we build or commission. Purchased products with AI inside follow it at two points only, the register and the records.

It is a thin fifth platform on four existing ones: developer platform, data platform, integration platform and store edge [1]. We did not create a department for it.

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_context"></a>

# Problem and Context

Twelve funded uses were waiting in three waves. The first two had begun on their own, and after four months they reached models in two different ways [1]. With twelve, we would have had twelve answers to the same questions: which model is allowed, where the prompt lives and who sees the record.

<a id="tbl-options"></a>**Table 1.** Starting points compared in December 2025 [1]

| Option | Advantage | Decision |
| :--- | :--- | :--- |
| Complete AI suite of the cloud provider | Fast and integrated | Rejected: a second search and a second identity beside our own; 520,000 euros a year |
| Each use decides, unify later | No waiting | Rejected: two uses had already diverged |
| Thin platform on what exists | Reuse, clear owners | **Chosen:** 310,000 euros a year with two people |

**Use it** for assistants that answer from our sources, for predictions that lead to an action and for agents. **Do not use it** for a trial with invented data that ends within six weeks. Such a trial needs a register entry and nothing else [2].

<a id="sec-principles_applied"></a>

# Principles Applied

- **Existing before new.** A block is created only if none of the four platforms can carry it.
- **Two uses or none.** The first draft had 34 blocks. Twenty-one were needed by one use or by none; they were removed or moved to the pattern concerned. Two that seven uses needed were missing: approved texts and the hand-over to a person [3].
- **The use never has more rights than the person.** Identity travels through all layers [4].
- **Content from outside cannot act.** A use that reads e-mails or web pages starts no consequential action without a confirmation [4].
- **Every connection states its values.** New in this version, after the order proposals in June.

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-overview) shows a use in the middle of the blocks that it needs. The use belongs to its team. Everything around it exists once.

<a id="fig-overview"></a>

![A customer or employee works in a channel or the service system, which calls the AI use. The use takes facts from business interfaces and an event stream, passages from search over approved texts and data products, and answers from the model gateway, which calls the model providers. The gateway checks the prompt version in the prompt service, where the evaluation stores its test results.](draft_files/diagram-1.svg)

Figure 1. Container diagram: One AI use and the shared blocks

The numbers V1 to V5 lead to the values in [Table 2](#tbl-values). The picture leaves out identity and the register, which touch everything, and the blocks inside the channel, such as workflow and hand-over.

<a id="sec-values"></a>

## Four values on every connection

The first version described the boxes on 40 pages and the arrows in no sentence [1]. In June, the order proposals for 24 pilot stores read stock from the data product, exactly as this architecture recommended. The stock was 14 hours old on average. The proposals at five in the morning did not see the deliveries of the evening, and ordered them again. Goods worth 38,000 euros could not be sold in time [1].

The age stood in the data catalogue, and the picture showed a simple arrow.

<a id="tbl-values"></a>**Table 2.** Values of the most used connections [2]

| Connection | Freshness | Response time | Availability | What is missing |
| :--- | :--- | :--- | :--- | :--- |
| V1 Order interface | Seconds | 0.2 s | 99.9% | Marketplace orders of partners |
| V2 Stock events | Under 5 minutes | Continuous | 99.9% | Goods on open shelves |
| V3 Stock data product | 14 hours on average | 2 s | 99.5% | Deliveries of the last evening |
| V4 Search over approved texts | 4 hours after a change | 0.4 s | 99.9% | Oral exceptions |
| V5 Model gateway | Not applicable | 38 ms added | 99.9% as target | Judgement whether an answer is right |

A team writes its own needs beside these values before it builds. If a need is stricter than the value, the template stops. In the first two weeks, this happened once: the substitution suggestions wanted to use the stock data product as well.

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

Fifteen blocks fit on one page. Nine existed and received a connection for AI. Six are new: hand-over, gateway, approved texts, prompt storage, evaluation and register [1].

<a id="tbl-reference-abbs"></a>**Table 3.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-04 | Business | Hand-over to a person | Passes facts, steps taken and the open question to an employee | Customer operations |
| ABB-14 | Business | Register of uses | Purpose, owner, tier, data class and dependencies of each use | AI governance board |
| ABB-06 | Data | Approved texts | Policies and fixed wordings with owner and validity | Policy owners |
| ABB-07 | Data | Search | Finds passages the user may see | Data platform team |
| ABB-09 | Data | Data product | Described data with owner, age and purpose | Data platform team |
| ABB-10 | Data | Event stream | Changes as they happen | Integration platform team |
| ABB-01 | Application | Channel | Place where a person meets an AI function: app, website or store device | Digital channels |
| ABB-02 | Application | Service workplace | Place where an employee works with a case and an AI suggestion | Customer operations |
| ABB-03 | Application | Workflow | Steps, approvals and timers around an AI result | Integration platform team |
| ABB-08 | Application | Business interface | Reads facts and starts actions under the rules of the system that owns them | Integration platform team |
| ABB-15 | Application | Website content | Pages that show generated or retrieved content | Digital channels |
| ABB-05 | Technology | Model gateway | One access to approved models, with limits, records and data rules | AI platform team |
| ABB-11 | Technology | Identity | Identity of person, use and agent through all layers | Security architecture |
| ABB-12 | Technology | Prompt storage | Versions of prompts, linked to test results | AI platform team |
| ABB-13 | Technology | Evaluation | Tests before a release and samples in operation | Evaluation lead |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

<a id="tbl-reference-sbbs"></a>**Table 4.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Store app and staff devices | ABB-01 | Web Content Accessibility Guidelines 2.2 | Current | Digital channels |
| SBB-02 | Service system with side panel | ABB-02, ABB-04 | — | Current | Customer operations |
| SBB-03 | Workflow engine | ABB-03 | BPMN 2.0 | Current | Integration platform team |
| SBB-04 | Gateway service 1.3 | ABB-05 | OpenAPI 3.1 | Current | AI platform team |
| SBB-05 | Policy knowledge base | ABB-06 | — | Current | Policy owners |
| SBB-06 | Enterprise search index | ABB-07 | — | Current | Data platform team |
| SBB-07 | Order and stock interfaces | ABB-08 | OpenAPI 3.1 | Current | Integration platform team |
| SBB-08 | Stock and sales data products | ABB-09 | — | Current | Data platform team |
| SBB-09 | Order and delivery events | ABB-10 | CloudEvents 1.0 | Current | Integration platform team |
| SBB-10 | Company identity service | ABB-11 | OpenID Connect | Current | Security architecture |
| SBB-11 | Prompt folders in the code repository | ABB-12 | — | Containment | AI platform team |
| SBB-12 | Prompt service | ABB-12 | — | Current | AI platform team |
| SBB-13 | Evaluation service | ABB-13 | — | Current | Evaluation lead |
| SBB-14 | Register in the architecture repository | ABB-14 | — | Current | AI governance board |
| SBB-15 | Web shop content service | ABB-15 | — | Current | Digital channels |

<a id="tbl-reference-coverage"></a>**Table 5.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-04 | Hand-over to a person | Business | SBB-02 | Current |
| ABB-14 | Register of uses | Business | SBB-14 | Current |
| ABB-06 | Approved texts | Data | SBB-05 | Current |
| ABB-07 | Search | Data | SBB-06 | Current |
| ABB-09 | Data product | Data | SBB-08 | Current |
| ABB-10 | Event stream | Data | SBB-09 | Current |
| ABB-01 | Channel | Application | SBB-01 | Current |
| ABB-02 | Service workplace | Application | SBB-02 | Current |
| ABB-03 | Workflow | Application | SBB-03 | Current |
| ABB-08 | Business interface | Application | SBB-07 | Current |
| ABB-15 | Website content | Application | SBB-15 | Current |
| ABB-05 | Model gateway | Technology | SBB-04 | Current |
| ABB-11 | Identity | Technology | SBB-10 | Current |
| ABB-12 | Prompt storage | Technology | SBB-11, SBB-12 | Current |
| ABB-13 | Evaluation | Technology | SBB-13 | Current |

**Who does what.** The platform team provides a tool, and only the use team knows what a good answer about a delivery is. Most misunderstandings in the first months arose at this border.

<a id="tbl-duties"></a>**Table 6.** Division of duties [5]

| Block | Platform provides | Use team contributes |
| :--- | :--- | :--- |
| Gateway | Approved models, limits, records | Choice for its task, budget |
| Prompt service | Storage, versions, comparison | Content and quality |
| Search | Index, rights | Choice of sources, tests of relevance |
| Evaluation | Tool, methods, reports | Cases, thresholds, judgement |
| Hand-over | Package format | Rules for when it happens |

If an answer is strange on a Sunday, the use team is called first, because nobody else knows what normal looks like [5].

<a id="sec-key_decisions"></a>

# Key Decisions

- **One gateway for all models.** Five ways to models with three contracts and 23 keys became one in six months, from January to June 2026. No use was interrupted [6].
- **The gateway contains no business logic.** It knows the use, the data class and the budget. It does not know what a refund is.
- **Several providers behind it.** The decision record of 26 June 2026 chooses a second one for six critical uses and a third one for sensitive data.
- **Facts come from the system that owns them.** Prices, stock and allergens are never taken from a model or a text.
- **Prompts are versioned beside their results.** The first solution was a folder in the code repository, and it could not compare two versions. Five teams had therefore built something of their own [2].

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 7.** Targets and state [2]

| Attribute | Target | State in July 2026 |
| :--- | :--- | :--- |
| Time from funding to a version in the test environment | 4 weeks | 4 weeks; 11 for the first two uses [1] |
| Added delay of the gateway | Under 50 ms | 38 ms [6] |
| Model calls outside the gateway | 0 | 0 known since 30 June |
| Way back after a change in the gateway | 10 minutes | 6 minutes in the last test |
| Reconstruction of one request from all records | Under an hour | 25 minutes |

The gateway is the most critical block. If a provider fails, it can switch. If it fails itself, it cannot switch to anything [7]. It runs in two zones of one cloud region, and every change of a common rule reaches 5% of the traffic first.

<a id="sec-variations_options"></a>

# Variations and Options

Teams do not begin with layers. They say "we want something like the order assistant". Each pattern therefore has a living example, and its template contains everything from the register entry to the first evaluation.

<a id="tbl-patterns"></a>**Table 8.** Four patterns [3]

| Pattern | Choose when | Living example | Attention |
| :--- | :--- | :--- | :--- |
| Embedded function | A result appears inside an existing screen | Call summaries | Supplier's model and data use |
| Grounded assistant | Answers must come from our sources | Order assistant | Quality of the sources, rights |
| Prediction service | A number leads to an action | Fresh-food forecast | Freshness, use of the result |
| Acting agent | A step is taken in a system | Returns with a limit | Authority, limit, approval |

<a id="sec-constraints"></a>

# Constraints

- **Data classes.** Class A holds data on applicants and employees, class B data on customers and class C the rest. The gateway refuses a combination of class and model that is not permitted [4].
- **Older systems.** The order system tolerates 200 requests a minute, and peak days would bring 900. Uses read from the order status service, which is fed by events [8].
- **People.** Two people run the platform. At night, the shared on-call service of the developer platform watches the gateway and nothing else.

<a id="sec-conformance"></a>

# Conformance

Ten questions, seven of them answered automatically [2]: does the use call models through the gateway, are its records complete, is every prompt linked to a test? For each block the result is "follows", "deviates with a reason" or "deviates without a reason". Only the third is a problem, and a conversation usually ends it [9].

There is no score, because a target of 100% would lead teams to hide their special cases.

<a id="sec-governance"></a>

# Governance

A deviation fits on one page: which block, why, what instead, until when. The enterprise AI architect answers within five days. Rules on security and data can be exempted only by the function that owns them. **If three teams deviate at the same place, the architecture changes** [9]. This version contains the first case, the prompt service.

The next larger review is on 29 January 2027. Existing uses have until 30 October 2026 to enter the four values for their connections.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 15.6: Worked Example — The Retailer's AI Reference Architecture*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch15-enterprise-ai-reference-architecture.qmd
2. DocForge enterprise AI governance examples (2026). *One access, second provider case: illustrative assumptions (cases/one-access-second-provider/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 15.1: Layers and Building Blocks*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch15-enterprise-ai-reference-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 15.4: Security and Identity Anchors*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch15-enterprise-ai-reference-architecture.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 15.2: Shared and Local Responsibilities*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch15-enterprise-ai-reference-architecture.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 16.6: Worked Example — Consolidating Five Model Accesses into One*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch16-shared-ai-platform-strategy.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 16.2: Model Access and Gateways*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch16-shared-ai-platform-strategy.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 15.3: Integration with the Enterprise Landscape*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch15-enterprise-ai-reference-architecture.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 15.5: Using and Governing the Reference Architecture*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch15-enterprise-ai-reference-architecture.qmd
