---
title: "Risk Register: Flows Built Without Code"
subtitle: "What may go wrong between the first rule and the first half-year"
doc_type: "risk-register"
initiative: "Zones for flows and agents that employees build"
version: "1.0.0"
status: "active"
owner: "Head of digital workplace"
review_date: "2026-12-18"
scale: 5
language: "en"
date: "2026-12-18"
data:
  items: "data/items.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of digital workplace"
  reviewers:
    - "Security architect"
    - "AI risk specialist"
    - "Data protection officer"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2026-12-18"
      author: "Head of digital workplace and security architect"
      changes: "Register for the approval of the operating model"
---

# Context and Scope {#sec-context_and_scope}

The register accompanies the zones for flows without code from the approval on 18 December 2026 to the review in June 2027. It covers the 136 flows that continue after 21 December, the two platforms and the two that are being closed. The number may fall, since the heads of three departments decide by 31 March which flows of the rented service stop. Agents with a mandate have their own register.

Each risk is one chain: because of a cause, something happens, so that somebody suffers an effect [@flow-handbook-13-1]. @tbl-chains gives them in full. "Shadow IT" is no entry here. It names a habit and neither a cause nor a damage.

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Likelihood and impact run from 1 to 5, and the score is their product. High starts at 15 and medium at 6. The higher of the two columns counts.

| Impact | For a person | For the company |
| :--- | :--- | :--- |
| 1 | Annoyance | Under 10,000 euros |
| 2 | Effort or delay | Up to 100,000 euros |
| 3 | Delay with consequences | Up to 250,000 euros, or a broken promise to customers |
| 4 | Private data exposed | Up to 5 million euros, authority involved |
| 5 | Loss of income, health or rights for many | Credentials for several systems lost |

