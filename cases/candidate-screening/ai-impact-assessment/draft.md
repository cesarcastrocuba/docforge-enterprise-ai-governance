---
title: "AI Impact Assessment: Grouping Applications for Stores and Logistics"
subtitle: "Before the ranking that was switched off in August 2025 may return in another form"
doc_type: "ai-impact-assessment"
system: "Candidate screening in the human resources suite"
assessment_id: "AIIA-007"
version: "1.0.0"
status: "Approved"
owner: "Head of recruiting"
role: "deployer"
risk_class: "High-risk"
period: "11 January to 19 November 2027"
frequency: "Every working day, about 125 applications a day"
fria: "voluntary"
decision: "conditional"
decided_by: "AI governance board"
valid_until: "2027-11-19"
language: "en"
date: "2026-11-20"
diagram_style: classic
data:
  parties: "data/parties.csv"
  impacts: "data/impacts.csv"
  measures: "data/measures.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of recruiting"
  reviewers:
    - "AI risk specialist, without a stake in the project"
    - "Data protection officer"
    - "Works council"
    - "Representative for employees with disabilities"
  approvers:
    - "AI governance board"
  history:
    - version: "0.9.0"
      date: "2026-11-13"
      author: "Head of recruiting"
      changes: "Complete draft after the second test; read by the AI risk specialist with one question: what is missing?"
    - version: "1.0.0"
      date: "2026-11-20"
      author: "Head of recruiting"
      changes: "Limits of the test and the effect on the labour market added after that question; decision and conditions of the board"
---

# Summary and Decision {#sec-summary_and_decision}

We receive about 31,000 applications a year for work in stores and logistics. Fourteen recruiters need 23 days on average for a first answer, and good applicants have often taken another job by then [@scr-handbook-13-6]. The system would place each application in one of three groups and show the reason. It gives no score and refuses nobody.

**The benefit** is a first answer in about ten days that says why. **The harm that matters** is a suitable person in the lowest group whom nobody reads. In our test, 46 of the 840 people in that group were suitable [@scr-assumptions]. At our volume this means about 600 people a year. The group is therefore an order of reading and must never become a decision. An order has an effect too: whoever is read last may find the vacancy filled. No file may wait for more than 15 working days, whatever its group.

**Decision of the AI governance board, 20 November 2026: approved until 19 November 2027, for stores and logistics only, under four conditions** [@scr-handbook-13-6]:

1. Applicants are told before they send their application.
2. A person decides on every refusal.
3. Groups of applicants are compared every quarter.
4. Only trained recruiters work with the system.

Vacancies in two of our four languages stay outside the approval until the test has been completed for them, by 26 February 2027 (@sec-languages).

<!-- standards -->

<!-- impact-summary -->

# System and Intended Use {#sec-system_and_use}

The function is part of our human resources suite. A supplier's release activated it in 2025 without our decision, and it had already ordered the applications for two vacancies when a recruiter mentioned it [@scr-handbook-1-6]. It has been off since. This assessment does not ask whether that ranking may return. It asks which design, if any, is acceptable.

The system supports one step: the first reading. It extracts facts from the file, compares them with the requirements stated in the vacancy and proposes a group. "Meets the requirements", "some are unclear" and "requirements missing" are the three names. The recruiter sees the group and the sentence behind it, and decides.

@fig-path shows the way of one application. The system touches it once, and every line that ends in a refusal passes through a person.

```diagram
type: swimlane
id: fig-path
title: "The way of one application"
alt: "The applicant reads the notice and applies. The system converts the file to visible text and checks whether it is readable. If it is readable, it proposes a group with a reason. If not, the file goes to the recruiter without a group. The recruiter reads the file and decides. The applicant receives an answer with the reason and a name, and may ask for a second reading by another recruiter."
lanes:
  - {id: person, label: Applicant}
  - {id: system, label: System}
  - {id: recruiter, label: Recruiter}
steps:
  - {id: apply, lane: person, kind: task, label: "Reads notice, applies", at: 0}
  - {id: readable, lane: system, kind: decision, label: "Readable?", at: 0}
  - {id: group, lane: system, kind: task, label: "Group and reason", at: 1}
  - {id: direct, lane: recruiter, kind: task, label: "File without group", at: 0}
  - {id: read, lane: recruiter, kind: task, label: "Reads and decides", at: 2}
  - {id: answer, lane: person, kind: task, label: "Answer with reason", at: 3}
  - {id: second, lane: recruiter, kind: task, label: "Second reading", at: 4}
flows:
  - {from: apply, to: readable}
  - {from: readable, to: group, label: "yes"}
  - {from: readable, to: direct, label: "no"}
  - {from: direct, to: read}
  - {from: group, to: read}
  - {from: read, to: answer}
  - {from: answer, to: second, label: "on request"}
```

