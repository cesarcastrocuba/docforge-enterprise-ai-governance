---
title: "Agent Mandate: Ordering Fresh Goods"
doc_type: "agent-mandate"
agent: "Store order agent"
mandate_id: "AM-011"
version: "1.1.0"
status: "Approved"
task: "Order fresh goods for a store so that shelves are full and little is thrown away"
principal: "Store replenishment, for 24 pilot stores"
owner: "Head of store replenishment"
identity: "agent-store-orders"
off_switch: "Store manager for the store; on-call service for all stores"
fallback: "The agent proposes, and an employee confirms or changes the order in the store app"
valid_from: "2027-06-07"
valid_until: "2027-09-30"
approved_by: "AI governance board, 4 June 2027"
language: "en"
date: "2027-06-04"
diagram_style: classic
max_pages: 5
data:
  actions: "data/actions.csv"
  limits: "data/limits.csv"
  effects: "data/effects.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of store replenishment"
  reviewers:
    - "Head of store operations"
    - "Owner of the price agent"
    - "Store manager of the store that found the loop"
    - "Works council"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2027-01-22"
      author: "Head of store replenishment"
      changes: "First mandate, within the ceiling that the board of directors set for store agents on 20 January; 150 euros per article in February and 300 euros from March"
    - version: "1.1.0"
      date: "2027-06-04"
      author: "Head of store replenishment"
      changes: "After the rise in waste in nine stores: sales at reduced prices are marked, two limits for growth, indirect effects described"
---

# Task and Principal {#sec-task_and_principal}

The agent orders fresh goods for a store. It acts for store replenishment and for nobody else. **The head of store replenishment answers for every order**, also towards the supplier. The agent is a tool and not a colleague, and "the agent ordered it" is no answer to an invoice [@sta-handbook-19-1].

<!-- mandate-card -->

<!-- standards -->

# Permitted Actions {#sec-permitted_actions}

If the store agents only made proposals, employees would have to confirm 240 of them per store and day, most of them orders [@sta-handbook-19-6]. Nobody reads the two hundredth. The agent therefore acts alone below a limit and asks above it.

<!-- mandate-actions -->

# Limits {#sec-limits}

The control point stands between the agent and the order interface. The agent cannot see its rules or change them [@sta-handbook-19-3]. **The ceiling comes from the board of directors.** Its risk statement of September 2025 allows an agent to commit us to 20 euros per case and 5,000 euros a day. That is enough for small refunds to customers and far too little for ordering the fresh goods of 24 stores. On 20 January 2027, at the proposal of the AI governance board, the board of directors set a separate ceiling for store orders: 300 euros per article and day and 4,000 euros per store and day, from approved suppliers only, in at most 24 stores, until 31 January 2028 [@sta-assumptions]. The 24 agents together can therefore commit at most 96,000 euros a day. The statement of 2025 still applies to every other agent.

L-01 and L-02 stand at this ceiling. The owner may lower them, and only the board of directors may raise them. The limit per store and day exists because a hundred small orders are a large one.

**The two limits for growth are new.** In May, every order was within 300 euros, and orders still grew week after week [@sta-assumptions]. The weekly limit alone would not be enough, because its average rises with the orders. The second one compares with last year, when no agent was at work.

<!-- mandate-limits -->

# Prohibited Actions {#sec-prohibited_actions}

<!-- mandate-prohibited -->

The first prohibition protects the authority of the people in the store. If an employee reduces an order, the agent does not try again.

# Handover and Approval {#sec-handover_and_approval}

The store manager sees an open order on the handheld device, with five facts: article, quantity, normal quantity, reason and latest time for an answer.

**Silence is no approval.** If nobody answers by 18:00, the larger order is dropped. The agent then acts under A-02 and orders the quantity of the same week last year, reduced to its limits if necessary, so that the shelf is not empty in the morning. An article without sales last year is not ordered [@sta-assumptions].

All other actions appear on the same device with a small symbol. An employee can reverse each one with two taps [@sta-handbook-19-6]. For an order, this is possible until the supplier accepts it. **A reversal needs no reason.** Reasons are welcome, and the owner reads them on Mondays.

# Effects on Others {#sec-effects_on_others}

Version 1.0 contained three words here: "order quantities, stock". The section now answers a question: **who reads what this agent changes?** [@sta-handbook-19-6]

<!-- mandate-effects -->

The second line is the loop of May. The price agent marks each sale at a reduced price, and  this agent counts such a sale with 30% of its weight [@sta-assumptions].

Any change to this agent, or to the price agent, is tested with both of them in a simulation with six months of data [@sta-handbook-19-6].

# Off Switch and Fallback {#sec-off_switch}

The store manager may stop the agent for the store at any time and needs nobody's permission. The switch is in the store app and works within five minutes [@sta-assumptions]. **Tasks in progress:** orders that a supplier has not yet accepted become proposals, and accepted orders stand.

The switch is exercised twice a year. In the exercise of March 2027, one store needed four minutes, and three of them were spent looking for the menu [@sta-assumptions]. The menu is now on the first screen.

The on-call service may stop the agent in all stores. It does so if the control point does not answer, if several stores reach the hourly limit or if the head of store operations asks for it. The owner decides in writing on switching on again. After an incident, the head of store operations must agree.

Each store orders by hand on one day a month, so that the staff can do it when the agent is off.

# Validity and Withdrawal {#sec-validity_and_withdrawal}

The mandate ends on 30 September 2027. It ends earlier, and the agent returns to proposals, in five cases:

- Fresh waste in a store is more than 10% above its starting value for two weeks in succession. From 25 June this happens automatically, for this store. Until then, the head of store operations checks the figure every Monday and switches by hand.
- Fresh waste in a store rises by 15 percentage points within four weeks, wherever it started.
- Employees reverse more than 8% of the orders in a week.
- The model, a tool or the instruction changes, until the joint simulation has been passed.
- The owner leaves the position, or does not confirm the need on time.

The thresholds are ours [@sta-assumptions]. We replayed May with them. In the first store, the agent would have stopped after two weeks, one week before a person found the pattern. In the others, the second threshold would have worked between 24 and 27 May.
