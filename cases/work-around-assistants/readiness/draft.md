---
title: "Production Readiness Review: Store Assistant"
subtitle: "From twelve pilot stores to 180, in six steps that can each be refused"
doc_type: "readiness"
service: "Store assistant 1.0: returns, promotions, food safety and cash handling"
review_date: "2026-08-28"
launch_date: "2026-08-31"
decision: "go-with-conditions"
reviewers:
  - "Head of store operations"
  - "Evaluation lead"
  - "Food safety specialist"
  - "Data protection officer"
  - "Works council"
  - "Enterprise AI architect"
language: "en"
date: "2026-08-28"
diagram_style: classic
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Store assistant team"
  reviewers:
    - "Two contact persons from pilot stores, one volunteer and one drawn by lot"
  approvers:
    - "Chief operating officer"
  history:
    - version: "1.0.0"
      date: "2026-08-28"
      author: "Store assistant team"
      changes: "Review after the pilot; decision for step 1 and conditions for each later step"
---

# Summary and Decision {#sec-summary_and_decision}

**Go, with conditions, for step 1: 28 stores on 31 August 2026.** The five steps after it are not approved today. Each one needs the same three answers again, and any of them can stop the introduction.

The store assistant answers questions of store staff about returns, promotions, food safety and cash handling. These four topics cause 70% of the 5,200 calls that regional offices receive every month [@crew-handbook-8-6]. In the pilot, 92% of the sampled answers were correct. Every topic passed its own threshold, food safety in a separate test.

Three things are not finished. Forty-five rules that stores asked for are still missing from the manuals. The quality in the rarest languages is exactly at the limit, on a small sample. And the regional managers will be trained only in the new year.

<!-- standards -->

# Scope and Service Description {#sec-scope_and_service}

| | |
| :--- | :--- |
| **For whom** | About 7,200 employees in 180 stores, many of them part-time or in the evening [@crew-handbook-8-6] |
| **On what** | About six shared handheld devices per store; no personal account [@crew-handbook-8-6] |
| **In which languages** | The language of the question; 23 first languages are spoken in the stores [@crew-handbook-8-6] |
| **From which source** | Operating rules, 1,900 pages, of which four topics are open [@crew-handbook-8-6] |
| **Never** | Allergens from the text of a manual; questions about customers or colleagues; any decision |

