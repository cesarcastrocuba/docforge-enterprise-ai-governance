---
title: "Reference Architecture: AI on Four Existing Platforms"
subtitle: "Fifteen blocks, six of them new, and a value on every line"
doc_type: "reference-arch"
name: "Quillmere AI Reference Architecture"
domain: ["business", "application", "data", "technology"]
version: "1.1.0"
status: "approved"
owner: "Enterprise AI architect"
review_date: "2027-01-29"
language: "en"
date: "2026-07-31"
diagram_style: classic
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Enterprise AI architect"
  reviewers:
    - "AI platform team"
    - "Data platform team"
    - "Integration platform team"
    - "Three use teams as co-authors"
  approvers:
    - "Architecture board"
  history:
    - version: "1.0.0"
      date: "2026-01-16"
      author: "Enterprise AI architect"
      changes: "Fifteen blocks and four patterns after eight weeks of work"
    - version: "1.1.0"
      date: "2026-07-31"
      author: "Enterprise AI architect"
      changes: "Four values on every connection after the order proposals in pilot stores ordered too much; prompt service added after five deviations"
---

# Purpose and Scope {#sec-purpose_scope}

This architecture answers one question for a team with a funded AI use: **what is already there, and what must we build ourselves?** It covers all uses of the elevated and high-risk tiers that we build or commission. Purchased products with AI inside follow it at two points only, the register and the records.

It is a thin fifth platform on four existing ones: developer platform, data platform, integration platform and store edge [@prov-handbook-15-6]. We did not create a department for it.

<!-- standards -->

# Problem and Context {#sec-problem_context}

Twelve funded uses were waiting in three waves. The first two had begun on their own, and after four months they reached models in two different ways [@prov-handbook-15-6]. With twelve, we would have had twelve answers to the same questions: which model is allowed, where the prompt lives and who sees the record.

| Option | Advantage | Decision |
| :--- | :--- | :--- |
| Complete AI suite of the cloud provider | Fast and integrated | Rejected: a second search and a second identity beside our own; 520,000 euros a year |
| Each use decides, unify later | No waiting | Rejected: two uses had already diverged |
| Thin platform on what exists | Reuse, clear owners | **Chosen:** 310,000 euros a year with two people |

