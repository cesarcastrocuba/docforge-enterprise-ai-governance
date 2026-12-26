# Technology Evaluation: Where Flows Without Code May Run

*Four kinds of platform, two purposes, and nothing bought in a hurry*

2026-12-11
<a id="sec-context_and_question"></a>

# Context and Question

In October we found 140 agents and flows that employees had built themselves. One of them had sent quotations with last year's prices [1]. The search also showed where they run. Most are in the office suite. Some departments pay for a separate automation service, the data team has set up a platform of its own, and the integration team would like everything to go through its queue [2].

The question is not which product is best. It is: *on which kind of platform may employees build, and where do the critical flows run?* The AI governance board decides. The handbook recommends one or two platforms for general use, and further ones only with a reason and an end date [3].

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

The products are examples of their kind. Others could stand in the same row.

<a id="tbl-options"></a>**Table 1.** Four kinds of platform with examples

| Option | What it is | For example |
| :--- | :--- | :--- |
| Suite platform | Part of the office suite that all employees have | Microsoft Power Automate and Copilot Studio |
| Rented automation service | Subscription to connect many online services | Zapier |
| Platform we operate | Workflow software on our own servers | n8n |
| Integration platform of IT | Professional tool of the integration team | Boomi, MuleSoft |

**A fifth option was excluded before the scoring: blocking everything.** The builders had asked for help first and had received a date in the following year [2]. Without an offer, they would use private accounts, and we would know less than today.

<a id="sec-basis"></a>

## What this evaluation rests on

We read the public documentation of the examples in November and December 2026. **We did not test the products**, and we did not ask for offers. The scores rate a kind of platform in our situation: suite already licensed, small integration team, no team that operates software around the clock [2]. Another company would score differently.

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

Three conditions come before the score. A platform that misses one is not used for company data. Conditions, weights and anchors were agreed on 13 November 2026, before we read the documentation.

1. Connections can be restricted centrally, for everybody.
2. Login runs through our identity system, so that a flow ends with the account.
3. The history of runs can be exported to our own store.

<a id="tbl-anchors"></a>**Table 2.** Criteria, weights and anchors [2]

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Limits enforced centrally | 30% | By guideline only | Connections restricted | Connections, data and rights per environment |
| Suited to builders | 25% | Needs a developer | After two days of training | After two hours |
| Cost in two years | 15% | New large contract | Moderate contract | Already paid |
| Ease of leaving | 15% | Everything is rebuilt | Interfaces and rules can be kept | Flows can be exported and run elsewhere |
| Effort to operate | 15% | Our team on call at all hours | Shared with the supplier | None for us |

<a id="sec-documentation"></a>

# What the Documentation Says

**Suite platform.** In our example, administrators sort connectors into three groups: business, non-business and blocked. Connectors of different groups cannot exchange data in one flow. A number of the supplier's own connectors, the mail connector among them, cannot be blocked in this way [4]. A newer kind of rule can block these connectors too, or single actions of them such as sending, but only in environments under the supplier's extended management. It does not cover connectors that a customer has built [5]. For those, the older groups remain. The supplier recommends three zones, from personal agents with few connectors to professional ones [6]. That resembles the frame of our handbook [7].

**Rented automation service.** In our example, administrators can keep a list of permitted applications and block single actions. This is only part of the highest plan [8]. The subscriptions that three departments pay by card are not on it [2], so they miss the first condition.

**Platform we operate.** Our example can run on our own servers [9]. The data stay with us, and so does the duty to update. In 2026, a critical vulnerability in this software was added to the catalogue of exploited weaknesses of the US authority CISA [10]. This says little about its quality compared with others, since every such platform is an attractive target. It says a lot about the operation: somebody must install the correction within days. We have nobody for it.

**Integration platform.** Both examples are made for professional integration, and both now offer a registry that also takes in agents from other suppliers. Boomi documents that agents of one other supplier can be switched off from there [11]. MuleSoft documents an inventory of agents, tools and models across suppliers [12]. This matters for the enterprise zone. For somebody who wants to sort invoices, it is the wrong tool.

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

