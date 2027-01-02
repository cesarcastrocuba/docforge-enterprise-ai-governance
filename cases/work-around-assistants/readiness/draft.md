# Production Readiness Review: Store Assistant

*From twelve pilot stores to the 180 own stores, in six steps that can each be refused*

2026-08-28
<a id="sec-summary_and_decision"></a>

# Summary and Decision

**Go, with conditions, for step 1: 28 stores on 31 August 2026.** The five steps after it are not approved today. Each one needs the same three answers again, and any of them can stop the introduction.

The store assistant answers questions of store staff about returns, promotions, food safety and cash handling. These four topics cause 70% of the 5,200 calls that regional offices receive every month [1]. In the pilot, 92% of the sampled answers were correct. Every topic passed its own threshold, food safety in a separate test.

Three things are not finished. Forty-five rules that stores asked for are still missing from the manuals. The quality in the rarest languages is exactly at the limit, on a small sample. And the regional managers will be trained only in the new year.

This document follows [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and [Google SRE production readiness review](https://sre.google/sre-book/evolving-sre-engagement-model/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_service"></a>

# Scope and Service Description

<a id="tbl-service"></a>**Table 1.** The service in five lines

| | |
| :--- | :--- |
| **For whom** | The staff of the 180 own stores, most of the retailer's 7,200 employees, many of them part-time or in the evening [1]. The 40 acquired stores follow after the winter freeze [2] |
| **On what** | About six shared handheld devices per store; no personal account [1] |
| **In which languages** | The language of the question; 23 first languages are spoken in the stores [1] |
| **From which source** | Operating rules, 1,900 pages, of which four topics are open [1] |
| **Never** | Allergens from the text of a manual; questions about customers or colleagues; any decision |

Every answer shows its source. It states the rule in the official language as well, so that a supervisor can check it [1]. The assistant informs, and it never acts. The franchise stores are not part of this review.

<a id="sec-review_method"></a>

# Review Method

The panel met on 26 and 28 August. It read the results of the pilot, asked four contact persons and tested the devices in one store during the late shift. Each item of the checklist has evidence that a panel member opened. The six pillars of the Well-Architected Framework give the order. The questions about people stand under operational excellence and security, because this introduction will fail there if it fails.

<a id="sec-pilot"></a>

## The pilot

Twelve stores took part from 6 July. Six had volunteered, and six had been drawn by lot [1]. The panel asked for the difference between the two groups, since volunteers prove little.

<a id="tbl-pilot"></a>**Table 2.** Pilot results by group

| Results of the pilot | Volunteers | Drawn by lot | Both |
| :--- | ---: | ---: | ---: |
| Correct answers in the sample, last week | 93% | 91% | 92% |
| Employees using it in three of four weeks | 64% | 47% | 55% |
| Calls to the regional office, last week compared with June | −44% | −31% | −37% |
| Questions without an answer in the manuals, first weeks | 13% | 15% | 14% |

The 14% is the finding that changed the plan [1]. The rest of the table comes from the pilot report [2]. For the later steps we count on the second column and not on the third.

<a id="sec-languages"></a>

## The error that the average hid

After five weeks, the sample showed 93% correct answers, and three stores had almost stopped asking. One visit explained it. An employee had asked in Romanian, received a fluent answer and found that it said the opposite of the rule. In 36% of the questions, staff use a language other than the official one. For those, the small model was right in 74% of the cases [3].

The assessors had not hidden this. They had marked answers that they could not read as "not assessable", and nobody had looked at that column. The pilot was extended by three weeks. Questions in other languages now go to a larger model, and for the eleven rarest ones the assistant shows the official rule with a simple translation of its key sentence. The result is 92% overall and 90% in the weakest group [3].

Since then, each report begins with the weakest group and with the number of answers nobody assessed.

<a id="sec-results_by_pillar"></a>

# Results by Pillar

<a id="tbl-readiness-summary"></a>**Table 3.** Results by pillar

| Pillar | Items | Met | Partial | Not met | % met |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Operational excellence | 5 | 3 | 1 | 1 | 60.0% |
| Security | 4 | 4 | 0 | 0 | 100.0% |
| Reliability | 3 | 2 | 1 | 0 | 66.7% |
| Performance efficiency | 5 | 4 | 1 | 0 | 80.0% |
| Cost optimization | 2 | 2 | 0 | 0 | 100.0% |
| Sustainability | 1 | 1 | 0 | 0 | 100.0% |
| **Total** | **20** | **16** | **3** | **1** | **80.0%** |

Performance passes per topic, which matters more than the average. The thresholds follow the cost of an error: 88% for promotions, 90% for returns and for cash, and 97% for food safety with no dangerous answer [4]. Food safety was closed in the pilot, because its temperature tables had to be repaired first. It opens with step 1, eight weeks after the other topics [5]. The pilot sample therefore proves nothing about it. The food safety specialist assessed the answers to 400 questions that pilot stores had asked on this topic, and 392 were correct [2].

Cost is the pillar with the surprise. At 0.9 cents per question, the technology costs about 30,000 euros a year at full use, half of its budget [3]. The people cost more: 3,000 hours of training, and 720 hours a month for the contact persons once all stores take part [1]. Both are in the budget.

<a id="sec-open_items"></a>

# Open Items and Conditions

<a id="tbl-readiness-open-items"></a>**Table 4.** Open items and conditions

| ID | Pillar | Question | Status | Risk | Owner | Due |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| OE-03 | Operational excellence | Do the manuals answer the questions that stores ask? | Partial | High | Store operations | 2026-09-25 |
| PE-03 | Performance efficiency | Is the weakest language group at 90% or more? | Partial | High | Evaluation lead | 2026-09-11 |
| OE-05 | Operational excellence | Are regional managers trained in what the assistant may and may not be used for? | Not met | Medium | Head of store operations | 2027-01-29 |
| RE-03 | Reliability | Can the regional offices still answer if the assistant is switched off after a step? | Partial | Medium | Head of store operations | 2026-11-30 |

The panel attaches three conditions:

1. **OE-03, missing rules.** The gaps do not block steps 1 and 2, because the assistant says so where a rule is missing and the regional office answers. Step 3 does not start before all 86 rules are signed.
2. **PE-03, rare languages.** Two hundred more answers are assessed by employees who speak these languages, in paid hours, before step 2. Below 90%, these languages receive only the official text and the offer of a call.
3. **RE-03, regional offices.** No position in the regional offices is reduced on the basis of this introduction before a decision about 2027 exists.

OE-05 was discussed longer than its rating suggests. The works council asked for the managers' training before step 1. Store operations answered that 14 regional managers are on leave or in the season's planning until October. The panel accepted the date and rated the risk as medium, because the assistant's log shows nobody's name.

<a id="sec-steps"></a>

# Six Steps

<a id="fig-steps"></a>

![Six steps of 28 stores every two weeks: 31 August, 14 September, 28 September, 12 October, 26 October and 9 November 2026. With the twelve pilot stores, they reach the 180 own stores before the winter peak. Step 3 needs all missing rules.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: Twelve stores, then six steps of 28

Each step mixes regions, sizes and languages, and the stores that still wait serve as comparison [1]. The next step begins only if all three sentences are true [1]:

- At least 90% of the sampled answers are correct, and every topic passes its threshold.
- No serious error is open.
- The contact persons of the last step agree.

A contact person who says no does not need to prove anything.

**Rollback.** A topic can be blocked on all devices in seven minutes. A store can return to the telephone on the same day, because the regional offices keep their staff.

**What blocks a step.** An open item with high risk and the status "not met" is a no-go. One with the status "partial" needs a condition with a date. Without it, the step does not start.

<a id="sec-sign_off"></a>

# Sign-off

<a id="tbl-signoff"></a>**Table 5.** Decisions on 28 August 2026

| Role | Decision |
| :--- | :--- |
| Chief operating officer | Go for step 1, with the three conditions |
| Head of store operations | Go; OE-03, OE-05 and RE-03 owned |
| Evaluation lead | Go; PE-03 owned |
| Food safety specialist | Go; may block the topic alone |
| Data protection officer | Go; the log is as agreed |
| Works council | Go for step 1; objection to the date of OE-05 recorded |

The panel meets again on 11 September for step 2, for thirty minutes, with the same checklist.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 8.6: Worked Example — Rolling Out an Assistant to Store Staff*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch08-workforce-skills-and-change.qmd
2. DocForge enterprise AI governance examples (2026). *Work around assistants case: illustrative assumptions (cases/work-around-assistants/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 4.6: Worked Example — Choosing Models for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch04-model-selection-and-sourcing.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 2.6: Worked Example — Requirements for the Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch02-framing-the-problem-and-requirements.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 6.6: Worked Example — Retrieval for Store Procedures*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.qmd
