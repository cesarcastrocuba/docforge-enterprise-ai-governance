# Continuity Plan: Six Critical AI Uses

*What happens when a model, a provider or the gateway does not answer*

2026-10-30
<a id="sec-scope_and_context"></a>

# Scope and Context

Six AI uses have become part of the daily work of customer service, stores, logistics and finance. This plan says what happens when the models behind them do not answer. It covers the model gateway, the access to models and the six uses. The systems for orders, stock and payment have their own plan, and we assume here that they work.

It rests on two decisions: the reference architecture, which leads all calls through one gateway, and the decision record of 26 June 2026, which places provider B behind each critical use.

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

The owners answered one question for each use: after how long does somebody suffer harm that cannot be repaired? We did not ask how important the use is, since every owner knows the answer to that.

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Access to models | Tier 1 | 2h | 1h | 0m | Warm standby |
| Model gateway | Tier 1 | 2h | 15m | 5m | Warm standby |
| Order assistant | Tier 1 | 4h | 1h | 15m | Warm standby |
| Agents' copilot | Tier 2 | 8h | 1h | 15m | Warm standby |
| Delivery-note matching | Tier 2 | 1d | 4h | 1h | Warm standby |
| Store assistant | Tier 2 | 8h | 1h | 1h | Warm standby |
| Call summaries | Tier 3 | 3d | 1d | 1d | Warm standby |
| Invoice reader | Tier 3 | 5d | 2d | 1d | Warm standby |

Tier 1 contains what customers notice at once and everything it depends on. Tier 2 slows our own people down, and tier 3 can be done later.

**The order assistant** has the shortest tolerance of the uses. Customers who do not get an answer turn to agents, and the agents receive all of them at once. **The copilot** can fail for a working day, because agents know their work without it. We keep it so: every agent works one shift a month without the copilot. **Call summaries and the invoice reader** can wait. They are on the list because their owners asked for an alternative, and in the review of 2027 we will ask whether they need one.

No use loses business data in an outage. Conversations and results are stored in the systems that own them. The recovery points refer to records and logs.

**What an outage means in people.** In an average hour, 108 contacts arrive, and the order assistant solves about 37 of them, or 34% [1]. These 37 reach the agents within minutes. An agent finishes about six contacts an hour, so six to seven more agents are needed at once [1]. The cost calculation of June assumed 30, before the first half-year had been measured. On an average day the contact centre can find them by stopping training and written cases. At peak it cannot, because nothing is left to stop.

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-threats"></a>**Table 2.** Threats and answers [1]

| Threat | How often | What stops | Our answer |
| :--- | :--- | :--- | :--- |
| Short outage of the first provider | Twice since January, five hours in total | Eight uses | Switch to provider B for the six critical ones; the other two wait |
| A version is withdrawn | About once a year | Quality, not service | Notice and test cases |
| The gateway fails | Not yet | Everything | Second zone; emergency route for the order assistant |
| Our cloud region fails | Not yet | The gateway in both zones, and all uses | Accepted until the review of January 2027; manual mode. Owner: head of the AI platform team |
| A common rule is wrong | Once, in August | Several uses, silently | Test against all uses; way back in minutes |
| Provider B limits our requests | Once, in the exercise of September | The alternative itself | Reserved capacity |
| Both providers fail | Not yet, considered very unlikely | Six uses | Manual mode |

The wrong rule was no outage, and it was our worst event. After a single bad answer of the order assistant had appeared in a social network, a stricter filter was activated for all uses on the same evening. The next morning the store assistant refused questions about knives and painkillers. The dashboard was green, and it took two days to find the cause [2]. A continuity plan that only watches availability would not have seen it.

That both providers fail at once is judged unlikely after a comparison of the two. They are different companies with different models, and both process our data in the EU [1].

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

Three levels follow each other. The first is automatic.

<a id="fig-levels"></a>