First the conditions. "Documented" means that the public documentation says so, and nothing more.

<a id="tbl-conditions"></a>**Table 3.** The three conditions for each kind of platform [2]

| Condition | Suite | Rented | Operated | Integration |
| :--- | :--- | :--- | :--- | :--- |
| Connections restricted | Documented, with the newer rules | Not met by our subscriptions | To be built by us | Documented |
| Login ends the flow | Open; trial in January | Not met by our subscriptions | To be built by us | In place today |
| Run history exported | Open; trial in January | Not examined further | Possible, our own data | In place today |

The suite platform is recommended although two conditions are still open. This is why the trial decides. The rented service was scored although our subscriptions miss a condition. The board wanted to see what a larger contract would bring.

| Criterion | Group | Weight | Suite platform | Rented automation service | Platform we operate | Integration platform of IT |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Limits enforced centrally | Security | 30% | 4 | 3 | 3 | 5 |
| Suited to builders without code | Usability | 25% | 5 | 5 | 3 | 1 |
| Cost in the first two years | Cost | 15% | 4 | 3 | 4 | 2 |
| Ease of leaving | Portability | 15% | 2 | 2 | 4 | 3 |
| Effort to operate | Maintainability | 15% | 4 | 5 | 1 | 3 |
| **Weighted Total** |  |  | **3.95** | 3.65 | 3.00 | 2.95 |
| **Rank** |  |  | **1** | 2 | 3 | 4 |

<a id="tbl-rationale"></a>**Table 5.** Why each kind scored as it did [2]

| Criterion | Suite platform | Rented service | Operated by us | Integration platform |
| :--- | :--- | :--- | :--- | :--- |
| Limits | 4: groups and environments; the supplier's own connectors only with newer rules | 3: list of applications in the highest plan | 3: possible, and we must build it | 5: made for it |
| Builders | 5: known interface | 5: made for beginners | 3: technical terms | 1: developers only |
| Cost | 4: mostly licensed | 3: price grows with use | 4: small licence, own servers | 2: more licences |
| Leaving | 2: flows tied to the suite | 2: flows tied to the service | 4: flows as files, own data | 3: interfaces remain |
| Operation | 4: supplier operates | 5: nothing to do | 1: our duty at all hours | 3: existing team, no reserve |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

<a id="tbl-sensitivity"></a>**Table 6.** Totals under other weightings

| Weighting | Suite | Rented | Operated | Integration |
| :--- | ---: | ---: | ---: | ---: |
| As agreed | **3.95** | 3.65 | 3.00 | 2.95 |
| All criteria equal | **3.80** | 3.60 | 3.00 | 2.80 |
| Limits at 50% | **3.96** | 3.46 | 3.00 | 3.54 |
| Ease of leaving at 40% | **3.38** | 3.16 | 3.29 | 2.96 |
| Effort to operate at 40% | 3.96 | **4.05** | 2.41 | 2.96 |

If the effort to operate weighed more than about a third, the rented service would win. It would first have to meet the first condition, in its highest plan. At 40% for ease of leaving, the platform we operate comes close, and above about 42% it would win. It would still need a team for operation, which we do not have. We note this for the day on which such a team exists.

The matrix hides one thing: the integration platform has the best score for limits and the worst for builders. It is not a bad option. It answers a different question.

<a id="sec-recommendation"></a>

# Recommendation

Use **two platforms for two purposes**. Employees build on the **suite platform**, in the personal and the team zone. Flows that write to customers with prices, or that change records for several units, run on the **integration platform**, built by the integration team with the department.

Both platforms are already licensed, and the two flows planned for the enterprise zone fit into the existing licences [2]. Whatever goes beyond them waits for the budget year that begins in October 2027.

<a id="fig-route"></a>

