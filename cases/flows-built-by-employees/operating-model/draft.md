---
title: "Operating Model: Flows Built Without Code"
doc_type: "operating-model"
subtitle: "Who may build what, with which connections, and what happens when a helper becomes important"
organization: "Quillmere Retail Group, digital workplace"
value_proposition: "An employee can automate a task of their own within a day, and the company knows every flow that others depend on"
horizon: "June 2027"
operating_model: "replication"
version: "1.0.0"
status: "Approved"
owner: "Head of digital workplace"
language: "en"
date: "2026-12-18"
diagram_style: classic
data:
  elements: "data/elements.yaml"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of digital workplace"
  reviewers:
    - "Enterprise AI architect"
    - "Security architect"
    - "Works council"
    - "Four builders from the departments"
  approvers:
    - "AI governance board"
  history:
    - version: "0.9.0"
      date: "2026-12-04"
      author: "Head of digital workplace"
      changes: "Draft discussed with builders; approval for personal flows removed at their request"
    - version: "1.0.0"
      date: "2026-12-18"
      author: "Head of digital workplace"
      changes: "Deputies, limits on run histories and the future of the 17 flows added; approved"
---

# Strategy and Value Proposition {#sec-context}

Those who know the work build the best help. This is why 140 flows existed before anybody had made a rule for them [@flow-handbook-19-1]. The same freedom sent 43 quotations with last year's prices [@flow-assumptions]. We want to keep the first effect and prevent the second.

One sentence guides the model. **The further a flow reaches, the more people must know it.** A flow that sorts its builder's mail needs no approval. A flow that writes to a customer needs an owner, a deputy and a test.

The model covers flows and agents that employees build without code. Agents of the platform team and of suppliers keep their own path with registry and mandate. The model applies from 8 February 2027, if the trial of the platform in January succeeds.

<!-- standards -->

# Operating Model Type {#sec-type}

<!-- operating-model-type -->

Every department builds for itself, so integration is low. The rules, the platform and the training are the same everywhere, so standardization is high. Where a flow needs the data of several units, it leaves this model and goes to the integration team.

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

The search of October gave a clear picture [@flow-assumptions]:

- **Most flows are harmless.** 96 only sort or summarise the builder's own mail, and 27 only work on the builder's own files.
- **Seventeen are not.** Others depend on them, or they write to another system or to the outside. Six of them sent messages to customers or suppliers. The quotation flow was stopped on 5 October, the day on which it was found. The other five are still sending. They stop on 21 December, and until then the heads of their departments read the messages of each week.
- **All have one owner in common: the person who had an idea.** None has a deputy. Two builders had already moved to another department.
- **The rules are copied.** Price lists, opening hours and delivery terms sit in private tables, and each table was right on the day on which it was copied.

# Target Operating Model {#sec-target}

## Three zones {#sec-zones}

The zones follow the frame of the handbook [@flow-handbook-19-2]. The platform is to enforce them, and a guideline only explains them. The trial in January shows whether it does.

| | Personal | Team | Enterprise |
| :--- | :--- | :--- | :--- |
| Who builds | Everybody after two hours of training | Trained builders, two days | Integration team with the department |
| Data | Own mailbox and files | Data of the team | As the review or the mandate allows |
| Connections | Suite only, no sending | 30 approved connectors, limited writing; a person sends to the outside | Integration platform |
| Used by | The builder | One team or department | Several units, customers |
| Before the start | Training; entry is automatic | Owner, deputy, second person, test cases; standard mandate for agents | Architecture review, operation; own mandate for agents |