: The service in five lines {#tbl-service}

Every answer shows its source. It states the rule in the official language as well, so that a supervisor can check it [@crew-handbook-8-6]. The assistant informs, and it never acts. The franchise stores are not part of this review.

# Review Method {#sec-review_method}

The panel met on 26 and 28 August. It read the results of the pilot, asked four contact persons and tested the devices in one store during the late shift. Each item of the checklist has evidence that a panel member opened. The six pillars of the Well-Architected Framework give the order. The questions about people stand under operational excellence and security, because this introduction will fail there if it fails.

## The pilot {#sec-pilot}

Twelve stores took part from 6 July. Six had volunteered, and six had been drawn by lot [@crew-handbook-8-6]. The panel asked for the difference between the two groups, since volunteers prove little.

| Results of the pilot | Volunteers | Drawn by lot | Both |
| :--- | ---: | ---: | ---: |
| Correct answers in the sample, last week | 93% | 91% | 92% |
| Employees using it in three of four weeks | 64% | 47% | 55% |
| Calls to the regional office, last week compared with June | −44% | −31% | −37% |
| Questions without an answer in the manuals, first weeks | 13% | 15% | 14% |

: Pilot results by group {#tbl-pilot}

The 14% is the finding that changed the plan [@crew-handbook-8-6]. The rest of the table comes from the pilot report [@crew-assumptions]. For the later steps we count on the second column and not on the third.

## The error that the average hid {#sec-languages}

After five weeks, the sample showed 93% correct answers, and three stores had almost stopped asking. One visit explained it. An employee had asked in Romanian, received a fluent answer and found that it said the opposite of the rule. In 36% of the questions, staff use a language other than the official one. For those, the small model was right in 74% of the cases [@crew-systems-4-6].

The assessors had not hidden this. They had marked answers that they could not read as "not assessable", and nobody had looked at that column. The pilot was extended by three weeks. Questions in other languages now go to a larger model, and for the eleven rarest ones the assistant shows the official rule with a simple translation of its key sentence. The result is 92% overall and 90% in the weakest group [@crew-systems-4-6].

Since then, each report begins with the weakest group and with the number of answers nobody assessed.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

Performance passes per topic, which matters more than the average. The thresholds follow the cost of an error: 88% for promotions, 90% for returns and for cash, and 97% for food safety with no dangerous answer [@crew-systems-2-6]. Food safety was closed in the pilot, because its temperature tables had to be repaired first. It opens with step 1, eight weeks after the other topics [@crew-systems-6-6]. The pilot sample therefore proves nothing about it. The food safety specialist assessed the answers to 400 questions that pilot stores had asked on this topic, and 392 were correct [@crew-assumptions].

Cost is the pillar with the surprise. At 0.9 cents per question, the technology costs about 30,000 euros a year at full use, half of its budget [@crew-systems-4-6]. The people cost more: 3,000 hours of training, and 720 hours a month for the contact persons once all stores take part [@crew-handbook-8-6]. Both are in the budget. A proposal that had shown only the technology would have been wrong by a multiple.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

The panel attaches three conditions:

1. **OE-03, missing rules.** The gaps do not block steps 1 and 2, because the assistant says so where a rule is missing and the regional office answers. Step 3 does not start before all 86 rules are signed. An assistant that says "I do not know" too often teaches people to stop asking.
2. **PE-03, rare languages.** Two hundred more answers are assessed by employees who speak these languages, in paid hours, before step 2. Below 90%, these languages receive only the official text and the offer of a call.
3. **RE-03, regional offices.** No position in the regional offices is reduced on the basis of this introduction before a decision about 2027 exists.

OE-05 was discussed longer than its rating suggests. The works council asked for the managers' training before step 1. Store operations answered that 14 regional managers are on leave or in the season's planning until October. The panel accepted the date and rated the risk as medium, because the assistant's log shows nobody's name.

# Six Steps {#sec-steps}

```diagram
type: steps
id: fig-steps
title: "Twelve stores, then six steps of 28"
alt: "Six steps of 28 stores every two weeks: 31 August, 14 September, 28 September, 12 October, 26 October and 9 November 2026. With the twelve pilot stores, they reach 180 stores before the winter peak. Step 3 needs all missing rules."
items:
  - {label: "31 August", text: "Step 1: 40 stores in total"}
  - {label: "14 September", text: "Step 2: 68. Needs the language sample"}
  - {label: "28 September", text: "Step 3: 96. Needs all 86 rules"}
  - {label: "12 October", text: "Step 4: 124"}
  - {label: "26 October", text: "Step 5: 152"}
  - {label: "9 November", text: "Step 6: 180, before the peak"}
```

Each step mixes regions, sizes and languages, and the stores that still wait serve as comparison [@crew-handbook-8-6]. The next step begins only if all three sentences are true [@crew-handbook-8-6]:

- At least 90% of the sampled answers are correct, and every topic passes its threshold.
- No serious error is open.
- The contact persons of the last step agree.

The third sentence is unusual, and it is the one that will be tested. A contact person who says no does not need to prove anything.

**Rollback.** A topic can be blocked on all devices in seven minutes. A store can return to the telephone on the same day, because the regional offices keep their staff.

**What blocks a step.** An open item with high risk and the status "not met" is a no-go. One with the status "partial" needs a condition with a date. Without it, the step does not start.

# Sign-off {#sec-sign_off}

| Role | Decision |
| :--- | :--- |
| Chief operating officer | Go for step 1, with the three conditions |
| Head of store operations | Go; OE-03, OE-05 and RE-03 owned |
| Evaluation lead | Go; PE-03 owned |
| Food safety specialist | Go; may block the topic alone |
| Data protection officer | Go; the log is as agreed |
| Works council | Go for step 1; objection to the date of OE-05 recorded |

: Decisions on 28 August 2026 {#tbl-signoff}

The panel meets again on 11 September for step 2, for thirty minutes, with the same checklist.
