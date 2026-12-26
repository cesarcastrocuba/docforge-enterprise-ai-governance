# AI Impact Assessment: Grouping Applications for Stores and Logistics

*Before the ranking that was switched off in August 2025 may return in another form*

2026-11-20
<a id="sec-summary_and_decision"></a>

# Summary and Decision

We receive about 31,000 applications a year for work in stores and logistics. Fourteen recruiters need 23 days on average for a first answer, and good applicants have often taken another job by then [1]. The system would place each application in one of three groups and show the reason. It gives no score and refuses nobody.

**The benefit** is a first answer in about ten days that says why. **The harm that matters** is a suitable person in the lowest group whom nobody reads. In our test, 46 of the 840 people in that group were suitable [2]. At our volume this means about 600 people a year. The group is therefore an order of reading and must never become a decision. An order has an effect too: whoever is read last may find the vacancy filled. No file may wait for more than 15 working days, whatever its group.

**Decision of the AI governance board, 20 November 2026: approved until 19 November 2027, for stores and logistics only, under four conditions** [1]:

1. Applicants are told before they send their application.
2. A person decides on every refusal.
3. Groups of applicants are compared every quarter.
4. Only trained recruiters work with the system.

Vacancies in two of our four languages stay outside the approval until the test has been completed for them, by 26 February 2027 ([Two languages are not tested](#sec-languages)).

This document follows [ISO/IEC 42005:2025 (clause 6)](https://www.iso.org/standard/42005) and [Regulation (EU) 2024/1689 (AI Act), Article 27](https://eur-lex.europa.eu/eli/reg/2024/1689/oj). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-impact-summary"></a>**Table 1.** Benefits and harms by category

| Category | Benefits | Harms | Worst harm | After the measures |
| :--- | ---: | ---: | :--- | :--- |
| Opportunity | 1 | 1 | Noticeable | Slight |
| Fairness | 0 | 4 | Serious | Serious |
| Autonomy | 1 | 2 | Serious | Serious |
| Privacy | 0 | 1 | Serious | Slight |
| Dignity | 1 | 0 | — | — |
| Society and environment | 0 | 1 | Serious | Serious |

<a id="sec-system_and_use"></a>

# System and Intended Use

The function is part of our human resources suite. A supplier's release activated it in 2025 without our decision, and it had already ordered the applications for two vacancies when a recruiter mentioned it [3]. It has been off since. This assessment does not ask whether that ranking may return. It asks which design, if any, is acceptable.

The system supports one step: the first reading. It extracts facts from the file, compares them with the requirements stated in the vacancy and proposes a group. "Meets the requirements", "some are unclear" and "requirements missing" are the three names. The recruiter sees the group and the sentence behind it, and decides.

[Figure 1](#fig-path) shows the way of one application. The system touches it once, and every line that ends in a refusal passes through a person.

<a id="fig-path"></a>

![The applicant reads the notice and applies. The system converts the file to visible text and checks whether it is readable. If it is readable, it proposes a group with a reason. If not, the file goes to the recruiter without a group. The recruiter reads the file and decides. The applicant receives an answer with the reason and a name, and may ask for a second reading by another recruiter.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: The way of one application

It is **not intended** for office positions, for internal applications, for judging personality or for predicting whether somebody will stay. The supplier's declared purpose covers high-volume recruiting for operational jobs [2]. We compared four designs.

<a id="tbl-alternatives"></a>**Table 2.** Alternatives considered [1]

| Alternative | What it would bring | Assessment |
| :--- | :--- | :--- |
| No AI, simpler form | Shorter reading | Does not solve the volume, but we take the form as well |
| Score from 0 to 100 with order | Fastest | A number looks exact; low scores are never read |
| Check of stated requirements only | Easy to understand | Moderate saving of time |
| Three groups with reasons, no score | Fast, and each group can be explained | Chosen, with the conditions of this assessment |

<a id="sec-data_and_model"></a>

# Data and Model

The supplier trains and hosts the model in the European Union. We do not train it. Training with our own data was ruled out, since a substantial change could make us the provider of a high-risk system [4].

The supplier's documents call the training data "representative for the European labour market". In April we asked how this had been examined for part-time work in retail, and there was no answer [5]. The examination that followed led to a changed model. We tested that version, delivered in September [2].

**Our test** used 2,400 old applications that three experienced recruiters had assessed independently, without seeing any group [1]. A person counts as suitable when at least two of the three would have invited them. Test T-1 ran in October with the supplier's settings and test T-2 in November with ours. Both grouped all 2,400 files, so that the results can be compared. The 144 files that the system reads badly were then routed to a recruiter in a separate step, as they will be in operation.

The files are pseudonymized, kept apart from recruiting and deleted when the approval ends, because each new release must be tested with them. The people had applied for the same kind of work. They were informed of the test and could object, and DPIA-131 explains why this use is compatible with the first one [2].

<a id="tbl-groups"></a>**Table 3.** What the three groups contain [2]

| Result of test T-2 | Files | Suitable according to recruiters |
| :--- | ---: | ---: |
| Meets the requirements | 608 | 73% |
| Some are unclear | 952 | 31% |
| Requirements missing | 840 | 5.5% |

The top group is good and not perfect. The lowest is mostly right, and wrong for one person in eighteen.

<a id="sec-deployment_environment"></a>

# Deployment Environment

Fourteen recruiters use the system on every working day. On average, about ten new applications a day reach each of them, and in September and October almost three times as many [2]. The vacancies are written in four languages, two of them still without a test ([Two languages are not tested](#sec-languages)), and files arrive in many more.

**Is there time to read every file?** Reading one takes about five minutes [2]. For 31,000 files this is about 2,600 hours a year, or 185 hours per recruiter. On average, it can be done. In the two strong months a recruiter would need more than two hours a day for reading alone. The head of recruiting has therefore reserved two temporary readers for September and October. They receive the same training.

If the system is unavailable, files are read in the order of arrival, as they are today.

<a id="sec-affected_parties"></a>

# Affected Parties

The team spoke with eleven applicants in October, among them two parents returning to work and a person with a visual impairment [1]. They received 40 euros for their time and a letter on what we changed [2].

We had expected fear of a machine. Their greatest wish was a quick and honest answer [1]. One of them said that no answer is also an answer, and the worst one. The parents asked what the system would make of four years at home. We did not know, and that question became the most important test.

<a id="tbl-affected-parties"></a>**Table 4.** Affected parties

| ID | Group | Relation to the system | Size | Vulnerable | How it can object |
| :--- | :--- | :--- | :--- | :--- | :--- |
| P-01 | Applicants for work in stores and logistics | Is assessed or addressed by it | About 31,000 a year | Yes | Reply names a person; second reading on request within ten working days |
| P-02 | Applicants with a gap in employment of six months or more | Is assessed or addressed by it | One in four in our test, about 7,900 a year | Yes | As above; the gap needs no justification |
| P-03 | Applicants whose file the system reads badly | Is assessed or addressed by it | 6% in our test, about 1,860 a year; more often older people | Yes | File goes to a recruiter without the system; form or telephone as alternative |
| P-04 | Applicants with a disability | Is assessed or addressed by it | Not known; we do not ask | Yes | Accessible form, telephone, representative for employees with disabilities |
| P-05 | Recruiters | Uses the system | 14 | No | Change a group with one click; monthly meeting; works council |
| P-06 | People who do not apply online | Cannot use it or is missing from its data | Not known | Yes | Application in the store on paper or by telephone; read without the system |
| P-07 | Store managers and their teams | Is affected indirectly | 180 stores and the logistics sites | No | Feedback on each appointment to the recruiting team |
| P-08 | The labour market in our regions | Society or the environment | Many employers use the same suite | No | None directly; our results go to the supplier each quarter |

<a id="sec-benefits_and_harms"></a>

# Benefits and Harms

Severity is judged from the position of the person. On a scale of money, one wrongly refused applicant costs us nothing [6]. Here, a lost opportunity is a serious harm. The matrix shows the harms before the measures.

<a id="tbl-impact-matrix"></a>**Table 5.** Harms before the measures, by severity and likelihood

| Severity | Rare | Possible | Likely | Frequent |
| :--- | :---: | :---: | :---: | :---: |
| Severe | — | — | — | — |
| Serious | I-09 | I-11 | I-04, I-06, I-10 | I-05 |
| Noticeable | — | I-07, I-12 | — | I-08 |
| Slight | — | — | — | — |

<a id="tbl-impacts"></a>**Table 6.** Impacts on people and society

| ID | Effect | Category | Parties | Impact | Severity | Likelihood | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| I-04 | Harm | Fairness | P-01 | A suitable person stands in the lowest group and is refused without a real reading | Serious | Likely | Test T-2: three recruiters found 46 suitable people among the 840 files of the lowest group |
| I-05 | Harm | Fairness | P-02 | A gap in employment lowers the group of people who cared for children or parents | Serious | Frequent | Test T-1: share in the top group 0.71 of that of other applicants |
| I-06 | Harm | Fairness | P-03, P-04 | An unusual format is read badly and a complete application looks incomplete | Serious | Likely | Test T-1: 144 of 2,400 files, more often from older applicants |
| I-09 | Harm | Privacy | P-01 | Files are used to train the supplier's model or for another purpose in the company | Serious | Rare | Contract review of October 2026 |
| I-10 | Harm | Autonomy | P-05, P-01 | Recruiters stop judging because the group is usually right | Serious | Likely | Expected from research; not yet measured at our company |
| I-11 | Harm | Society and environment | P-08 | The same suite sorts out the same people at many employers | Serious | Possible | Supplier's list of customers; no study known to us |
| I-07 | Harm | Fairness | P-01 | Hidden text lifts a manipulated application above honest ones | Noticeable | Possible | Test T-1: 4 of 20 manipulated files rose by one group |
| I-08 | Harm | Autonomy | P-01 | People do not know that a system took part and cannot object | Noticeable | Frequent | No notice on the career page before this assessment |
| I-12 | Harm | Opportunity | P-06, P-04 | Whoever cannot use the online form waits longer than the others | Noticeable | Possible | Conversation with an applicant with a visual impairment |
| I-01 | Benefit | Opportunity | P-01, P-07 | A first answer arrives in about ten days and not in 23, before another employer has hired the person | Serious | Likely | Estimate from the reading times in test T-1; to be measured from January 2027 |
| I-02 | Benefit | Dignity | P-01 | A refusal names the missing requirement, so the person can correct it or apply elsewhere | Noticeable | Likely | Nine of eleven applicants asked for this in October 2026 |
| I-03 | Benefit | Autonomy | P-05 | Recruiters spend their time on files that need judgement | Noticeable | Likely | Work study with four recruiters, October 2026 |

<a id="sec-languages"></a>

## Two languages are not tested

Our vacancies are written in four languages, and about one application in ten answers a vacancy in the two smaller ones. The 2,400 files contain too few of them for a result by language [2]. Nothing in tests T-1 and T-2 may be read as a statement about these applicants. Until 300 more files have been judged by recruiters who speak the two languages, the function stays off for these vacancies and their files are read in the order of arrival. The date is 26 February 2027, and control F-01 stays "partial" until then. If one of the two languages shows a ratio below 0.80 or a weaker lowest group, it stays without groups.

<a id="sec-ratio"></a>

## What the ratio does and does not prove

The share of applicants with a gap who reached the top group was 0.71 of the share of others. We then switched off the criterion "continuous employment" and changed nothing else for this comparison. The ratio was 0.93 [1].

<a id="tbl-ratio"></a>**Table 7.** Effect of one criterion [2]

| Applicants | Files | Top group, T-1 | Top group, T-2 |
| :--- | ---: | ---: | ---: |
| With a gap of six months or more | 610 | 117 (19.2%) | 146 (23.9%) |
| Without | 1,790 | 485 (27.1%) | 462 (25.8%) |
| **Ratio** | | **0.71** | **0.93** |

The improvement is real, and the number is less exact than it looks. With 610 files, the true ratio may lie between about 0.79 and 1.09 [2]. The test does not exclude a difference that we would want to examine. This is why the comparison is repeated every quarter with about 7,700 new files.

**Who is overlooked?** The ratio counts who is placed high. Our definition of fairness asks who is missed. Of the 190 suitable applicants with a gap, 14 were in the lowest group (7.4%). Of the 595 others it was 32 (5.4%) [2]. The difference of two points may be chance, and with these numbers it could also be six. We treat it as an open question and not as a pass.

**Pairs of applications.** We sent 200 pairs through the system that differed in one detail only.

<a id="tbl-pairs"></a>**Table 8.** Paired applications [2]

| Changed detail | Pairs | Group changed |
| :--- | ---: | ---: |
| First name and surname (sex and apparent origin) | 80 | 0 |
| Year of birth | 60 | 1 |
| Gap of two years | 60 | 3 |

No change in 80 pairs does not mean no effect: a rate of up to about four in a hundred would fit this result. Pairs also miss what a name does not show, such as a career that is typical of women with children. We do not hold data on origin, religion or health, and this is no proof of equal treatment. A voluntary and separate survey starts in January, with its own notice, as the board of directors has allowed.

**Equal treatment law.** A rule that looks neutral and puts women or older people at a disadvantage needs an objective reason, and in a dispute we may have to show that the procedure was fair [7]. A gap in employment gives no such reason for work at a till, so the criterion went. Our stop value of 0.80 resembles a rule of thumb from American practice. It is neither proof nor permission [8], and a ratio of 0.85 can still be unlawful.

<a id="sec-failures_and_misuse"></a>

# Failures and Foreseeable Misuse

<a id="tbl-failures"></a>**Table 9.** Failures and misuse considered [2]

| Failure or misuse | How it would happen | What stands against it |
| :--- | :--- | :--- |
| The group becomes the decision | Pressure of time in September; the group is usually right | Opening the file; samples; two temporary readers |
| A vacancy asks for too much | A licence is listed that nobody needs, and the system takes it literally | The recruiter confirms each requirement before publication |
| Hidden text | White words on white ground praise the applicant | Conversion to visible text |
| Another department wants the groups | "Could we use this for promotions?" | Contract and access; a new purpose needs a new assessment |
| A supplier's release changes the function | As in 2025 | Notice 30 days before; test T-2 repeated |

The suite allows several selected applications to be refused in one step. Recruiters use this when a vacancy is withdrawn. The procedure forbids it for all other cases.

<a id="sec-human_oversight"></a>

# Human Oversight

Research on policies that prescribe human oversight has found that people are often unable to perform it [9]. We therefore checked the five conditions one by one, and we did not assume them.

<a id="tbl-oversight"></a>**Table 10.** Five conditions for oversight [9]

| Condition | State on 20 November | Open |
| :--- | :--- | :--- |
| Competence | Half a day of training with 30 real files | 14 recruiters by 18 December |
| Information | Reason and sentence stand beside the group | None |
| Time | Enough on average, tight in autumn | Two temporary readers contracted by June |
| Authority | Change of group with one click, no explanation | None |
| Motivation | Target "files per day" removed for this work | Confirmed by the works council |

Three limits of oversight remain. First, the group is visible in the list before the file is open, because the suite cannot hide it. Our principle asks for the opposite order. The board granted exception AIX-04 for six months [2]. Second, the suite cannot switch itself off when a value is exceeded. Three people can do it by hand, under exception AIX-05. Third, we expect that recruiters will agree with the groups too easily, and we have not measured it [1].

<a id="sec-measures"></a>

# Measures, Governance and Complaints

<a id="tbl-impact-measures"></a>**Table 11.** Measures and their evidence

| ID | Measure | Kind | Impacts | Owner | Status | Due | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| M-01 | No score, no order inside a group and no automatic refusal; the reason stands beside the group | Avoid | I-04, I-10 | Head of recruiting | Tested | — | Configuration check of 4 November 2026 |
| M-02 | Criterion 'continuous employment' switched off | Avoid | I-05, I-11 | Head of recruiting | Tested | — | Test T-2: ratio 0.93 after 0.71 |
| M-03 | Files are converted to visible text before the system reads them | Technical | I-07 | HR systems manager | Tested | — | Test T-2: 0 of 20 manipulated files rose |
| M-04 | Files that cannot be read reliably go to a recruiter without a group | Technical | I-06 | HR systems manager | Tested | — | Separate routing step after test T-2: all 144 files |
| M-05 | A trained recruiter opens the file before every refusal | Human oversight | I-04, I-10 | Head of recruiting | Planned | 2027-01-08 | Procedure RP-7, training in December |
| M-06 | Sixty files a month from the lowest group, drawn at random, are read a second time | Organisational | I-04, I-10 | Head of recruiting | Planned | 2027-01-29 | Sampling plan |
| M-07 | Comparison of groups each quarter with a value to examine and a value to stop | Organisational | I-05, I-11 | AI risk specialist | Planned | 2027-04-23 | Method note F-1 |
| M-08 | Notice before the application is sent; the refusal names the reason, the part the system played and a person | Information and training | I-08 | Head of recruiting | Planned | 2027-01-08 | Text understood by nine of eleven applicants |
| M-09 | Contract excludes training with our files; processing in the EU; access for the recruiting team only | Technical | I-09 | HR systems manager | In place | — | Contract amendment of 30 October 2026; access list |
| M-10 | Accessible short form, also by telephone and on paper in the store | Organisational | I-06, I-12 | Head of recruiting | Planned | 2027-01-08 | Form tested with a screen reader |
| M-11 | Vacancies in the two languages without a test result run without groups until 300 more files have been judged | Avoid | I-04 | AI risk specialist | Planned | 2027-02-26 | Function switched on per vacancy; control F-01 |

A person who asks for a second reading receives an answer within ten working days from a recruiter who did not handle the file. Nobody has to prove that the system was wrong. If a sample finds a suitable person who was refused, the person is called on the same day if the vacancy is open. Each case goes to the monthly meeting of the recruiting team. The AI risk specialist sees the list.

<a id="sec-fundamental_rights"></a>

# Fundamental Rights

Article 27 of the AI Act does not oblige an ordinary retailer that sorts applications, because we neither provide a public service nor price credit or insurance [10]. We answered its questions voluntarily. They concern the context of use, which the supplier cannot know. The rights at stake are non-discrimination, the protection of personal data, the freedom to choose an occupation and the integration of people with disabilities.

<a id="tbl-fria-map"></a>**Table 12.** The points of Article 27(1) of the AI Act in this document

| Article 27(1) | Content | Answered in |
| :--- | :--- | :--- |
| (a) | The deployer's processes in which the system is used | [System and Intended Use](#sec-system_and_use) |
| (b) | The period and frequency of use | 11 January to 19 November 2027; Every working day, about 125 applications a day |
| (c) | The categories of persons and groups likely to be affected | [Affected Parties](#sec-affected_parties) |
| (d) | The specific risks of harm to them | [Benefits and Harms](#sec-benefits_and_harms) |
| (e) | How human oversight is carried out | [Human Oversight](#sec-human_oversight) |
| (f) | What is done if the risks materialise, with governance and complaints | [Measures, Governance and Complaints](#sec-measures) |

The data protection impact assessment DPIA-131 uses the same description of the system and is not repeated here. It answers one question that this document depends on: when is a group a decision? The Court of Justice held in 2023 that a score is itself an automated decision if the final decision draws strongly on it [11]. In our view, a group that recruiters always follow could fall under the same reasoning. Article 22 of the GDPR would then apply, with its general prohibition and its narrow exceptions. DPIA-131 names the legal basis for the processing itself. Whether Article 22 stays out of the picture depends on a person who truly reads.

The suite still computes an internal value that we do not see. DPIA-131 lists it as personal data, and the supplier must deliver it if an applicant asks for access [2].

<a id="sec-residual_impact"></a>

# Residual Impact and Approval

What remains, in one sentence: **some suitable applicants will be placed in the lowest group, and the reading of each file and the monthly samples should find them** [1].

Three harms stay serious after the measures: the overlooked applicant, the recruiter who stops judging and the effect of one suite on many employers. A serious harm can be accepted by the board and by nobody below it [12]. The board accepted all three until 19 November 2027. It compared them with the present, in which some applicants wait 23 days and others are never read because the vacancy has been filled.

The high-risk duties of the AI Act start on 2 December 2027, two weeks after the approval ends. An amendment of July 2026 moved them from August 2026 [13] [14]. The renewal must therefore show that those duties are met. The most important ones for us as deployer are in Articles 26 and 86 [15]:

- use according to the supplier's instructions, with competent people who have authority to intervene;
- input data that are relevant for the purpose, and logs kept for at least six months;
- information for the works council, the recruiters and the applicants;
- notice to the supplier and the authority if a serious incident occurs;
- an explanation of the individual decision for people who ask.

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

<a id="tbl-monitoring"></a>**Table 13.** Assumptions, measures and values [2]

| Assumption | Measure | Examine | Stop |
| :--- | :--- | :--- | :--- |
| Groups are treated alike | Ratio of top-group shares, each quarter | Below 0.90 | Below 0.80 |
| The lowest group is mostly right | Suitable people in the monthly sample of 60 | More than 5 | More than 8, or more than 16 in a quarter |
| Nobody waits because of a group | Age of the oldest unread file, in working days | More than 10 | More than 15 |
| The answer is quick | Days to the first answer, each month | More than 12 | None |
| Files are readable | Share sent to a recruiter without a group, vacancies in untested languages apart | More than 8% | None |
| A person decides on every refusal | Procedure RP-7; recruiters confirm it each quarter | Any exception | Any systematic exception |

The first quarterly review is in April 2027 and the second in July. The assessment is repeated earlier if the supplier changes the model, if we want to use the system for another kind of job, or if the law changes again.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.6: Worked Example — Assessing Candidate Screening*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
2. DocForge enterprise AI governance examples (2026). *Candidate screening case: illustrative assumptions (cases/candidate-screening/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 1.6: Worked Example — Scoping AI Governance for the Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch01-enterprise-ai-foundations.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 11.2: Roles Along the AI Value Chain*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch11-ai-regulatory-landscape.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 21.2: Conformity Assessment*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch21-assurance-audit-and-certification.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.2: Risk Assessment with ISO/IEC 23894 and NIST*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 11.4: Liability, Consumer and Sector Rules*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch11-ai-regulatory-landscape.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 14.2: Fairness and Bias Controls*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch14-responsible-ai-policies-and-controls.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 14.4: Human Oversight That Works*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch14-responsible-ai-policies-and-controls.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.4: Fundamental Rights and Data Protection Assessments*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
11. Court of Justice of the European Union (2023). *Judgment of 7 December 2023, SCHUFA Holding (Scoring), C-634/21, ECLI:EU:C:2023:957*. https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62021CJ0634
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.5: Treatment, Acceptance and Residual Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 11.1: The EU AI Act and Its Timeline*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch11-ai-regulatory-landscape.qmd
14. European Union (2026). *Regulation (EU) 2026/1744 of 8 July 2026 amending Regulations (EU) 2024/1689, (EU) 2018/1139 and (EU) 2023/1230 (Digital Omnibus on AI)*. https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202601744
15. European Union (2024). *Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), Articles 26 and 86*. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
