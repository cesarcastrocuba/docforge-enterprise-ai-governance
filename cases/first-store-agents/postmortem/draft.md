---
title: "Incident Postmortem: Two Agents and the Salmon"
subtitle: "How two correct agents raised waste by 31% in nine stores"
doc_type: "postmortem"
incident_id: "AII-2027-06"
service: "Store agents for orders and price reductions"
severity: "sev3"
status: "final"
authors:
  - "Head of store operations"
  - "Head of store replenishment"
  - "Enterprise AI architect"
date: "2027-06-18"
started: "2027-05-06T06:00:00+02:00"
detected: "2027-05-27T09:40:00+02:00"
mitigated: "2027-05-29T05:00:00+02:00"
resolved: "2027-06-07T05:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Head of store operations"
  reviewers:
    - "Owner of the price agent"
    - "Store manager of the store that found the loop"
    - "Works council"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2027-06-18"
      author: "Head of store operations"
      changes: "Final version after the review of 15 June 2027"
---

# Summary {#sec-summary}

From 6 May 2027, fresh waste rose in nine of the 24 stores of the agent pilot. In the third week it was 31% above the starting value. The price agent reduced fish that was close to its expiry date. The order agent saw high sales and ordered more. A week later there was too much fish again. **Each agent worked within its mandate, and no alarm was raised** [@sta-handbook-19-6].

A store manager found the pattern with a pencil. Ordering returned to proposals for nine days. The loss was 52,000 euros [@sta-handbook-19-6].

<!-- postmortem-metrics -->

The time to detect is the figure that concerns us. It covers three weekly reports that we read and did not understand.

<!-- standards -->

This review names roles and systems, never people. Where a person decided something that looks wrong today, we asked what they could see at the time.

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Stores affected | 9 of 24 |
| Fresh waste in these stores | 31% above the starting value in the third week |
| Goods first affected | Fresh fish, then salads |
| Loss | 52,000 euros: 39,000 for goods thrown away, 13,000 for reductions that were not needed |
| Work in the stores | About 11 hours a week per affected store for labels, disposal and questions |
| Customers | No harm; reduced goods were safe and labelled |