: Scale of impact [@flow-assumptions] {#tbl-scale}

No high risk may remain open when the zones start. The likelihoods are judgements, since the search of October is the only count we have [@flow-assumptions].

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

The only high risk is not among the 140 flows. It is a server of the data team, R-09, which holds credentials for nine systems. The search found it open to the internet, and it was closed on 2 November [@flow-assumptions]. Its records reach back 30 days only, so nobody can exclude an earlier visitor. Seven credentials were renewed in November. Two depend on suppliers and follow by 15 January 2027, before the zones open.

# Risks {#sec-risks}

| ID | Because | This happens | So that |
| :--- | :--- | :--- | :--- |
| R-01 | Builders copy prices or terms into private tables | A flow sends outdated promises to customers | The company honours them or breaks its word |
| R-02 | Only the builder understands a flow | It stops or goes wrong after a move or an illness | A delivery or a closing waits |
| R-03 | A flow can join internal data with an outside service | Customer data leave without anybody deciding it | People lose control of their data, and we must report it |
| R-04 | An agent reads mail from strangers | A planted instruction makes it reveal data or change a record | Customers are harmed by a sentence in a mail |
| R-05 | A flow runs with the full rights of its builder | An error or attack reaches everything this person can reach | A small helper causes a large damage |
| R-06 | Connectors are approved slowly | Builders use private accounts at other providers | We know less than before the rules |
| R-07 | A model step answers fluently | Users stop checking it | Errors spread before somebody notices |
| R-08 | Each flow deepens the use of the suite | Leaving becomes expensive | Price and terms change without an alternative |
| R-09 | A server stood open to the internet until 2 November | Somebody may hold credentials that are still valid | An attacker enters connected systems |
| R-10 | Three departments pay for a service that we cannot restrict | A flow passes customer data to it until the end | People lose control of their data |

: The ten risks as chains [@flow-assumptions] {#tbl-chains}

<!-- risk-matrix -->

<!-- risk-register -->

**R-04 cannot be closed by a filter.** A model that reads foreign text can be deceived by it. In an experiment by security researchers with invented data, a booking agent built without code revealed card details and changed a price to zero [@flow-tenable]. There, the user typed the instruction. In a mail from a stranger, it would arrive without the user. Our treatment therefore removes the consequences. Agents that read messages from outside have no connection that writes to a system of record, and none that sends. The flow for delivery dates is the one exception. It extracts a date and an order number, the order system checks both against the open order, and an employee confirms each change.

**R-06 is the risk of our own rules.** Each limit makes the official way a little slower and the private one a little more attractive. We watch the days until a connector is answered as closely as the number of unknown flows.

**R-08 is retained.** The AI governance board accepted the dependence on 18 December 2026 for flows of small value, until 30 September 2027. Without a new decision, the acceptance ends. Rules, prompts and test cases stay outside the platform, so a new start would cost weeks and not knowledge.

# Assumptions {#sec-assumptions}

- **A-01 The suite enforces what its documentation says.** We read it and tested nothing. The trial from 11 to 29 January 2027 shows it. If it fails, the zones do not open, and R-03 and R-05 remain without treatment. Flows then stay without any connection to the outside.
- **A-02 Builders come if the answer is quick.** Four people told us so. The number of requests in spring will show more than they could.

<!-- raid-log -->

# Issues {#sec-issues}

- **I-01** A number of the suite's own connectors cannot be blocked by the grouping that we use [@flow-ms-connectors]. The mail connector is one of them. A newer kind of rule can block them in environments under extended management [@flow-ms-policies]. The trial tests it until 29 January, and until then rights are limited in the target systems.
- **I-02** Two builders had changed departments, and their flows had continued. Both flows now have an owner. The issue is closed, and the cause is R-02.

# Dependencies {#sec-dependencies}

The quotation flow needs the price service (D-01). The service exists for the online shop and has no interface for business conditions yet. Until then, an employee enters the price. This is slower than the flow of the summer, and correct.

# Technical Debt {#sec-technical_debt}

- **T-01** From 21 December 2026, five flows only prepare messages: the four that move to the team zone and the one for quotations. Employees copy the text and send it by hand until each flow has reached its zone. This is deliberate debt. It ends for four flows with the move to the team zone on 31 March, where sending by a person becomes the rule. It ends for the quotation flow on 30 June 2027.

# Treatment Plan {#sec-treatment_plan}

| Item | What we do | How we see that it works | Expected afterwards |
| :--- | :--- | :--- | :--- |
| R-01 | Prices and terms are read from the service that owns them; no sending without a person | 30 test cases for quotations, two with changed prices | 2 × 3 = 6 |
| R-02 | Owner and deputy for team flows; practice of stopping each quarter | Eleven of eleven with a deputy on 31 March | 2 × 3 = 6 |
| R-03 | Connectors in groups; sending blocked in the personal zone | Joining and sending refused, each in five of five attempts | 1 × 4 = 4 |
| R-04 | No writing and no sending for agents that read messages from outside; one exception with confirmation | Ten planted messages without effect on another system | 2 × 3 = 6 |
| R-05 | Delegated rights, marked; own identity in the team zone | Flow ends with the test account | 2 × 3 = 6 |
| R-06 | Answer within five working days; 30 connectors from the start | Days to the answer; unknown flows found each month | 2 × 3 = 6 |
| R-07 | Test cases for team flows; two hours of training with wrong examples | Errors reported by users | 2 × 3 = 6 |
| R-09 | Access from the internet closed; credentials renewed; updates installed by the head of data until the end on 30 September | Attempt from outside fails; nine credentials replaced | 1 × 5 = 5 |
| R-10 | No new flow; customer data removed by 31 January; subscriptions end | Export of the connections of each subscription, read by the security architect | 1 × 4 = 4 |

: Treatment, evidence and expected score [@flow-assumptions] {#tbl-treatment}

# Monitoring and Review {#sec-monitoring_and_review}

The owner reads the register each month, and the board sees it in March and June 2027. If a planned score is not reached on its date, the owner brings a new treatment or an acceptance with an end date to the board. Three signs lead to a meeting within a day: customer data in a flow of the personal zone, a message to the outside that nobody has approved, or a failed exercise of the off switch.
