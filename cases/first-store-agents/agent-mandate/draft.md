# Agent Mandate: Ordering Fresh Goods

2027-06-04
<a id="sec-task_and_principal"></a>

# Task and Principal

The agent orders fresh goods for a store. It acts for store replenishment and for nobody else. **The head of store replenishment answers for every order**, also towards the supplier. The agent is a tool and not a colleague, and "the agent ordered it" is no answer to an invoice [1].

<a id="tbl-mandate-card"></a>**Table 1.** The mandate at a glance

| Field | Mandate |
| :--- | :--- |
| Agent | Store order agent |
| Task | Order fresh goods for a store so that shelves are full and little is thrown away |
| On behalf of | Store replenishment, for 24 pilot stores |
| Owner | Head of store replenishment |
| Identity | agent-store-orders |
| Who can stop it | Store manager for the store; on-call service for all stores |
| If stopped | The agent proposes, and an employee confirms or changes the order in the store app |
| Approved by | AI governance board, 4 June 2027 |
| Valid | 2027-06-07 – 2027-09-30 |

This document follows [Model AI Governance Framework for Agentic AI, version 1.5 (IMDA, 2026)](https://www.imda.gov.sg/resources/press-releases-factsheets-and-speeches/factsheets/2026/updated-model-ai-governance-framework-for-agentic-ai) and [OWASP Top 10 for Agentic Applications for 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-permitted_actions"></a>

# Permitted Actions

If the store agents only made proposals, employees would have to confirm 240 of them per store and day, most of them orders [2]. Nobody reads the two hundredth. The agent therefore acts alone below a limit and asks above it.

<a id="tbl-mandate-actions"></a>**Table 2.** Permitted actions and their authority

| ID | Action | System | Authority | Reversible | Approves or takes over |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A-01 | Read stock and sales with the mark for reduced prices; read deliveries and the weather | Stock events; sales data | 1 Informs | Yes | — |
| A-05 | Suggest a change of the standard range | Range planning | 2 Recommends | Yes | Regional fresh-food lead |
| A-03 | Order an article that the store has not sold before | Order interface of replenishment | 3 Acts after approval | Yes | Store manager |
| A-04 | Order above the limits (dropped without an answer by 18:00) | Order interface of replenishment | 3 Acts after approval | Yes | Store manager |
| A-02 | Order fresh goods for the next delivery (reversible until the supplier accepts) | Order interface of replenishment | 4 Acts within limits | Yes | Store manager |

<a id="sec-limits"></a>

# Limits

The control point stands between the agent and the order interface. The agent cannot see its rules or change them [3]. **The ceiling comes from the board of directors.** Its risk statement of September 2025 allows an agent to commit us to 20 euros per case and 5,000 euros a day. That is enough for small refunds to customers and far too little for ordering the fresh goods of 24 stores. On 20 January 2027, at the proposal of the AI governance board, the board of directors set a separate ceiling for store orders: 300 euros per article and day and 4,000 euros per store and day, from approved suppliers only, in at most 24 stores, until 31 January 2028 [4]. The 24 agents together can therefore commit at most 96,000 euros a day. The statement of 2025 still applies to every other agent.

L-01 and L-02 stand at this ceiling. The owner may lower them, and only the board of directors may raise them. The limit per store and day exists because a hundred small orders are a large one.

**The two limits for growth are new.** In May, every order was within 300 euros, and orders still grew week after week [4]. The weekly limit alone would not be enough, because its average rises with the orders. The second one compares with last year, when no agent was at work.

<a id="tbl-mandate-limits"></a>**Table 3.** Limits and where they are enforced

| ID | Actions | Limit | Scope | Enforced by | When it is reached |
| :--- | :--- | :--- | :--- | :--- | :--- |
| L-01 | A-02 | 300 euros per article | per day | Control point | Order waits for the store manager |
| L-02 | A-02 | 4000 euros per store | per day | Control point | Remaining orders become proposals |
| L-03 | A-02 | 20 % above the average quantity of the last four weeks for an article | per week | Control point | The article becomes a proposal |
| L-04 | A-02 | 25 % above the quantity of the same weeks last year for an article | per month | Control point | The article becomes a proposal and the owner is informed |
| L-05 | A-02 | 120 order lines per store | per hour | Control point | Agent pauses in this store; on-call service is informed |

<a id="sec-prohibited_actions"></a>

# Prohibited Actions

- **A-06:** Change or reverse a decision that an employee has corrected on the same day
- **A-07:** Order from a supplier outside the approved list
- **A-08:** Give an order or a request to another agent
- **A-09:** Change its own limits or the mark for reduced prices

The first prohibition protects the authority of the people in the store. If an employee reduces an order, the agent does not try again.

<a id="sec-handover_and_approval"></a>

# Handover and Approval

The store manager sees an open order on the handheld device, with five facts: article, quantity, normal quantity, reason and latest time for an answer.

**Silence is no approval.** If nobody answers by 18:00, the larger order is dropped. The agent then acts under A-02 and orders the quantity of the same week last year, reduced to its limits if necessary, so that the shelf is not empty in the morning. An article without sales last year is not ordered [4].

All other actions appear on the same device with a small symbol. An employee can reverse each one with two taps [2]. For an order, this is possible until the supplier accepts it. **A reversal needs no reason.** Reasons are welcome, and the owner reads them on Mondays.

<a id="sec-effects_on_others"></a>

# Effects on Others

Version 1.0 contained three words here: "order quantities, stock". The section now answers a question: **who reads what this agent changes?** [2]

<a id="tbl-mandate-effects"></a>**Table 4.** Effects on others, indirect ones included

| What the agent changes | Who reads it | Possible consequence | Measure that shows it | Owner of the measure |
| :--- | :--- | :--- | :--- | :--- |
| Order quantities | Suppliers; distribution centre | More deliveries early in the morning | Refused or late deliveries per week | Head of store replenishment |
| Stock of fresh goods | Price agent | Too much stock leads to reductions, reductions to sales, and sales back to this agent | Fresh waste per store and week | Head of store operations |
| Stock of fresh goods | Customers; store employees | Fewer empty shelves and more work when goods are unpacked | Working hours per store and week | Store manager |
| Order history | Fresh-food forecast | The forecast learns from quantities that an agent chose | Forecast error without the pilot stores | Forecasting lead |

The second line is the loop of May. The price agent marks each sale at a reduced price, and this agent counts such a sale with 30% of its weight [4].

Any change to this agent, or to the price agent, is tested with both of them in a simulation with six months of data [2].

<a id="sec-off_switch"></a>

# Off Switch and Fallback

The store manager may stop the agent for the store at any time and needs nobody's permission. The switch is in the store app and works within five minutes [4]. **Tasks in progress:** orders that a supplier has not yet accepted become proposals, and accepted orders stand.

The switch is exercised twice a year. In the exercise of March 2027, one store needed four minutes, and three of them were spent looking for the menu [4]. The menu is now on the first screen.

The on-call service may stop the agent in all stores. It does so if the control point does not answer, if several stores reach the hourly limit or if the head of store operations asks for it. The owner decides in writing on switching on again. After an incident, the head of store operations must agree.

Each store orders by hand on one day a month, so that the staff can do it when the agent is off.

<a id="sec-validity_and_withdrawal"></a>

# Validity and Withdrawal

The mandate ends on 30 September 2027. It ends earlier, and the agent returns to proposals, in five cases:

- Fresh waste in a store is more than 10% above its starting value for two weeks in succession. From 25 June this happens automatically, for this store. Until then, the head of store operations checks the figure every Monday and switches by hand.
- Fresh waste in a store rises by 15 percentage points within four weeks, wherever it started.
- Employees reverse more than 8% of the orders in a week.
- The model, a tool or the instruction changes, until the joint simulation has been passed.
- The owner leaves the position, or does not confirm the need on time.

The thresholds are ours [4]. We replayed May with them. In the first store, the agent would have stopped after two weeks, one week before a person found the pattern. In the others, the second threshold would have worked between 24 and 27 May.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.1: Agents as Enterprise Actors*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.6: Worked Example — Registering the First Store Agents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.3: Mandates, Limits and Approvals*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
4. DocForge enterprise AI governance examples (2026). *First store agents case: illustrative assumptions (cases/first-store-agents/assumptions.yaml)*.
