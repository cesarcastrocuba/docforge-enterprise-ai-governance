# An opinion about 31,000 applicants

This is the brief the head of recruiting, the AI risk specialist and the enterprise AI architect work
from. Facts marked *(handbook 13.6)* or similar come from the section of the *Enterprise AI
Governance Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

In August 2025, a recruiter at Quillmere Retail Group mentioned that applicants now arrived with a
score. The supplier of the human resources suite had activated a ranking in a regular release
*(handbook 1.6)*. The function was switched off. The register of AI uses, told in *From 12 known uses
to 47, and a strategy on one page*, lists it as one of two high-risk uses.

A year later, the recruiting team wants it back.

## 2. Business context and drivers

- **People who wait.** The retailer receives about 31,000 applications a year for stores and
  logistics. Its 14 recruiters need 23 days on average for a first answer, and good applicants have
  often accepted another job *(handbook 13.6)*.
- **A law with moved dates.** The high-risk duties of the AI Act for employment apply from
  2 December 2027. Data protection and equal treatment law apply today *(handbook 11.1)*.
- **A rule of the board.** The first AI principle says that a decision on hiring is taken by a named
  person who has read the case.

## 3. Current state

| Area | September 2026 |
| --- | --- |
| Ranking function | Off since August 2025 *(handbook 1.6)* |
| First answer to an applicant | 23 days on average *(handbook 13.6)* |
| Offers accepted | 61% *(handbook 13.6)* |
| Project | Stopped in July because "everything has been postponed", resumed in September *(handbook 11.1)* |
| Supplier's evidence for part-time work in retail | None when first asked *(handbook 21.2)* |
| Control set | 31 controls for high-risk uses, never yet applied completely *(first application assumed)* |

## 4. The problem

*May a system have an opinion about people who apply for work, and in which form can that opinion
reach a recruiter without becoming the decision?*

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Answer quickly | Average days to a first answer | 23 | 10 *(target assumed)* |
| Win the people we want | Share of offers accepted | 61% | 68% *(target assumed)* |
| Treat groups alike | Ratio of shares in the top group | 0.71 in the first test | At least 0.90 *(target assumed)* |
| Leave the decision with a person | Refusals after a file was opened | Not known | All *(handbook 13.6)* |

## 6. Scope

**In scope:** applications for stores and logistics; the function of the suite, its settings and its
supplier; the work of the recruiters; approval for twelve months.

**Out of scope:** office positions, internal applications, the data protection impact assessment
itself, and the second high-risk use in the same suite.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| AI governance board | One defensible decision | Approves, with conditions and an end date (A) |
| Head of recruiting | Quick answers, good people | Owns the use (R) |
| Recruiters | Work that needs judgement | Decide on each application (R) |
| Applicants | A quick and honest answer | Heard before the design; may ask for a second reading (C) |
| AI risk specialist | Evidence and not intentions | Reviews without a stake in the project (C) |
| Data protection officer, works council | Lawful processing, fair work | Consulted before the decision (C) |
| Supplier | One product for all customers | Informed; bound by the contract (I) |

## 8. Requirements

1. Say what the system does to applicants, good and bad, before deciding.
2. Choose the form in which its result reaches the recruiter, and record why.
3. Show which controls work before the first use and which do not.
4. List what could go wrong during the approval, with owners, and what the approval assumes.

## 9. Constraints

- The board gives the team eight weeks *(handbook 13.6)*.
- The model is not trained with the retailer's own data *(handbook 13.6)*.
- An approval lasts at most twelve months *(handbook 13.5)*.
- No change in production from mid-November until January *(handbook 6.6)*.

## 10. Assumptions and open questions

The calendar, the size of the groups in the test, the stop values, the state of each control and the
scores of the risks are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. An **AI impact assessment** with a decision.
2. An **architecture decision record** on the form of the result.
3. A **control matrix** for the high-risk profile.
4. A **risk register** for the first year.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| AI impact assessment | Requirement 1 |
| Architecture decision record | Requirement 2 |
| Control matrix | Requirement 3 |
| Risk register | Requirement 4 |

## Trade-offs accepted

- Vacancies in two of the four languages start without groups, because the test holds too few of their
  files *(assumed)*. Their applicants gain no time before the end of February.
- Three groups lose information that a score would show. The board preferred a coarse result that a
  person can contest *(handbook 13.6)*.
- The recruiters read every file, also in the lowest group. This gives back part of the time that the
  system saves *(share assumed)*.
- Two controls could not be met by the purchased product, and the board granted exceptions with an
  end date *(assumed)*.

## What happened

- **The first figures were excellent.** After four months, a first answer took nine days, 70% of
  offers were accepted, and the comparison of groups showed no significant difference *(handbook
  13.6)*.
- **One sentence was no longer true.** In the second quarterly review, the AI risk specialist asked how
  many files of the lowest group had been opened. It had been 94% in the first month and 22% in the
  sixth. Recruiters selected the whole group and refused it with one click, a function that the
  decision record had left available. The samples had been read by the same recruiters under the same
  pressure. About 2,400 people had in substance been refused by the system *(handbook 13.6)*.
- **The documents had named it.** The assumption stands in the register, the missing figure in the
  control matrix and the function in the decision record. Each entry had an owner. Nobody had put the
  three together, and the figure had waited for the supplier's report *(link assumed)*.
- **The exceptions had been extended.** Both ended on 20 May 2027. The supplier could still not hide the
  group. The board, which had promised nothing, extended them by six months, because every
  figure looked good *(assumed)*. It asked for no new figure.
- **What was done.** The group refusal was stopped on the same day. Of 640 applications examined
  again, 41 led to an invitation and 17 people were hired. The other 1,760 people received a letter that
  explained the error and offered a review by a person for open positions *(handbook 13.6)*. The data
  protection officer concluded that the refusals had been automated decisions under Article 22 of the
  GDPR *(result assumed)*. The report to the board in *The first store agents* shows how the board of
  directors learned of it. Files of the lowest group now appear at
  random between the others, without a label. The share of opened files is measured every week, and
  below 90% the function switches itself off *(handbook 13.6)*.
- **A rule for every approval.** An assumption on which an approval rests must have a measurement on
  the first day *(handbook 13.6)*.

## Provenance

The facts come from Sections 1.6, 6.6, 11.1, 11.2, 11.4, 13.1 to 13.6, 14.2 to 14.4, 14.6, 20.4 and 21.2
of the *Enterprise AI Governance Handbook*. The ruling of the Court of Justice
in case C-634/21 is cited in addition.

## Documents

- [Three Groups With Reasons and No Score](adr/0001-three-groups-with-reasons-and-no-score/draft.md)
- [AI Impact Assessment: Grouping Applications for Stores and Logistics](ai-impact-assessment/draft.md)
- [Control Matrix: Candidate Screening](control-matrix/draft.md)
- [Risk Register: Candidate Screening](risk-register/draft.md)

Source: [Enterprise AI Governance Handbook](https://cesarcastrocuba.github.io/handbook-enterprise-ai-governance/manuscript/chapters/ch13-ai-risk-and-impact-assessment.html), section 13.6, 14.4, 14.6.
