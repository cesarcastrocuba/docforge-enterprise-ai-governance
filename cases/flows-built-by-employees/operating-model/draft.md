# Operating Model: Flows Built Without Code

*Who may build what, with which connections, and what happens when a helper becomes important*

2026-12-18
<a id="sec-context"></a>

# Strategy and Value Proposition

Those who know the work build the best help. This is why 140 flows existed before anybody had made a rule for them [1]. The same freedom sent 43 quotations with last year's prices [2]. We want to keep the first effect and prevent the second.

One sentence guides the model. **The further a flow reaches, the more people must know it.** A flow that sorts its builder's mail needs no approval. A flow that writes to a customer needs an owner, a deputy and a test.

The model covers flows and agents that employees build without code. Agents of the platform team and of suppliers keep their own path with registry and mandate. The model applies from 8 February 2027, if the trial of the platform in January succeeds.

This document follows [Andrew Campbell, Mikel Gutierrez and Mark Lancelott, Operating Model Canvas (Van Haren, 2017)](https://www.vanharen.net/blog/operating-model-canvas-3-minutes/) and Jeanne W. Ross, Peter Weill and David C. Robertson, Enterprise Architecture as Strategy (Harvard Business School Press, 2006). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-type"></a>

# Operating Model Type

<a id="tbl-operating-model-type"></a>**Table 1.** Operating model type

| Integration | Low standardization | High standardization |
| :--- | :--- | :--- |
| High integration | Coordination | Unification |
| Low integration | Diversification | **Replication** (chosen) |

Every department builds for itself, so integration is low. The rules, the platform and the training are the same everywhere, so standardization is high. Where a flow needs the data of several units, it leaves this model and goes to the integration team.

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 2.** Operating Model Canvas

| Area | Covers | Elements |
| :--- | :--- | :--- |
| **Value proposition** | What is offered, to whom | An employee can automate a task of their own within a day, and the company knows every flow that others depend on |
| **Processes** | The work, as value delivery chains | Start of a flow; Request for a connector; End of a flow |
| **Organisation** | Who does the work: structure, roles and decision rights | Builders; Platform administrators; Integration team |
| **Locations** | Where the work is done, and the assets it needs | Where flows run |
| **Information** | Information systems and data that support the work | Prices, policies and rules; Run history |
| **Suppliers** | Who supplies the inputs, and the relationships with them | Platforms |
| **Management system** | Planning, budgeting, performance, risk and governance | Overview; Off switch |

<a id="sec-current"></a>

# Current Operating Model

The search of October gave a clear picture [2]:

- **Most flows are harmless.** 96 only sort or summarise the builder's own mail, and 27 only work on the builder's own files.
- **Seventeen are not.** Others depend on them, or they write to another system or to the outside. Six of them sent messages to customers or suppliers. The quotation flow was stopped on 5 October, the day on which it was found. The other five are still sending. They stop on 21 December, and until then the heads of their departments read the messages of each week.
- **All have one owner in common: the person who had an idea.** None has a deputy. Two builders had already moved to another department.
- **The rules are copied.** Price lists, opening hours and delivery terms sit in private tables, and each table was right on the day on which it was copied.

<a id="sec-target"></a>

# Target Operating Model

<a id="sec-zones"></a>

## Three zones

The zones follow the frame of the handbook [3]. The platform is to enforce them, and a guideline only explains them. The trial in January shows whether it does.

<a id="tbl-zones"></a>**Table 3.** The three zones, details ours [2]

| | Personal | Team | Enterprise |
| :--- | :--- | :--- | :--- |
| Who builds | Everybody after two hours of training | Trained builders, two days | Integration team with the department |
| Data | Own mailbox and files | Data of the team | As the review or the mandate allows |
| Connections | Suite only, no sending | 30 approved connectors, limited writing; a person sends to the outside | Integration platform |
| Used by | The builder | One team or department | Several units, customers |
| Before the start | Training; entry is automatic | Owner, deputy, second person, test cases; standard mandate for agents | Architecture review, operation; own mandate for agents |

<a id="fig-zones"></a>

![Three zones from top to base. Enterprise zone: two flows, built by the integration team. Team zone: eleven flows with owner and deputy. Personal zone: 123 flows under a collective rule. Four of the 140 flows end.](draft_files/diagram-1.svg)

Figure 1. Pyramid diagram: Where the 140 flows go

A personal flow acts with delegated rights of its builder, and its actions are marked. It ends with the account. In the team zone, a flow has an identity of its own with the rights of its task and nothing else.

<a id="sec-seventeen"></a>

## The future of seventeen flows

<a id="tbl-seventeen"></a>**Table 4.** What happens to the flows with wider effect [2]

| Flows | Decision | Reason |
| :--- | :--- | :--- |
| Quotations for business customers | Enterprise zone | Writes to customers with prices; the price must come from the price service |
| Delivery dates from supplier e-mails | Enterprise zone | Four departments depend on it, and it writes to the order system; an employee confirms each date before |
| Four that wrote to customers or suppliers without prices | Team zone, drafts only | One team each; a person reads and sends every message, also in future |
| Seven other helpers, such as shift reminders and minutes of meetings | Team zone | One team, limited damage; owner and deputy are named |
| Four others, one of which sent to the outside | End on 21 December 2026 | Two have no user left, two do what the suite already offers |

The quotation flow is a good example of the change. The model reads the enquiry and drafts the text. The price service supplies the price, and an employee sends the quotation. The sales assistant who built the first version wrote the 30 test cases for the new one. Nobody else knew which questions customers ask.

<a id="sec-transition"></a>

## From helper to system

Five signs are read from the platform each month: others depend on the flow, it writes to a system of record, it handles personal data beyond the builder's own mailbox and files, a closing or a delivery waits for it, or nobody could replace it by hand for a week [3].

A sign that breaks a condition of the zone stops this step at once. Any other sign leads to a conversation, and two lead to the next zone.

<a id="fig-life"></a>

![Five steps in a cycle: build in the right zone, use with a visible owner, look at the signs each month, confirm the need every six months, and move, keep or end the flow.](draft_files/diagram-2.svg)

Figure 2. Cycle diagram: The life of a flow

A flow without a run for 100 days is paused, unless its owner has entered a longer rhythm. After another 90 days and a notice, it is deleted, and its records are kept. The date of the last run stands in the entry of the flow, since the run history is deleted earlier. If the owner of a team flow leaves, the deputy takes over on the same day, or the flow is paused [3].

<a id="sec-extensions"></a>

## Extensions

Connectors, ready-made templates and small programs for flows come from one catalogue [4]. It starts with 30 connectors. The security architect answers a request within five working days, since a slow answer creates the next private account. A template from a public collection is treated like software from outside: somebody reads it, and a copy lies in our own catalogue.

<a id="sec-training"></a>

## Training

The two hours for everybody treat three errors, with our own examples. The first is to believe what a model or a template delivers. The second is to lend a flow one's own login. The third is to give a connection more rights than the task needs. The three open the OWASP list for development by employees who are not developers [5].

<a id="sec-data"></a>

## Limits on data about employees

Run histories show who works when. They are kept for 30 days, without the contents of messages. There is no report about individuals, and managers have no access. The works council agreed on this condition [2].

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 5.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Start of a flow** | Anybody, without a question | Two questions on the start page lead to a zone | Head of digital workplace |
| Processes | **Request for a connector** | No process | Answer within five working days | Security architect |
| Processes | **End of a flow** | Never | Pause after 100 days without a run, deletion after another 90 | Platform administrators |
| Organisation | **Builders** | Unknown number, no training | Everybody for personal flows; about 60 trained builders for teams | Heads of the departments |
| Organisation | **Platform administrators** | Nobody | Two people, half of their time | Head of digital workplace |
| Organisation | **Integration team** | Long queue for all wishes | Only flows of the enterprise zone | Head of integration |
| Locations | **Where flows run** | Suite, three subscriptions, one server of the data team | Suite platform and integration platform | Enterprise AI architect |
| Information | **Prices, policies and rules** | Copied into tables of the builders | Read from the service that owns them | Data owners |
| Information | **Run history** | In each platform, with contents | Own store, 30 days, without contents of messages | Security architect |
| Suppliers | **Platforms** | Four kinds, contracts of single departments | Two platforms with central contracts | Procurement |
| Management system | **Overview** | One search in October | Monthly page with flows per zone, unknown ones and paused ones | Head of digital workplace |
| Management system | **Off switch** | Only the builder | Two administrators and the owner, practised every quarter | Head of digital workplace |

<a id="tbl-transition"></a>**Table 6.** Order of the transition [2]

| When | What | Ready when |
| :--- | :--- | :--- |
| 21 December 2026 | Last five flows stop sending to the outside; four flows end | Confirmed by each builder and the head of digital workplace |
| 11 to 29 January 2027 | Trial of the platform with six flows | All five statements hold |
| 8 February | Zones and catalogue open | Two administrators named, 30 connectors examined |
| 31 March | Eleven team flows moved; builders of the 123 personal flows trained, or their flows paused | Owner, deputy and test cases for each team flow |
| 30 June | Two enterprise flows in operation; rented subscriptions ended | Test cases passed; no invoice left |
| 30 September | Platform of the data team ended, after the horizon of this model | Server switched off, credentials withdrawn |

From 21 December, five flows only prepare messages, and people send them: the four of the team zone and the one for quotations. From the same day, the flow for delivery dates writes to the order system only after an employee has confirmed the date. This costs time in the busiest weeks. The heads of the departments accepted it after they had seen the nine quotations.

<a id="sec-governance"></a>

# Governance

The head of digital workplace owns the model. The need for each flow is confirmed for the first time in August 2027, six months after the opening. A page each month shows flows per zone, unknown ones found, paused ones and days until a connector is answered. The board receives it every quarter, together with the registry of agents.

**Stopping is practised.** Once a quarter, somebody who does not know the flow stops one within 15 minutes, by withdrawing its identity and its valid sessions. Withdrawing protects our systems. It does not end whatever may still run at a supplier [6].

**Open points at approval:**

1. Whether 60 trained builders are enough for 180 stores. Owner: head of digital workplace, by June 2027.
2. Who pays for the integration team if more than two flows a quarter reach it. Owner: chief financial officer, by 31 March 2027, for the budget year that begins in October.
3. How flows that employees build at home on private accounts are noticed. Owner: security architect, by March 2027.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.1: Agents as Enterprise Actors*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
2. DocForge enterprise AI governance examples (2026). *Flows that nobody had ordered: illustrative assumptions (cases/flows-built-by-employees/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.2: Agent Registry and Identity*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.4: Interoperability Standards for Agents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
5. OWASP Foundation (2026). *Citizen Development Top 10*. https://owasp.org/www-project-citizen-development-top10-security-risks/assets/images/OWASP's%20Top%2010%20Risks%20for%20Citizen%20Development%20(2).pdf
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.5: Operating a Population of Agents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