![Level 1: the gateway switches to provider B in nine minutes after the alarm, without action by a person. Level 2: the use works in a reduced mode, for example fixed texts and a link to the order status. Level 3: manual mode, people work without the use.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: Three levels when the first provider does not answer

**Provider B is awake.** Three per cent of the traffic of the six uses runs on it permanently [3]. This share shows on quiet days whether the way is open. Reserved capacity costs 1,900 euros a month [3]. The 71,000 euros a year for B contain it, but we had not activated it before September [1].

**The switch has a condition.** The gateway changes to B only for a use whose last passed test on B covers the present prompt and the present policies. A wrong answer to thousands of customers is worse than none. The rule has a price: if a team changes a policy and does not test B again, its use falls to level 2.

<a id="tbl-modes"></a>**Table 3.** Reduced and manual mode for each use [1]

| Use | Reduced mode | Manual mode |
| :--- | :--- | :--- |
| Order assistant | Link to the order status page, then transfer | Agents answer |
| Agents' copilot | Search in the knowledge base | Agents work without suggestions |
| Store assistant | Search in the rules without an answer text | Call to the regional office |
| Delivery-note matching | None | Manual matching, up to one day behind |
| Call summaries | None | Agents write three lines |
| Invoice reader | None | Accounting enters urgent invoices |

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**When the plan starts.** An outage has a clear beginning. A silent failure has none, and it is therefore described here as well:

<a id="tbl-signals"></a>**Table 4.** Signals that start the plan [1]

| Signal | Threshold | Who acts first |
| :--- | :--- | :--- |
| Failed calls to one provider | More than 20% for three minutes | Gateway, automatically |
| Response time | Twice the normal value for ten minutes | Person on call |
| Refused questions of one use | Three times the normal rate in an hour | Owner of the use |
| Transfers to agents | Twice the normal rate in an hour | Contact centre manager |
| Sample of answers | Two wrong answers among the first 50 on B | Evaluation lead |

The third and the fourth signal were added after the filter in August. They count what employees and customers experience, and no technical value would have raised them.

**Detection.** The gateway measures errors and response time per provider. If more than 20% of the calls fail for three minutes, it raises an alarm and begins the switch.

**Level 1, first ten minutes.**

1. The gateway moves the traffic to B in three steps: 10%, 50% and 100%. In the exercise this took nine minutes. The alarm needs three minutes before that, so customers may wait for twelve.
2. The person on call confirms the alarm and informs the owners of the six uses.
3. The evaluation lead opens the sample of the first 50 answers from B.

**Level 2, if B does not answer or a use has no valid test.**

4. The person on call activates the reduced mode for this use. It is a switch per use and never one for all.
5. The status page for employees names the use, the time and the alternative.

**Level 3, if the outage lasts longer than one hour or the reduced mode is not enough.**

6. The owner of the use declares manual mode.
7. The contact centre moves agents from messages to telephone and chat.
8. The incident manager reports every 30 minutes.

**Return.** The first provider must answer without errors for 30 minutes. The traffic returns in the same three steps, in the opposite order of tiers: call summaries first and the order assistant last. A return at full speed would create the next outage.

**If the gateway fails,** the order assistant uses an emergency route to the first provider with its own key. The key is sealed in the secret store, it opens for two people together, and its use creates an incident. No other use has such a route.

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 5.** Who decides [1]

| Role | Decides | Reachable |
| :--- | :--- | :--- |
| Person on call, shared service of the developer platform | Switch, reduced mode | Day and night |
| Owner of the use | Manual mode, return | Service hours of the use |
| Contact centre manager | Distribution of agents | Service hours |
| Incident manager | Severity, reports | Day and night |
| Communications | Text for customers | Service hours, on call in the peak |

Customers read one sentence: "Our assistant is not available. We are connecting you with a colleague, and this may take longer than usual." It does not mention models. Employees read which use is affected and what to do.

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

<a id="tbl-bcdr-tests"></a>**Table 6.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Access to models | 2026-10-13 | Pass |
| Model gateway | 2026-10-13 | Pass |
| Order assistant | 2026-10-14 | Partial |
| Agents' copilot | 2026-10-13 | Pass |
| Delivery-note matching | 2026-10-13 | Pass |
| Store assistant | 2026-10-13 | Pass |
| Call summaries | 2026-10-13 | Pass |
| Invoice reader | 2026-10-13 | Fail |

**22 September, a Tuesday morning.** We switched the order assistant to B for 30 minutes. Its answers were slightly weaker and acceptable. After eleven minutes, B limited our requests, since the agreed volume was intended for tests [3]. The larger volume was in the contract, and nobody had activated it. Until then, every report had said "alternative available".

**13 October.** With reserved capacity, all uses except the invoice reader ran on B for an hour. The switch took nine minutes. We also switched off the first zone of the gateway, and the second one took over in four minutes. The invoice reader had no valid test, because its prompt had changed in the week before. It stayed on the first provider, as the rule demands, and its test counts as failed. This is a failure of a control as well: a release needs a test on both models, and the pipeline had let the change pass with a warning. Since 20 October it stops [1].

**14 October, manual mode.** Forty agents worked without assistant and copilot for an hour, on a normal Wednesday. Waiting time rose from 4 to 11 minutes and returned to normal after 50 minutes [1]. Two things were missing: a list of the agents who can move from messages to chat, and a text for the telephone. Both exist now.

The agents also told us something about the work itself. Those who had joined since March had never handled a return without the copilot. Their shift without it is now in the first month and no longer in the fourth.

The result for the order assistant is "partial" for one reason. **We know what manual mode costs on a Wednesday in October. We have not calculated it for a Saturday in December.** The contact centre manager has the task and no date yet.

<a id="tbl-exercises"></a>**Table 7.** Planned exercises [1]

| Next exercise | When | What |
| :--- | :--- | :--- |
| Invoice reader on B | November 2026 | Test, then switch for an hour |
| Emergency route past the gateway | January 2027 | With two people and the sealed key |
| Complete exercise | October 2027 | Switch, reduced mode and manual mode on one day |

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

Every activation leaves a record: the time of each step, who decided, the share of answers from B and the samples that were read. The business continuity manager keeps the records for three years. Findings become tasks with an owner and a date, and the open ones are read out at the next exercise. Two are open today, the calculation for a peak Saturday and the test of the invoice reader.

The plan is reviewed each October before the peak, and within ten days after every use of level 2 or 3. Four events trigger an earlier review: a new critical use, a new provider, a change of the gateway's place of operation or a contract that ends. The owners confirm the tolerance of their use every year.

# References

1. DocForge enterprise AI governance examples (2026). *One access, second provider case: illustrative assumptions (cases/one-access-second-provider/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 16.6: Worked Example — Consolidating Five Model Accesses into One*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch16-shared-ai-platform-strategy.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 16.4: Multi-Provider and Portability Strategy*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch16-shared-ai-platform-strategy.qmd
