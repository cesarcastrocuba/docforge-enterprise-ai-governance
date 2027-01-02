# Risk Register: Flows Built Without Code

*What may go wrong between the first rule and the first half-year*

2026-12-18
<a id="sec-context_and_scope"></a>

# Context and Scope

The register accompanies the zones for flows without code from the approval on 18 December 2026 to the review in June 2027. It covers the 136 flows that continue after 21 December, the two platforms and the two that are being closed. The number may fall, since the heads of three departments decide by 31 March which flows of the rented service stop. Agents with a mandate have their own register.

Each risk is one chain: because of a cause, something happens, so that somebody suffers an effect [1]. [Table 4](#tbl-chains) gives them in full. "Shadow IT" is no entry here. It names a habit and neither a cause nor a damage.

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Likelihood and impact run from 1 to 5, and the score is their product. High starts at 15 and medium at 6. The higher of the two columns counts.

<a id="tbl-scale"></a>**Table 1.** Scale of impact [2]

| Impact | For a person | For the company |
| :--- | :--- | :--- |
| 1 | Annoyance | Under 10,000 euros |
| 2 | Effort or delay | Up to 100,000 euros |
| 3 | Delay with consequences | Up to 250,000 euros, or a broken promise to customers |
| 4 | Private data exposed | Up to 5 million euros, authority involved |
| 5 | Loss of income, health or rights for many | Credentials for several systems lost |

No high risk may remain open when the zones start. The likelihoods are judgements, since the search of October is the only count we have [2].

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 2.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 4 | 6 | 0 | 10 |
| Assumption | 2 | 0 | 0 | 2 |
| Issue | 1 | 0 | 1 | 2 |
| Dependency | 0 | 1 | 0 | 1 |
| Technical debt | 1 | 0 | 0 | 1 |
| **Total** | **8** | **7** | **1** | **16** |

<a id="tbl-risk-summary-band"></a>**Table 3.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 1 | 0 | 1 |
| Medium | 5 | 5 | 0 | 10 |
| Low | 0 | 0 | 0 | 0 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **5** | **6** | **0** | **11** |

The only high risk is not among the 140 flows. It is a server of the data team, R-09, which holds credentials for nine systems. The search found it open to the internet, and it was closed on 2 November [2]. Its records reach back 30 days only, so nobody can exclude an earlier visitor. Seven credentials were renewed in November. Two depend on suppliers and follow by 15 January 2027, before the zones open.

<a id="sec-risks"></a>

# Risks

<a id="tbl-chains"></a>**Table 4.** The ten risks as chains [2]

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

<a id="tbl-risk-matrix"></a>**Table 5.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | R-01, R-02 | — | — |
| 3 | — | T-01 | R-06, R-07, R-08 | R-03, R-04, R-05, R-10 | R-09 |
| 2 | — | — | — | — | — |
| 1 | — | — | — | — | — |

<a id="tbl-risk-register"></a>**Table 6.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-09 | Keys that somebody may already have | 15 | High |
| R-01 | Old facts in a new message | 12 | Medium |
| R-02 | One person holds the key | 12 | Medium |
| R-03 | Data leave through a connection | 12 | Medium |
| R-04 | Message from outside gives orders | 12 | Medium |
| R-05 | Borrowed login | 12 | Medium |
| R-10 | Service without a limit | 12 | Medium |
| R-06 | Return to private accounts | 9 | Medium |
| R-07 | Wrong result believed | 9 | Medium |
| R-08 | Everything on one supplier | 9 | Medium |
| T-01 | Five flows send by hand | 6 | Medium |

<a id="tbl-risk-treatment"></a>**Table 7.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-09 | Avoid | Head of data | 2027-01-15 | In progress |
| R-01 | Reduce | Head of business customers | 2027-06-30 | In progress |
| R-02 | Reduce | Head of digital workplace | 2027-03-31 | In progress |
| R-03 | Reduce | Security architect | 2027-01-29 | In progress |
| R-04 | Reduce | Security architect | 2027-03-31 | Open |
| R-05 | Reduce | Platform administrators | 2027-03-31 | In progress |
| R-10 | Avoid | Head of digital workplace | 2027-06-30 | In progress |
| R-06 | Reduce | Security architect | 2027-06-30 | Open |
| R-07 | Reduce | Heads of the departments | 2027-06-30 | Open |
| R-08 | Retain | Enterprise AI architect | 2027-09-30 | Open |
| T-01 | Reduce | Heads of the departments | 2027-06-30 | Open |

**R-04 cannot be closed by a filter.** A model that reads foreign text can be deceived by it. In an experiment by security researchers with invented data, a booking agent built without code revealed card details and changed a price to zero [3]. There, the user typed the instruction. In a mail from a stranger, it would arrive without the user. Our treatment therefore removes the consequences. Agents that read messages from outside have no connection that writes to a system of record, and none that sends. The flow for delivery dates is the one exception. It extracts a date and an order number, the order system checks both against the open order, and an employee confirms each change.

**R-06 is the risk of our own rules.** Each limit makes the official way a little slower and the private one a little more attractive. We watch the days until a connector is answered as closely as the number of unknown flows.

**R-08 is retained.** The AI governance board accepted the dependence on 18 December 2026 for flows of small value, until 30 September 2027. Without a new decision, the acceptance ends. Rules, prompts and test cases stay outside the platform, so a new start would cost weeks and not knowledge.

<a id="sec-assumptions"></a>

# Assumptions

- **A-01 The suite enforces what its documentation says.** We read it and tested nothing. The trial from 11 to 29 January 2027 shows it. If it fails, the zones do not open, and R-03 and R-05 remain without treatment. Flows then stay without any connection to the outside.
- **A-02 Builders come if the answer is quick.** Four people told us so. The number of requests in spring will show more than they could.

<a id="tbl-raid-assumptions"></a>**Table 8.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | The suite enforces what its documentation says | Head of digital workplace | 2027-01-29 | Open |
| A-02 | Builders come if the answer is quick | Head of digital workplace | 2027-06-30 | Open |

<a id="tbl-raid-issues"></a>**Table 9.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | Some connectors of the suite cannot be blocked | Security architect | 2027-01-29 | Open |
| I-02 | Two builders had already moved | Head of digital workplace | 2026-12-11 | Closed |

<a id="tbl-raid-dependencies"></a>**Table 10.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Price service with an interface for quotations | Head of integration | 2027-05-31 | In progress |

<a id="sec-issues"></a>

# Issues

- **I-01** A number of the suite's own connectors cannot be blocked by the grouping that we use [4]. The mail connector is one of them. A newer kind of rule can block them in environments under extended management [5]. The trial tests it until 29 January, and until then rights are limited in the target systems.
- **I-02** Two builders had changed departments, and their flows had continued. Both flows now have an owner. The issue is closed, and the cause is R-02.

<a id="sec-dependencies"></a>

# Dependencies

The quotation flow needs the price service (D-01). The service exists for the online shop and has no interface for business conditions yet. Until then, an employee enters the price. This is slower than the flow of the summer, and correct.

<a id="sec-technical_debt"></a>

# Technical Debt

- **T-01** From 21 December 2026, five flows only prepare messages: the four that move to the team zone and the one for quotations. Employees copy the text and send it by hand until each flow has reached its zone. This is deliberate debt. It ends for four flows with the move to the team zone on 31 March, where sending by a person becomes the rule. It ends for the quotation flow on 30 June 2027.

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 11.** Treatment, evidence and expected score [2]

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

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The owner reads the register each month, and the board sees it in March and June 2027. If a planned score is not reached on its date, the owner brings a new treatment or an acceptance with an end date to the board. Three signs lead to a meeting within a day: customer data in a flow of the personal zone, a message to the outside that nobody has approved, or a failed exercise of the off switch.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.1: Sources of AI Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
2. DocForge enterprise AI governance examples (2026). *Flows that nobody had ordered: illustrative assumptions (cases/flows-built-by-employees/assumptions.yaml)*.
3. Tenable (2025). *Microsoft Copilot Studio Security Risk: How Simple Prompt Injection Leaked Credit Cards and Booked a $0 Trip*. https://www.tenable.com/blog/microsoft-copilot-studio-security-risk-how-simple-prompt-injection-leaked-sensitive-data
4. Microsoft Learn (2026). *Connector classification (Power Platform documentation, read December 2026)*. https://learn.microsoft.com/en-us/power-platform/admin/dlp-connector-classification
5. Microsoft Learn (2026). *Advanced connector policies (Power Platform documentation, read December 2026)*. https://learn.microsoft.com/en-us/power-platform/admin/advanced-connector-policies