: Impact [@sta-handbook-19-6] [@sta-assumptions] {#tbl-impact}

While the agent only made proposals, most of the 240 daily confirmations returned that the pilot had removed [@sta-handbook-19-6]. The stores managed for nine days, and several told us that a tenth would have been difficult.

The event is class 2, "limited", in our scheme for AI incidents, which corresponds to severity 3 of the IT scale on the cover: money was lost, nobody was harmed, and no authority has to be informed [@sta-handbook-21-5]. We examined whether it was class 3, "large loss". The AI governance board set that line at 100,000 euros [@sta-assumptions]. At the speed of the last week, we would have crossed it in the middle of June.

# Contributing Factors {#sec-contributing_factors}

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| Two examiners, one week | Each agent passed all its tests | Nobody was asked to test the pair |
| Field "effects" in the registry | The price agent's entry said "sales prices" | Nobody wrote that prices change sales, and that sales are the main input of the order agent |
| Measures of the agents | Fewer empty shelves and more reduced goods sold than ever | Both were good because of the loop |
| Weekly waste report | Plus 3% for all 24 stores, after minus 14% at the end of April | It showed the distance from the starting value, no trend and no single store |
| Store managers | Several had noticed "a lot of salmon" | The owner's name stands in the store app, but nobody had said that observations were wanted |
| Ceiling of the board of directors | 4,000 euros of orders per store and day | It limits what an agent may buy, and no limit existed for what agents may lose |

: Factors and the information available [@sta-handbook-19-6] [@sta-assumptions] {#tbl-factors}

The fourth line can be calculated. Fifteen stores stood at 14% below the starting value and nine at 31% above. The average of the 24 is plus 3%, and the report marks a value only from 5%. **Yet the average had moved by 17 points in less than four weeks.** Anybody who had laid two reports side by side would have seen it.

# Root Causes {#sec-root_causes}

**We approved agents one by one and released them into the same shelf.** Each mandate described what one agent may do. No document described what the two do together, and nobody was responsible for the space between them.

@fig-loop shows the circle. No step in it is a mistake.

```diagram
type: cycle
id: fig-loop
title: "The loop between two agents"
alt: "Cycle in four steps: the price agent reduces salmon by 40 percent; the salmon sells out; the order agent reads high demand and orders more; there is too much salmon on the following Thursday, and the cycle starts again."
items:
  - {label: "Price falls", text: "Price agent: 40% less for salmon"}
  - {label: "Sold out", text: "Customers buy cheap salmon"}
  - {label: "More ordered", text: "Order agent reads high demand"}
  - {label: "Too much", text: "Next Thursday: stock near expiry"}
```

The order agent had learned that customers of the first store love salmon. They love salmon at 40% less [@sta-handbook-19-6]. The sales data contained the price of each sale. The agent did not use it, because in the tests with one agent the price had never changed.

**Why nine stores and not 24?** The loop needs a fish counter with one large delivery a week and customers who react strongly to price. The other fifteen have two deliveries or a smaller range [@sta-assumptions]. We were lucky with the choice of stores. A pilot in similar stores would have shown nothing.

# Trigger {#sec-trigger}

On Thursday 6 May, warm weather had reduced the demand for fish, and salmon remained in the first store. The price agent did what it was built for. Similar reductions followed in eight more stores within ten days [@sta-assumptions]. The full limits had been in use since March, so no new release and no change of configuration preceded the event.

# Resolution {#sec-resolution}

The two owners met on the afternoon of the call. It was their first common look at the data. They could have stopped the order agent at once, since the switch works within minutes. They did not, because each thought that the other's approval was needed, and the decision was made on the next day. One more order run went out. They had three possibilities:

| Option | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Stop both agents | Certain | 24 stores lose reductions that also prevent waste | Rejected |
| Stop the price agent | The loop ends | Existing stock would be thrown away | Rejected |
| Return the order agent to proposals | Breaks the loop, keeps reductions | 240 confirmations a day | Chosen, for all 24 stores |

: Options on 28 May [@sta-assumptions] {#tbl-options}

Orders of 28 May had already been accepted by suppliers. The first run with proposals was therefore on 29 May at 05:00.

The correction was small. Sales at reduced prices now carry a mark, and the order agent gives them a lower weight [@sta-handbook-19-6]. Two limits for the growth of an article were added to the mandate. In a simulation with six months of data, the loop did not appear, and empty shelves rose by one percentage point [@sta-assumptions]. Both owners accepted that price.

# Detection {#sec-detection}

A person found it, with four weeks of salmon in a table on paper: price, sold, ordered, thrown away. The store manager had not looked for an error in an agent. They wanted to know why the bin was full every Friday.

No system was set to find it. The records of the control point showed growing orders, and nobody had asked for a warning. The agents were measured by what each was supposed to improve. **The waste per store belonged to no agent, and therefore to nobody.** It now belongs to the head of store operations.

We replayed May with the two new thresholds. The first one, 10% above the starting value for two weeks, would have stopped the order agent in the first store on 20 May, one week earlier than the call. In the other eight, the second one, a rise of 15 points within four weeks, would have worked between 24 and 27 May [@sta-assumptions]. A loop with a period of a week needs two weeks to be seen.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The control point recorded every action with its reason. The loop could be reconstructed within one afternoon.
- The change to proposals was a setting, and the stores could work with it at once.
- The store manager called the owner directly, whose name stands in the store app beside every order.

## What went wrong {#sec-went_wrong}

- We needed a day to use a switch that works in minutes.
- We asked for effects and accepted a field with two words.
- We celebrated fewer empty shelves and more reduced sales in the same report, on two pages.
- The average over 24 stores was the only figure for waste, although the pilot had been designed to compare stores.

## Where we got lucky {#sec-got_lucky}

- The pilot had 24 stores. In all 180, the same share of stores and the same three weeks would have cost about 390,000 euros [@sta-assumptions].
- One of the stores has a manager who keeps notes.
- The goods were fish and salads. The same pattern in long-life goods would have filled warehouses for months before anybody noticed.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Mandates AM-011 (orders) and AM-012 (price reductions), versions 1.0 and 1.1.
- Records of the control point from 1 February to 7 June 2027.
- The pencil table, scanned with the permission of its author.

**One question remains open.** Fifteen agents are registered, and three of them work in stores [@sta-assumptions]. AI-08 looks for other pairs. Until it is finished on 30 July, no new agent is approved that writes to data which another agent reads.