: The three zones, details ours [@flow-assumptions] {#tbl-zones}

```diagram
type: pyramid
id: fig-zones
title: "Where the 140 flows go"
alt: "Three zones from top to base. Enterprise zone: two flows, built by the integration team. Team zone: eleven flows with owner and deputy. Personal zone: 123 flows under a collective rule. Four of the 140 flows end."
items:
  - {label: "Enterprise: 2 flows", text: "Integration team, review, operation"}
  - {label: "Team: 11 flows", text: "Owner, deputy, second person, test cases"}
  - {label: "Personal: 123 flows", text: "Collective rule, automatic entry, no sending"}
```

A personal flow acts with delegated rights of its builder, and its actions are marked. It ends with the account. In the team zone, a flow has an identity of its own with the rights of its task and nothing else.

## The future of seventeen flows {#sec-seventeen}

| Flows | Decision | Reason |
| :--- | :--- | :--- |
| Quotations for business customers | Enterprise zone | Writes to customers with prices; the price must come from the price service |
| Delivery dates from supplier e-mails | Enterprise zone | Four departments depend on it, and it writes to the order system; an employee confirms each date before |
| Four that wrote to customers or suppliers without prices | Team zone, drafts only | One team each; a person reads and sends every message, also in future |
| Seven other helpers, such as shift reminders and minutes of meetings | Team zone | One team, limited damage; owner and deputy are named |
| Four others, one of which sent to the outside | End on 21 December 2026 | Two have no user left, two do what the suite already offers |

: What happens to the flows with wider effect [@flow-assumptions] {#tbl-seventeen}

The quotation flow is a good example of the change. The model reads the enquiry and drafts the text. The price service supplies the price, and an employee sends the quotation. The sales assistant who built the first version wrote the 30 test cases for the new one. Nobody else knew which questions customers ask.

## From helper to system {#sec-transition}

Five signs are read from the platform each month: others depend on the flow, it writes to a system of record, it handles personal data beyond the builder's own mailbox and files, a closing or a delivery waits for it, or nobody could replace it by hand for a week [@flow-handbook-19-2].

A sign that breaks a condition of the zone stops this step at once. Any other sign leads to a conversation, and two lead to the next zone.

```diagram
type: cycle
id: fig-life
title: "The life of a flow"
alt: "Five steps in a cycle: build in the right zone, use with a visible owner, look at the signs each month, confirm the need every six months, and move, keep or end the flow."
items:
  - {label: "Build", text: "In the zone that fits its reach"}
  - {label: "Use", text: "With owner and entry"}
  - {label: "Look", text: "At five signs, every month"}
  - {label: "Confirm", text: "The need, every six months"}
  - {label: "Decide", text: "Keep, move or end"}
```

A flow without a run for 100 days is paused, unless its owner has entered a longer rhythm. After another 90 days and a notice, it is deleted, and its records are kept. The date of the last run stands in the entry of the flow, since the run history is deleted earlier. If the owner of a team flow leaves, the deputy takes over on the same day, or the flow is paused [@flow-handbook-19-2].

## Extensions {#sec-extensions}

Connectors, ready-made templates and small programs for flows come from one catalogue [@flow-handbook-19-4]. It starts with 30 connectors. The security architect answers a request within five working days, since a slow answer creates the next private account. A template from a public collection is treated like software from outside: somebody reads it, and a copy lies in our own catalogue.

## Training {#sec-training}

The two hours for everybody treat three errors, with our own examples. The first is to believe what a model or a template delivers. The second is to lend a flow one's own login. The third is to give a connection more rights than the task needs. The three open the OWASP list for development by employees who are not developers [@flow-owasp].

## Limits on data about employees {#sec-data}

Run histories show who works when. They are kept for 30 days, without the contents of messages. There is no report about individuals, and managers have no access. The works council agreed on this condition [@flow-assumptions].

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

| When | What | Ready when |
| :--- | :--- | :--- |
| 21 December 2026 | Last five flows stop sending to the outside; four flows end | Confirmed by each builder and the head of digital workplace |
| 11 to 29 January 2027 | Trial of the platform with six flows | All five statements hold |
| 8 February | Zones and catalogue open | Two administrators named, 30 connectors examined |
| 31 March | Eleven team flows moved; builders of the 123 personal flows trained, or their flows paused | Owner, deputy and test cases for each team flow |
| 30 June | Two enterprise flows in operation; rented subscriptions ended | Test cases passed; no invoice left |
| 30 September | Platform of the data team ended, after the horizon of this model | Server switched off, credentials withdrawn |

: Order of the transition [@flow-assumptions] {#tbl-transition}

From 21 December, five flows only prepare messages, and people send them: the four of the team zone and the one for quotations. From the same day, the flow for delivery dates writes to the order system only after an employee has confirmed the date. This costs time in the busiest weeks. The heads of the departments accepted it after they had seen the nine quotations.

# Governance {#sec-governance}

The head of digital workplace owns the model. The need for each flow is confirmed for the first time in August 2027, six months after the opening. A page each month shows flows per zone, unknown ones found, paused ones and days until a connector is answered. The board receives it every quarter, together with the registry of agents.

**Stopping is practised.** Once a quarter, somebody who does not know the flow stops one within 15 minutes, by withdrawing its identity and its valid sessions. Withdrawing protects our systems. It does not end whatever may still run at a supplier [@flow-handbook-19-5].

**Open points at approval:**

1. Whether 60 trained builders are enough for 180 stores. Owner: head of digital workplace, by June 2027.
2. Who pays for the integration team if more than two flows a quarter reach it. Owner: chief financial officer, by 31 March 2027, for the budget year that begins in October.
3. How flows that employees build at home on private accounts are noticed. Owner: security architect, by March 2027.
