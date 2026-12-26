# Incident Postmortem: Two Agents and the Salmon

*How two correct agents raised waste by 31% in nine stores*

2027-06-18
<a id="sec-summary"></a>

# Summary

From 6 May 2027, fresh waste rose in nine of the 24 stores of the agent pilot. In the third week it was 31% above the starting value. The price agent reduced fish that was close to its expiry date. The order agent saw high sales and ordered more. A week later there was too much fish again. **Each agent worked within its mandate, and no alarm was raised** [1].

A store manager found the pattern with a pencil. Ordering returned to proposals for nine days. The loss was 52,000 euros [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 21d 3h 40m |
| Time to mitigate | Detected → Mitigated | 1d 19h 20m |
| Time to resolve | Mitigated → Resolved | 9d |
| Total duration | Started → Resolved | 31d 23h |
| Impact duration | Started → Mitigated | 22d 23h |

The time to detect is the figure that concerns us. It covers three weekly reports that we read and did not understand.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and systems, never people. Where a person decided something that looks wrong today, we asked what they could see at the time.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact [1] [2]

| Measure | Value |
| :--- | :--- |
| Stores affected | 9 of 24 |
| Fresh waste in these stores | 31% above the starting value in the third week |
| Goods first affected | Fresh fish, then salads |
| Loss | 52,000 euros: 39,000 for goods thrown away, 13,000 for reductions that were not needed |
| Work in the stores | About 11 hours a week per affected store for labels, disposal and questions |
| Customers | No harm; reduced goods were safe and labelled |

While the agent only made proposals, most of the 240 daily confirmations returned that the pilot had removed [1]. The stores managed for nine days, and several told us that a tenth would have been difficult.

The event is class 2, "limited", in our scheme for AI incidents, which corresponds to severity 3 of the IT scale on the cover: money was lost, nobody was harmed, and no authority has to be informed [3]. We examined whether it was class 3, "large loss". The AI governance board set that line at 100,000 euros [2]. At the speed of the last week, we would have crossed it in the middle of June.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available [1] [2]

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| Two examiners, one week | Each agent passed all its tests | Nobody was asked to test the pair |
| Field "effects" in the registry | The price agent's entry said "sales prices" | Nobody wrote that prices change sales, and that sales are the main input of the order agent |
| Measures of the agents | Fewer empty shelves and more reduced goods sold than ever | Both were good because of the loop |
| Weekly waste report | Plus 3% for all 24 stores, after minus 14% at the end of April | It showed the distance from the starting value, no trend and no single store |
| Store managers | Several had noticed "a lot of salmon" | The owner's name stands in the store app, but nobody had said that observations were wanted |
| Ceiling of the board of directors | 4,000 euros of orders per store and day | It limits what an agent may buy, and no limit existed for what agents may lose |

The fourth line can be calculated. Fifteen stores stood at 14% below the starting value and nine at 31% above. The average of the 24 is plus 3%, and the report marks a value only from 5%. **Yet the average had moved by 17 points in less than four weeks.** Anybody who had laid two reports side by side would have seen it.

<a id="sec-root_causes"></a>

# Root Causes

**We approved agents one by one and released them into the same shelf.** Each mandate described what one agent may do. No document described what the two do together, and nobody was responsible for the space between them.

[Figure 1](#fig-loop) shows the circle. No step in it is a mistake.

<a id="fig-loop"></a>

![Cycle in four steps: the price agent reduces salmon by 40 percent; the salmon sells out; the order agent reads high demand and orders more; there is too much salmon on the following Thursday, and the cycle starts again.](draft_files/diagram-1.svg)

Figure 1. Cycle diagram: The loop between two agents

The order agent had learned that customers of the first store love salmon. They love salmon at 40% less [1]. The sales data contained the price of each sale. The agent did not use it, because in the tests with one agent the price had never changed.

**Why nine stores and not 24?** The loop needs a fish counter with one large delivery a week and customers who react strongly to price. The other fifteen have two deliveries or a smaller range [2]. We were lucky with the choice of stores. A pilot in similar stores would have shown nothing.

<a id="sec-trigger"></a>

# Trigger

On Thursday 6 May, warm weather had reduced the demand for fish, and salmon remained in the first store. The price agent did what it was built for. Similar reductions followed in eight more stores within ten days [2]. The full limits had been in use since March, so no new release and no change of configuration preceded the event.

<a id="sec-resolution"></a>

# Resolution

The two owners met on the afternoon of the call. It was their first common look at the data. They could have stopped the order agent at once, since the switch works within minutes. They did not, because each thought that the other's approval was needed, and the decision was made on the next day. One more order run went out. They had three possibilities:

<a id="tbl-options"></a>**Table 4.** Options on 28 May [2]

| Option | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Stop both agents | Certain | 24 stores lose reductions that also prevent waste | Rejected |
| Stop the price agent | The loop ends | Existing stock would be thrown away | Rejected |
| Return the order agent to proposals | Breaks the loop, keeps reductions | 240 confirmations a day | Chosen, for all 24 stores |

Orders of 28 May had already been accepted by suppliers. The first run with proposals was therefore on 29 May at 05:00.

The correction was small. Sales at reduced prices now carry a mark, and the order agent gives them a lower weight [1]. Two limits for the growth of an article were added to the mandate. In a simulation with six months of data, the loop did not appear, and empty shelves rose by one percentage point [2]. Both owners accepted that price.

<a id="sec-detection"></a>

# Detection

A person found it, with four weeks of salmon in a table on paper: price, sold, ordered, thrown away. The store manager had not looked for an error in an agent. They wanted to know why the bin was full every Friday.

No system was set to find it. The records of the control point showed growing orders, and nobody had asked for a warning. The agents were measured by what each was supposed to improve. **The waste per store belonged to no agent, and therefore to nobody.** It now belongs to the head of store operations.

We replayed May with the two new thresholds. The first one, 10% above the starting value for two weeks, would have stopped the order agent in the first store on 20 May, one week earlier than the call. In the other eight, the second one, a rise of 15 points within four weeks, would have worked between 24 and 27 May [2]. A loop with a period of a week needs two weeks to be seen.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 5.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| AI-01 · Mark sales at reduced prices and give them a lower weight in the order agent; verified by a simulation with the data of May | P0 · Prevent |
| AI-02 · Ask in the registry who reads what an agent changes, and complete the field for the three store agents; verified by the owners of all systems that read the data | P0 · Prevent |
| AI-03 · Test a new or changed agent together with its neighbours, with six months of data; verified by a release that fails without it | P0 · Prevent |
| AI-04 · Report fresh waste per store and week with its trend, an owner and two thresholds (10% above the starting value for two weeks; 15 points within four weeks); verified by replaying May | P0 · Detect |
| AI-09 · Add two limits for growth of an article to the mandate of the order agent; verified by refused test orders | P0 · Prevent |
| AI-05 · Return a store to proposals automatically when the threshold is reached; verified by a test in one store | P1 · Mitigate |
| AI-06 · Give store managers a direct way to report a pattern and an answer within two days; verified by three test reports | P1 · Detect |
| AI-07 · Invite the store manager who found the loop to the approval of new agents, two hours a month | P1 · Process |
| AI-08 · Complete the field for the other twelve registered agents and search for pairs that read each other's results; verified by a map of shared data | P1 · Detect |
| AI-10 · Agree that either owner or the head of store operations stops an agent first and discusses afterwards; verified in the exercise of September with a limit of 30 minutes | P1 · Mitigate |
| AI-11 · Propose a limit for losses by agents to the board of directors, beside the ceiling for orders; verified by a decision in the minutes | P2 · Mitigate |

<a id="tbl-postmortem-action-owners"></a>**Table 6.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| AI-01 | Forecasting team | 2027-06-04 | Done | STA-41 |
| AI-02 | Enterprise AI architect | 2027-06-16 | Done | STA-42 |
| AI-03 | Evaluation lead | 2027-06-04 | Done | STA-43 |
| AI-04 | Head of store operations | 2027-06-04 | Done | STA-44 |
| AI-09 | Head of store replenishment | 2027-06-04 | Done | STA-49 |
| AI-05 | AI platform team | 2027-06-25 | Open | STA-45 |
| AI-06 | Head of store operations | 2027-06-25 | Open | STA-46 |
| AI-07 | AI governance board | 2027-06-18 | Done | STA-47 |
| AI-08 | Enterprise AI architect | 2027-07-30 | Open | STA-48 |
| AI-10 | Head of store operations | 2027-06-30 | Open | STA-50 |
| AI-11 | Chief operating officer | 2027-10-15 | Open | STA-51 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The control point recorded every action with its reason. The loop could be reconstructed within one afternoon.
- The change to proposals was a setting, and the stores could work with it at once.
- The store manager called the owner directly, whose name stands in the store app beside every order.

<a id="sec-went_wrong"></a>

## What went wrong

- We needed a day to use a switch that works in minutes.
- We asked for effects and accepted a field with two words.
- We celebrated fewer empty shelves and more reduced sales in the same report, on two pages.
- The average over 24 stores was the only figure for waste, although the pilot had been designed to compare stores.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The pilot had 24 stores. In all 180, the same share of stores and the same three weeks would have cost about 390,000 euros [2].
- One of the stores has a manager who keeps notes.
- The goods were fish and salads. The same pattern in long-life goods would have filled warehouses for months before anybody noticed.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 7.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -2539:00 2027-01-20 11:00+02:00 | The board of directors sets a separate ceiling for the store agents; it limits orders and price reductions and says nothing about losses | Minutes of the board of directors |
| -2487:00 2027-01-22 15:00+02:00 | The AI governance board approves three mandates; two examiners checked the order agent and the price agent in the same week | Minutes of the AI governance board |
| -2256:00 2027-02-01 06:00+02:00 | The pilot starts in 24 stores with lower limits; full limits follow in March | Control point record |
| -132:00 2027-04-30 18:00+02:00 | Review after three months: waste 14% lower on average and 5.5 hours less work a week per store | Pilot report |
| +0:00 06:00+02:00 | The price agent reduces salmon by 40% in the first of the nine stores, and it sells out | Price record |
| +168:00 2027-05-13 06:00+02:00 | The order agent has ordered more salmon; stock is too high, and the price falls again | Order and price records |
| +336:00 2027-05-20 06:00+02:00 | The pattern repeats and reaches salads; both agents stay within their limits, and no alarm is raised | Order and price records |
| +435:00 2027-05-24 09:00+02:00 | The weekly waste report shows plus 3% against the starting value for the 24 stores together; it shows no trend, and nobody asks a question | Waste report |
| +507:40 2027-05-27 09:40+02:00 | A store manager calls the owner of the order agent with four weeks of salmon in a pencil table | Call note |
| +513:30 2027-05-27 15:30+02:00 | Both owners compare their data for the first time and find the pattern in nine stores, with waste 31% above the starting value in the week to 23 May | Meeting note |
| +538:00 2027-05-28 16:00+02:00 | The order agent is switched back to proposals in all 24 stores, from the order run of 29 May at 05:00 | Control point record |
| +701:00 2027-06-04 11:00+02:00 | The AI governance board approves version 1.1 of both mandates after a joint simulation with six months of data | Minutes of the AI governance board |
| +767:00 2027-06-07 05:00+02:00 | The order agent orders within limits again; reduced sales carry a mark | Control point record |

<a id="sec-supporting_information"></a>

# Supporting Information

- Mandates AM-011 (orders) and AM-012 (price reductions), versions 1.0 and 1.1.
- Records of the control point from 1 February to 7 June 2027.
- The pencil table, scanned with the permission of its author.

**One question remains open.** Fifteen agents are registered, and three of them work in stores [2]. AI-08 looks for other pairs. Until it is finished on 30 July, no new agent is approved that writes to data which another agent reads.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 19.6: Worked Example — Registering the First Store Agents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch19-enterprise-agent-architecture.qmd
2. DocForge enterprise AI governance examples (2026). *First store agents case: illustrative assumptions (cases/first-store-agents/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 21.5: Post-Market Monitoring and Incidents*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch21-assurance-audit-and-certification.qmd
