---
title: "Risk Register: Candidate Screening"
subtitle: "What could harm applicants or the company before and during the first year"
doc_type: "risk-register"
initiative: "Grouping of applications for stores and logistics"
version: "1.1.0"
status: "active"
owner: "Head of recruiting"
review_date: "2026-12-18"
scale: 5
language: "en"
date: "2026-12-18"
data:
  items: "data/items.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of recruiting"
  reviewers:
    - "AI risk specialist"
    - "Data protection officer"
    - "HR systems manager"
  approvers:
    - "Chief people officer"
  history:
    - version: "1.0.0"
      date: "2026-11-13"
      author: "Head of recruiting and AI risk specialist"
      changes: "Register for the decision of the board"
    - version: "1.1.0"
      date: "2026-12-18"
      author: "Head of recruiting"
      changes: "After the training of 14 recruiters: R-09 raised, R-07 closed, contract for the temporary readers prepared (R-08, D-03)"
---

# Context and Scope {#sec-context_and_scope}

The register accompanies candidate screening from the decision of 20 November 2026 to the end of the approval on 19 November 2027. It covers the recruiting team, the function of the human resources suite and its supplier. The impact assessment AIIA-007 asks what the system does to people. This register asks what could go wrong with our plan to do it well, and who acts.

Each risk is one chain: because of a cause, the system or the people behave in a certain way, so that somebody suffers an effect [@scr-handbook-13-1]. "Bias" is no entry here, because nobody can treat a word.

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Likelihood and impact run from 1 to 5, and the score is their product. High starts at 15 and medium at 6. The scale of impact has a column for people, as our method requires [@scr-handbook-13-2]. The higher of the two columns counts.

| Impact | For a person | For the company |
| :--- | :--- | :--- |
| 1 | Annoyance | Under 10,000 euros |
| 2 | Effort or delay | Up to 100,000 euros |
| 3 | Delay with consequences, unfair effort | Up to 250,000 euros |
| 4 | Lost opportunity, private data exposed | Up to 5 million euros, authority involved |
| 5 | Loss of income, health or rights for many | The use must end; survival of an area at risk |

: Scale of impact, our four levels spread over five [@scr-assumptions] {#tbl-scale}

**Limits.** No high risk may remain open at the start without a treatment that has begun. A risk with an impact of 4 or more for a person cannot be shared with an insurer or a supplier, since this pays us and does not help the person [@scr-handbook-13-5]. The board accepts what remains, not the owner.

Where a test exists, the likelihood follows from it. R-02 and R-03 rest on 2,400 files. R-04 rests on only 20 manipulated ones: none rose after the conversion, and a rate of one in seven would still fit that result. The others are judgements [@scr-assumptions].

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

Four weeks after the approval nothing has happened yet, because nothing is in operation. Two changes came from the training on 14 and 15 December. The recruiters worked with 30 real files each and found requirements in the vacancies that no store needs: a driving licence for work at the till, "fluent" for the night shift in the warehouse. **R-09 was raised from 2 to 4 in likelihood.** The system had read those requirements correctly. We had written them.

# Risks {#sec-risks}

<!-- risk-matrix -->

<!-- risk-register -->

**Three risks are one.** R-01, R-05 and R-08 describe the same moment from three sides: a recruiter in September with 30 new files, and a group that has been right all summer. For the applicant it is a lost job, for the lawyer an automated decision and for the planner a peak. The Court of Justice looks at how strongly the final decision draws on the system's result [@scr-schufa]. We conclude that a procedure alone will not convince a court. The treatment must therefore change what recruiters do, and not only what we have written.

**R-12 is retained.** We cannot treat it alone. If ten retailers use the same suite with the same settings, a person overlooked by one is overlooked by all. We send our results to the supplier each quarter and have asked for an exchange among customers. The board knows that this is little.

# Assumptions {#sec-assumptions}

- **A-01 A recruiter opens every file before a refusal.** The approval of the board rests on this sentence. If it is wrong, R-01 and R-05 have already happened. Its basis is a procedure and a training. The suite's log could show it, and the report does not (D-01). Until then, the recruiters confirm it each quarter.
- **A-02 The top-group share is a fair substitute.** Test T-2 pointed in the same direction, with too few files for proof. If the yearly test shows that it is not, the quarterly comparison has no meaning, and we need another measure.
- **A-03 A quicker answer brings more accepted offers.** Today 61% of offers are accepted [@scr-handbook-13-6]. If this does not rise, the use has no benefit that would justify any of the other lines.

<!-- raid-log -->

# Issues {#sec-issues}

- **I-01** The suite shows the group in the list. Exception AIX-04 ends on 20 May 2027.
- **I-02** The project stood still for the summer because "everything has been postponed". The high-risk duties had moved to December 2027, and data protection and employment law had not moved at all [@scr-handbook-11-1]. The issue is closed. It stays in the register because the next postponement will come.

# Dependencies {#sec-dependencies}

Two of three dependencies point to the supplier. D-02 is covered by the contract, with a progress report each quarter until the declaration of conformity [@scr-handbook-21-2]. D-01 is a wish: the supplier has confirmed the request and given no date. The AI risk specialist asked on 16 December whether we could read the log ourselves until then. The HR systems manager will examine this in the first quarter.

# Technical Debt {#sec-technical_debt}

- **T-01** The switch-off is manual. In the test of 9 December it took 14 minutes, on a Wednesday morning [@scr-assumptions]. Nobody has tried it on a Saturday.

# Treatment Plan {#sec-treatment_plan}

| Item | What we do | How we see that it works | Expected afterwards |
| :--- | :--- | :--- | :--- |
| R-01 | File opened before each refusal; 60 files a month read a second time; reason beside the group | Suitable people found in the sample; more than 8 of 60, or 16 in a quarter, stop the use | 2 × 4 = 8 |
| R-02 | Criterion on gaps off; comparison each quarter | Ratio at least 0.90; below 0.80 stops the use | 2 × 4 = 8 |
| R-03 | Unreadable files go to a recruiter; accessible form | Share without a group; complaints | 1 × 4 = 4 |
| R-04 | Conversion to visible text; 20 manipulated files in every release test | None rises | 1 × 2 = 2 |
| R-05 | As R-01; changes of group reported for the team; DPIA-131 names the limits | Share of changed groups; below 2% we ask why | 2 × 5 = 10 |
| R-06 | Notice 30 days before; test set repeated | Result before the release goes live | 2 × 3 = 6 |
| R-08 | Two temporary readers; no leave for more than two recruiters at once | Days to the first answer in September | 2 × 4 = 8 |
| R-09 | Each requirement confirmed by a store manager; 140 vacancy texts read again | Requirements removed; done for 60 of 140 | 2 × 4 = 8 |
| R-10 | Supplier reports each quarter; decision about renewal in September | Declaration received | 2 × 3 = 6 |
| R-11 | Beginners judge 100 files without groups in their first month | Agreement with experienced recruiters | 2 × 3 = 6 |
| T-01 | Automatic trigger requested; monthly test, once on a weekend | Minutes until the function is off | 1 × 4 = 4 |

: Treatment, evidence and expected score [@scr-assumptions] {#tbl-treatment}

R-07 is closed: the rights of all other teams were withdrawn on 11 December, which is a change of access and not of the suite. The access list shows 14 recruiters and two administrators.

# Monitoring and Review {#sec-monitoring_and_review}

The owner reads the register every month, and the board sees it with each quarterly review, first in April 2027. Three signs lead to a meeting within a day: a stop value is reached, an applicant or an authority contests a refusal, or a recruiter reports that files are being refused unread. The works council may call the meeting too.