: Starting points compared in December 2025 [@prov-handbook-15-6] {#tbl-options}

**Use it** for assistants that answer from our sources, for predictions that lead to an action and for agents. **Do not use it** for a trial with invented data that ends within six weeks. Such a trial needs a register entry and nothing else [@prov-assumptions].

# Principles Applied {#sec-principles_applied}

- **Existing before new.** A block is created only if none of the four platforms can carry it.
- **Two uses or none.** The first draft had 34 blocks. Twenty-one were needed by one use or by none; they were removed or moved to the pattern concerned. Two that seven uses needed were missing: approved texts and the hand-over to a person [@prov-handbook-15-1].
- **The use never has more rights than the person.** Identity travels through all layers [@prov-handbook-15-4].
- **Content from outside cannot act.** A use that reads e-mails or web pages starts no consequential action without a confirmation [@prov-handbook-15-4].
- **Every connection states its values.** New in this version, after the order proposals in June.

# Architecture Overview {#sec-architecture_overview}

@fig-overview shows a use in the middle of the blocks that it needs. The use belongs to its team. Everything around it exists once.

```diagram
type: c4-container
id: fig-overview
orientation: portrait
title: "One AI use and the shared blocks"
alt: "A customer or employee works in a channel or the service system, which calls the AI use. The use takes facts from business interfaces and an event stream, passages from search over approved texts and data products, and answers from the model gateway, which calls the model providers. The gateway checks the prompt version in the prompt service, where the evaluation stores its test results."
legend: auto
boundaries:
  - {id: shared, label: "Shared blocks", contains: [search, facts, events, gateway, prompts, eval]}
elements:
  - {id: person, kind: person, label: "Customer or employee", description: "Known by identity", at: [0, 0]}
  - {id: channel, kind: container, label: "Channel", technology: "App, website, service system", description: "Shows result and hand-over", at: [1, 0]}
  - {id: use, kind: container, label: "AI use", technology: "Own code of the team", description: "Logic, rules, thresholds", at: [2, 0]}
  - {id: search, kind: container, label: "Search", technology: "Data platform", description: "Approved texts, data products", at: [0, 1]}
  - {id: facts, kind: container, label: "Business interfaces", technology: "Integration platform", description: "Facts, actions", at: [1, 1]}
  - {id: events, kind: container, label: "Event stream", technology: "Integration platform", description: "Changes as they happen", at: [2, 1]}
  - {id: gateway, kind: container, label: "Model gateway", technology: "Developer platform", description: "Access, limits, records", at: [3, 1]}
  - {id: eval, kind: container, label: "Evaluation", technology: "Service", description: "Tests, samples", at: [2, 2]}
  - {id: prompts, kind: database, label: "Prompt service", technology: "Service", description: "Versions, results", at: [3, 2]}
  - {id: models, kind: system, external: true, label: "Model providers", description: "Approved models", at: [4, 1]}
relations:
  - {from: person, to: channel, label: "Asks"}
  - {from: channel, to: use, label: "Sends question and case", technology: HTTPS}
  - {from: use, to: search, label: "V3, V4 Finds", technology: HTTPS}
  - {from: use, to: facts, label: "V1 Reads", technology: HTTPS}
  - {from: events, to: use, label: "V2 Informs", technology: Events}
  - {from: use, to: gateway, label: "V5 Asks", technology: HTTPS}
  - {from: gateway, to: prompts, label: "Checks version", technology: HTTPS}
  - {from: eval, to: prompts, label: "Stores test results", technology: HTTPS}
  - {from: gateway, to: models, label: "Forwards prompt", technology: HTTPS}
```

The numbers V1 to V5 lead to the values in @tbl-values. The picture leaves out identity and the register, which touch everything, and the blocks inside the channel, such as workflow and hand-over.

## Four values on every connection {#sec-values}

The first version described the boxes on 40 pages and the arrows in no sentence [@prov-handbook-15-6]. In June, the order proposals for 24 pilot stores read stock from the data product, exactly as this architecture recommended. The stock was 14 hours old on average. The proposals at five in the morning did not see the deliveries of the evening, and ordered them again. Goods worth 38,000 euros could not be sold in time [@prov-handbook-15-6].

The age stood in the data catalogue, and the picture showed a simple arrow.

| Connection | Freshness | Response time | Availability | What is missing |
| :--- | :--- | :--- | :--- | :--- |
| V1 Order interface | Seconds | 0.2 s | 99.9% | Marketplace orders of partners |
| V2 Stock events | Under 5 minutes | Continuous | 99.9% | Goods on open shelves |
| V3 Stock data product | 14 hours on average | 2 s | 99.5% | Deliveries of the last evening |
| V4 Search over approved texts | 4 hours after a change | 0.4 s | 99.9% | Oral exceptions |
| V5 Model gateway | Not applicable | 38 ms added | 99.9% as target | Judgement whether an answer is right |

: Values of the most used connections [@prov-assumptions] {#tbl-values}

A team writes its own needs beside these values before it builds. If a need is stricter than the value, the template stops. In the first two weeks, this happened once: the substitution suggestions wanted to use the stock data product as well.

# Architecture Building Blocks {#sec-architecture_building_blocks}

Fifteen blocks fit on one page. Nine existed and received a connection for AI. Six are new: hand-over, gateway, approved texts, prompt storage, evaluation and register [@prov-handbook-15-6].

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

<!-- reference-sbbs -->

<!-- reference-coverage -->

**Who does what.** The platform team provides a tool, and only the use team knows what a good answer about a delivery is. Most misunderstandings in the first months arose at this border.

| Block | Platform provides | Use team contributes |
| :--- | :--- | :--- |
| Gateway | Approved models, limits, records | Choice for its task, budget |
| Prompt service | Storage, versions, comparison | Content and quality |
| Search | Index, rights | Choice of sources, tests of relevance |
| Evaluation | Tool, methods, reports | Cases, thresholds, judgement |
| Hand-over | Package format | Rules for when it happens |

: Division of duties [@prov-handbook-15-2] {#tbl-duties}

If an answer is strange on a Sunday, the use team is called first, because nobody else knows what normal looks like [@prov-handbook-15-2].

# Key Decisions {#sec-key_decisions}

- **One gateway for all models.** Five ways to models with three contracts and 23 keys became one in six months, from January to June 2026. No use was interrupted [@prov-handbook-16-6].
- **The gateway contains no business logic.** It knows the use, the data class and the budget. It does not know what a refund is.
- **Several providers behind it.** The decision record of 26 June 2026 chooses a second one for six critical uses and a third one for sensitive data.
- **Facts come from the system that owns them.** Prices, stock and allergens are never taken from a model or a text.
- **Prompts are versioned beside their results.** The first solution was a folder in the code repository, and it could not compare two versions. Five teams had therefore built something of their own [@prov-assumptions].

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | State in July 2026 |
| :--- | :--- | :--- |
| Time from funding to a version in the test environment | 4 weeks | 4 weeks; 11 for the first two uses [@prov-handbook-15-6] |
| Added delay of the gateway | Under 50 ms | 38 ms [@prov-handbook-16-6] |
| Model calls outside the gateway | 0 | 0 known since 30 June |
| Way back after a change in the gateway | 10 minutes | 6 minutes in the last test |
| Reconstruction of one request from all records | Under an hour | 25 minutes |

: Targets and state [@prov-assumptions] {#tbl-quality}

The gateway is the most critical block. If a provider fails, it can switch. If it fails itself, it cannot switch to anything [@prov-handbook-16-2]. It runs in two zones of one cloud region, and every change of a common rule reaches 5% of the traffic first.

# Variations and Options {#sec-variations_options}

Teams do not begin with layers. They say "we want something like the order assistant". Each pattern therefore has a living example, and its template contains everything from the register entry to the first evaluation.

| Pattern | Choose when | Living example | Attention |
| :--- | :--- | :--- | :--- |
| Embedded function | A result appears inside an existing screen | Call summaries | Supplier's model and data use |
| Grounded assistant | Answers must come from our sources | Order assistant | Quality of the sources, rights |
| Prediction service | A number leads to an action | Fresh-food forecast | Freshness, use of the result |
| Acting agent | A step is taken in a system | Returns with a limit | Authority, limit, approval |

: Four patterns [@prov-handbook-15-1] {#tbl-patterns}

# Constraints {#sec-constraints}

- **Data classes.** Class A holds data on applicants and employees, class B data on customers and class C the rest. The gateway refuses a combination of class and model that is not permitted [@prov-handbook-15-4].
- **Older systems.** The order system tolerates 200 requests a minute, and peak days would bring 900. Uses read from the order status service, which is fed by events [@prov-handbook-15-3].
- **People.** Two people run the platform. At night, the shared on-call service of the developer platform watches the gateway and nothing else.

# Conformance {#sec-conformance}

Ten questions, seven of them answered automatically [@prov-assumptions]: does the use call models through the gateway, are its records complete, is every prompt linked to a test? For each block the result is "follows", "deviates with a reason" or "deviates without a reason". Only the third is a problem, and a conversation usually ends it [@prov-handbook-15-5].

There is no score, because a target of 100% would lead teams to hide their special cases.

# Governance {#sec-governance}

A deviation fits on one page: which block, why, what instead, until when. The enterprise AI architect answers within five days. Rules on security and data can be exempted only by the function that owns them. **If three teams deviate at the same place, the architecture changes** [@prov-handbook-15-5]. This version contains the first case, the prompt service.

The next larger review is on 29 January 2027. Existing uses have until 30 October 2026 to enter the four values for their connections.