![An employee describes the idea. The platform team asks whether it uses only the builder's own data and sends nothing. If yes, the employee builds it at once in the personal zone. If not, the platform team asks whether it serves several units or sends prices to customers. If not, a trained builder creates it in the team zone. If yes, the integration team builds it in the enterprise zone.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: Where a new flow goes

The other two kinds end in an orderly way. The three subscriptions to the rented service run out by 30 June 2027. Until then, no new flow is built there, and customer data are removed by 31 January. The heads of the three departments decide by 31 March for each flow whether it moves or stops. The search found the platform of the data team open to the internet, and it was closed to it on 2 November 2026. It receives no data from outside its own unit and ends on 30 September 2027. Until then, the head of data is responsible for installing updates. If the data team can show an owner for updates before then, the board looks at it again.

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 7.** Risks of the recommended solution

| Risk | Mitigation | Owner |
| :--- | :--- | :--- |
| Dependence on the suite grows with each flow | Rules, prompts and test cases are kept outside the platform; business rules stay in their services | Enterprise AI architect |
| The older groups cannot block some of the supplier's connectors, and the newer rules do not cover connectors built by employees | Newer rules for the first, older groups for the second; limited rights in the target systems | Security architect |
| The integration team becomes a queue again | Two flows at the start; the number waiting is reported to the board | Head of integration |
| Documentation promises more than the product does | Trial before the zones open | Head of digital workplace |

<a id="sec-decision"></a>

# Decision and Next Steps

The AI governance board approved the recommendation on 11 December 2026, **on condition that a trial confirms it**. From 11 to 29 January 2027, six real flows are rebuilt on the suite platform. It passes if all five statements hold [2]:

1. A flow that joins customer data with an outside connector is refused, in five of five attempts.
2. A flow ends when the test account of its builder is closed.
3. An administrator who does not know the flow can stop it within 15 minutes.
4. The run history arrives in our own store with owner and time, and without the contents of messages.
5. A flow of the personal zone that tries to send a mail to somebody else is refused, in five of five attempts.

The security architect first clarifies whether our licences include the extended management that statement 5 needs, by 8 January. The head of digital workplace reports the result to the board on 3 February. If one statement fails, the zones do not open on 8 February, and the board decides again. The result is published on the same page as this evaluation, whichever way it goes.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.1: Agents as Enterprise Actors*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
2. DocForge enterprise AI governance examples (2026). *Flows that nobody had ordered: illustrative assumptions (cases/flows-built-by-employees/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.5: Operating a Population of Agents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
4. Microsoft Learn (2026). *Connector classification (Power Platform documentation, read December 2026)*. https://learn.microsoft.com/en-us/power-platform/admin/dlp-connector-classification
5. Microsoft Learn (2026). *Advanced connector policies (Power Platform documentation, read December 2026)*. https://learn.microsoft.com/en-us/power-platform/admin/advanced-connector-policies
6. Microsoft Learn (2026). *Implement a zoned governance strategy (Copilot Studio guidance, read December 2026)*. https://learn.microsoft.com/en-gb/microsoft-Copilot-studio/guidance/sec-gov-phase2
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.2: Agent Registry and Identity*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
8. Zapier Help Center (2026). *Configure app access settings for your Enterprise account (read December 2026)*. https://help.zapier.com/hc/en-us/articles/45852792795917-Configure-app-access-settings-for-your-Enterprise-account
9. n8n (2026). *Enterprise hub (documentation, read December 2026)*. https://docs.n8n.io/get-started/enterprise-hub
10. SC World (2026). *CISA adds n8n RCE flaw to list of known exploited vulnerabilities (CVE-2025-68613)*. https://www.scworld.com/news/cisa-adds-n8n-rce-flaw-to-list-of-known-exploited-vulnerabilities
11. Boomi (2026). *Agent Control Tower (documentation, read December 2026)*. https://help.boomi.com/docs/Atomsphere/Platform/Agent_Control_Tower
12. MuleSoft (2026). *Agent Fabric overview (documentation, read December 2026)*. https://docs.mulesoft.com/general/agent-fabric-overview