It is **not intended** for office positions, for internal applications, for judging personality or for predicting whether somebody will stay. The supplier's declared purpose covers high-volume recruiting for operational jobs [@scr-assumptions]. We compared four designs.

| Alternative | What it would bring | Assessment |
| :--- | :--- | :--- |
| No AI, simpler form | Shorter reading | Does not solve the volume, but we take the form as well |
| Score from 0 to 100 with order | Fastest | A number looks exact; low scores are never read |
| Check of stated requirements only | Easy to understand | Moderate saving of time |
| Three groups with reasons, no score | Fast, and each group can be explained | Chosen, with the conditions of this assessment |

: Alternatives considered [@scr-handbook-13-6] {#tbl-alternatives}

# Data and Model {#sec-data_and_model}

The supplier trains and hosts the model in the European Union. We do not train it. Training with our own data was ruled out, since a substantial change could make us the provider of a high-risk system [@scr-handbook-11-2].

The supplier's documents call the training data "representative for the European labour market". In April we asked how this had been examined for part-time work in retail, and there was no answer [@scr-handbook-21-2]. The examination that followed led to a changed model. We tested that version, delivered in September [@scr-assumptions].

**Our test** used 2,400 old applications that three experienced recruiters had assessed independently, without seeing any group [@scr-handbook-13-6]. A person counts as suitable when at least two of the three would have invited them. Test T-1 ran in October with the supplier's settings and test T-2 in November with ours. Both grouped all 2,400 files, so that the results can be compared. The 144 files that the system reads badly were then routed to a recruiter in a separate step, as they will be in operation.

The files are pseudonymized, kept apart from recruiting and deleted when the approval ends, because each new release must be tested with them. The people had applied for the same kind of work. They were informed of the test and could object, and DPIA-131 explains why this use is compatible with the first one [@scr-assumptions].

| Result of test T-2 | Files | Suitable according to recruiters |
| :--- | ---: | ---: |
| Meets the requirements | 608 | 73% |
| Some are unclear | 952 | 31% |
| Requirements missing | 840 | 5.5% |

: What the three groups contain [@scr-assumptions] {#tbl-groups}

The top group is good and not perfect. The lowest is mostly right, and wrong for one person in eighteen.

# Deployment Environment {#sec-deployment_environment}

Fourteen recruiters use the system on every working day. On average, about ten new applications a day reach each of them, and in September and October almost three times as many [@scr-assumptions]. The vacancies are written in four languages, two of them still without a test (@sec-languages), and files arrive in many more.

**Is there time to read every file?** Reading one takes about five minutes [@scr-assumptions]. For 31,000 files this is about 2,600 hours a year, or 185 hours per recruiter. On average, it can be done. In the two strong months a recruiter would need more than two hours a day for reading alone. The head of recruiting has therefore reserved two temporary readers for September and October. They receive the same training.

If the system is unavailable, files are read in the order of arrival, as they are today.

# Affected Parties {#sec-affected_parties}

The team spoke with eleven applicants in October, among them two parents returning to work and a person with a visual impairment [@scr-handbook-13-6]. They received 40 euros for their time and a letter on what we changed [@scr-assumptions].

We had expected fear of a machine. Their greatest wish was a quick and honest answer [@scr-handbook-13-6]. One of them said that no answer is also an answer, and the worst one. The parents asked what the system would make of four years at home. We did not know, and that question became the most important test.

<!-- affected-parties -->

# Benefits and Harms {#sec-benefits_and_harms}

Severity is judged from the position of the person. On a scale of money, one wrongly refused applicant costs us nothing [@scr-handbook-13-2]. Here, a lost opportunity is a serious harm. The matrix shows the harms before the measures.

<!-- impact-matrix -->

<!-- impact-table -->

## Two languages are not tested {#sec-languages}

Our vacancies are written in four languages, and about one application in ten answers a vacancy in the two smaller ones. The 2,400 files contain too few of them for a result by language [@scr-assumptions]. Nothing in tests T-1 and T-2 may be read as a statement about these applicants. Until 300 more files have been judged by recruiters who speak the two languages, the function stays off for these vacancies and their files are read in the order of arrival. The date is 26 February 2027, and control F-01 stays "partial" until then. If one of the two languages shows a ratio below 0.80 or a weaker lowest group, it stays without groups.

## What the ratio does and does not prove {#sec-ratio}

The share of applicants with a gap who reached the top group was 0.71 of the share of others. We then switched off the criterion "continuous employment" and changed nothing else for this comparison. The ratio was 0.93 [@scr-handbook-13-6].

| Applicants | Files | Top group, T-1 | Top group, T-2 |
| :--- | ---: | ---: | ---: |
| With a gap of six months or more | 610 | 117 (19.2%) | 146 (23.9%) |
| Without | 1,790 | 485 (27.1%) | 462 (25.8%) |
| **Ratio** | | **0.71** | **0.93** |

: Effect of one criterion [@scr-assumptions] {#tbl-ratio}

The improvement is real, and the number is less exact than it looks. With 610 files, the true ratio may lie between about 0.79 and 1.09 [@scr-assumptions]. The test does not exclude a difference that we would want to examine. This is why the comparison is repeated every quarter with about 7,700 new files.

**Who is overlooked?** The ratio counts who is placed high. Our definition of fairness asks who is missed. Of the 190 suitable applicants with a gap, 14 were in the lowest group (7.4%). Of the 595 others it was 32 (5.4%) [@scr-assumptions]. The difference of two points may be chance, and with these numbers it could also be six. We treat it as an open question and not as a pass.

**Pairs of applications.** We sent 200 pairs through the system that differed in one detail only.

| Changed detail | Pairs | Group changed |
| :--- | ---: | ---: |
| First name and surname (sex and apparent origin) | 80 | 0 |
| Year of birth | 60 | 1 |
| Gap of two years | 60 | 3 |

: Paired applications [@scr-assumptions] {#tbl-pairs}

No change in 80 pairs does not mean no effect: a rate of up to about four in a hundred would fit this result. Pairs also miss what a name does not show, such as a career that is typical of women with children. We do not hold data on origin, religion or health, and this is no proof of equal treatment. A voluntary and separate survey starts in January, with its own notice, as the board of directors has allowed.

**Equal treatment law.** A rule that looks neutral and puts women or older people at a disadvantage needs an objective reason, and in a dispute we may have to show that the procedure was fair [@scr-handbook-11-4]. A gap in employment gives no such reason for work at a till, so the criterion went. Our stop value of 0.80 resembles a rule of thumb from American practice. It is neither proof nor permission [@scr-handbook-14-2], and a ratio of 0.85 can still be unlawful.

# Failures and Foreseeable Misuse {#sec-failures_and_misuse}

| Failure or misuse | How it would happen | What stands against it |
| :--- | :--- | :--- |
| The group becomes the decision | Pressure of time in September; the group is usually right | Opening the file; samples; two temporary readers |
| A vacancy asks for too much | A licence is listed that nobody needs, and the system takes it literally | The recruiter confirms each requirement before publication |
| Hidden text | White words on white ground praise the applicant | Conversion to visible text |
| Another department wants the groups | "Could we use this for promotions?" | Contract and access; a new purpose needs a new assessment |
| A supplier's release changes the function | As in 2025 | Notice 30 days before; test T-2 repeated |

: Failures and misuse considered [@scr-assumptions] {#tbl-failures}

The suite allows several selected applications to be refused in one step. Recruiters use this when a vacancy is withdrawn. The procedure forbids it for all other cases.

# Human Oversight {#sec-human_oversight}

Research on policies that prescribe human oversight has found that people are often unable to perform it [@scr-handbook-14-4]. We therefore checked the five conditions one by one, and we did not assume them.

| Condition | State on 20 November | Open |
| :--- | :--- | :--- |
| Competence | Half a day of training with 30 real files | 14 recruiters by 18 December |
| Information | Reason and sentence stand beside the group | None |
| Time | Enough on average, tight in autumn | Two temporary readers contracted by June |
| Authority | Change of group with one click, no explanation | None |
| Motivation | Target "files per day" removed for this work | Confirmed by the works council |

: Five conditions for oversight [@scr-handbook-14-4] {#tbl-oversight}

Three limits of oversight remain. First, the group is visible in the list before the file is open, because the suite cannot hide it. Our principle asks for the opposite order. The board granted exception AIX-04 for six months [@scr-assumptions]. Second, the suite cannot switch itself off when a value is exceeded. Three people can do it by hand, under exception AIX-05. Third, we expect that recruiters will agree with the groups too easily, and we have not measured it [@scr-handbook-13-6].

# Measures, Governance and Complaints {#sec-measures}

<!-- impact-measures -->

A person who asks for a second reading receives an answer within ten working days from a recruiter who did not handle the file. Nobody has to prove that the system was wrong. If a sample finds a suitable person who was refused, the person is called on the same day if the vacancy is open. Each case goes to the monthly meeting of the recruiting team. The AI risk specialist sees the list.

# Fundamental Rights {#sec-fundamental_rights}

Article 27 of the AI Act does not oblige an ordinary retailer that sorts applications, because we neither provide a public service nor price credit or insurance [@scr-handbook-13-4]. We answered its questions voluntarily. They concern the context of use, which the supplier cannot know. The rights at stake are non-discrimination, the protection of personal data, the freedom to choose an occupation and the integration of people with disabilities.

<!-- fria-map -->

The data protection impact assessment DPIA-131 uses the same description of the system and is not repeated here. It answers one question that this document depends on: when is a group a decision? The Court of Justice held in 2023 that a score is itself an automated decision if the final decision draws strongly on it [@scr-schufa]. In our view, a group that recruiters always follow could fall under the same reasoning. Article 22 of the GDPR would then apply, with its general prohibition and its narrow exceptions. DPIA-131 names the legal basis for the processing itself. Whether Article 22 stays out of the picture depends on a person who truly reads.

The suite still computes an internal value that we do not see. DPIA-131 lists it as personal data, and the supplier must deliver it if an applicant asks for access [@scr-assumptions].

# Residual Impact and Approval {#sec-residual_impact}

What remains, in one sentence: **some suitable applicants will be placed in the lowest group, and the reading of each file and the monthly samples should find them** [@scr-handbook-13-6].

Three harms stay serious after the measures: the overlooked applicant, the recruiter who stops judging and the effect of one suite on many employers. A serious harm can be accepted by the board and by nobody below it [@scr-handbook-13-5]. The board accepted all three until 19 November 2027. It compared them with the present, in which some applicants wait 23 days and others are never read because the vacancy has been filled.

The high-risk duties of the AI Act start on 2 December 2027, two weeks after the approval ends. An amendment of July 2026 moved them from August 2026 [@scr-handbook-11-1] [@scr-omnibus]. The renewal must therefore show that those duties are met. The most important ones for us as deployer are in Articles 26 and 86 [@scr-ai-act]:

- use according to the supplier's instructions, with competent people who have authority to intervene;
- input data that are relevant for the purpose, and logs kept for at least six months;
- information for the works council, the recruiters and the applicants;
- notice to the supplier and the authority if a serious incident occurs;
- an explanation of the individual decision for people who ask.

# Monitoring and Review {#sec-monitoring_and_review}

| Assumption | Measure | Examine | Stop |
| :--- | :--- | :--- | :--- |
| Groups are treated alike | Ratio of top-group shares, each quarter | Below 0.90 | Below 0.80 |
| The lowest group is mostly right | Suitable people in the monthly sample of 60 | More than 5 | More than 8, or more than 16 in a quarter |
| Nobody waits because of a group | Age of the oldest unread file, in working days | More than 10 | More than 15 |
| The answer is quick | Days to the first answer, each month | More than 12 | None |
| Files are readable | Share sent to a recruiter without a group, vacancies in untested languages apart | More than 8% | None |
| A person decides on every refusal | Procedure RP-7; recruiters confirm it each quarter | Any exception | Any systematic exception |

: Assumptions, measures and values [@scr-assumptions] {#tbl-monitoring}

The first quarterly review is in April 2027 and the second in July. The assessment is repeated earlier if the supplier changes the model, if we want to use the system for another kind of job, or if the law changes again.
