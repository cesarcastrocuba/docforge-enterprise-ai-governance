# Three Groups With Reasons and No Score

2026-11-20
<a id="sec-context"></a>

# Context and Problem Statement

Quillmere receives about 31,000 applications a year for stores and logistics, and 14 recruiters need 23 days on average for a first answer [1]. The human resources suite can rank applications. It did so in 2025 without our decision, and the function has been off since August 2025 [2]. The recruiting team wants it back.

In which form, if any, may the system's opinion reach the person who decides? The form matters more than the quality of the model. A number, an order and a colour each tell a tired person where to stop reading.

The decision covers applications for stores and logistics. Office positions and internal applications stay without the system. Vacancies in two of our four languages stay without it until their test is complete, by 26 February 2027.

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- **A person decides.** Our first AI principle requires a named person who has read the case.
- **The legal limit.** A score is itself an automated decision if the final decision draws strongly on it [3]. Tools that rank people for employment are high-risk under the AI Act, even if a person decides at the end. This is the reading of the Commission's draft guidelines [4].
- **An honest and quick answer.** This was the greatest wish of the applicants [1].
- **A reason that somebody can check.** The recruiter must be able to disagree in seconds, and the applicant must be able to understand it.
- **Volume.** Reading alone takes about 2,600 hours a year [5]. A solution that saves no time will be bypassed.
- **We remain the deployer.** No change to the model and no training with our data [6].

<a id="sec-options"></a>

# Considered Options

- No AI, simpler application form
- Score from 0 to 100 with an order
- Check of stated requirements only
- Three groups with reasons and no score

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Three groups with reasons and no score", because it is the only one that shortens the wait noticeably and still gives the recruiter something to examine. A group with a sentence can be wrong in a way that a person sees. A score of 61 cannot.

The configuration consists of seven settings. Each can be checked in the suite.

| Setting | Value | Reason |
| :--- | :--- | :--- |
| Score | Off, also for administrators | A hidden number finds its way into a report |
| Order inside a group | Date of arrival | Otherwise the order is a score |
| Reason | Requirement and sentence from the file | Recruiter can check it |
| Criterion "continuous employment" | Off | It lowered people with gaps: ratio 0.71 with it, 0.93 without it [1] |
| Conversion to visible text | On | Hidden text lifted 4 of 20 files [1] |
| Unreadable files | To a recruiter, without a group | 6% of files, more often from older applicants [1] |
| Automatic refusal | Off | Principle AIP-01 |

The board approved the use until 19 November 2027, with a notice, a human decision on every refusal, a quarterly comparison and trained recruiters [1].

<a id="sec-consequences"></a>

## Consequences

- Good, because the first answer should arrive in about ten days and can name the missing requirement.
- Good, because the reasons show us our own mistakes, such as a requirement that no store needs.
- Good, because without a score there is no number that invites us to compare people across vacancies.
- Neutral, because the suite still computes a value internally. We do not see it. It is personal data all the same: the supplier must deliver it if an applicant asks for access, and the notice says so.
- Bad, because three groups lose information. Two people at the border of a group may be almost equal, and the recruiter does not learn it.
- Bad, because three groups are still an order, only a coarser one. Whoever is read last may find the vacancy filled. No file may therefore wait for more than 15 working days.
- Bad, because the lowest group carries a message of its own. In the test, 46 of its 840 files were suitable [5].
- Bad, because the test gives no result for two of the four languages of our vacancies. The function is switched on per vacancy, and it stays off for these two until 300 more files have been judged [5].
- Bad, because the group is visible in the list before the file is open. Exception AIX-04 allows this for six months.

<a id="sec-confirmation"></a>

## Confirmation

The HR systems manager compares the seven settings with this record every month and after each release. The evaluation team repeats the test with 2,400 files before a new model version is used. Group shares are compared every quarter, and 60 files a month from the lowest group are read a second time.

The function that refuses several selected files in one step stays available, because withdrawn vacancies need it. Procedure RP-7 forbids it for any other reason.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-no-ai"></a>

## No AI, simpler application form

- Good, because no new harm arises and applicants need eight minutes in place of twenty [5].
- Good, because complete forms shorten reading.
- Bad, because it does not solve the volume: every file is still read in the order of arrival, and the autumn doubles the wait.
- Neutral, because we introduce the form anyway. It is the way in for people whose files the system cannot read.

<a id="sec-option-score"></a>

## Score from 0 to 100 with an order

- Good, because it is fastest and already built.
- Bad, because a number looks exact. In a trial with four recruiters, nobody opened a file below 40 [5].
- Bad, because the reason behind 61 or 64 cannot be explained to an applicant.
- Bad, because an order is a decision about who is read while there is still time.

<a id="sec-option-check"></a>

## Check of stated requirements only

- Good, because it is simple to understand: licence yes or no, weekend yes or no.
- Good, because the risk of unfair patterns is smallest.
- Bad, because the saving is moderate. Experience described in other words is not recognized, and those files need a full reading.

This is our fallback. If the ratio between groups falls below the stop value, the suite can be changed to this mode within a day.

<a id="sec-option-groups"></a>

## Three groups with reasons and no score

- Good, because the recruiter begins with the files most likely to lead to an appointment.
- Good, because each group can be tested against the judgement of experienced recruiters.
- Bad, because its safety depends on what people do with the lowest group.

<a id="sec-more"></a>

# More Information

The impact assessment AIIA-007 holds the evidence, the control matrix the state of the 31 controls and the risk register the open points. The board will look at this decision again when the approval ends, when the supplier can hide the group until a file is open, or when the monthly sample finds more than eight suitable people among sixty.

The decision would be different for ten applications a week, which one person reads in an hour.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.6: Worked Example — Assessing Candidate Screening*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 1.6: Worked Example — Scoping AI Governance for the Retailer*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch01-enterprise-ai-foundations.qmd
3. Court of Justice of the European Union (2023). *Judgment of 7 December 2023, SCHUFA Holding (Scoring), C-634/21, ECLI:EU:C:2023:957*. https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62021CJ0634
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 11.1: The EU AI Act and Its Timeline*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch11-ai-regulatory-landscape.qmd
5. DocForge enterprise AI governance examples (2026). *Candidate screening case: illustrative assumptions (cases/candidate-screening/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 11.2: Roles Along the AI Value Chain*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch11-ai-regulatory-landscape.qmd
