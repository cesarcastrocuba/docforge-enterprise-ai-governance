# Risk Register: Candidate Screening

*What could harm applicants or the company before and during the first year*

2026-12-18
<a id="sec-context_and_scope"></a>

# Context and Scope

The register accompanies candidate screening from the decision of 20 November 2026 to the end of the approval on 19 November 2027. It covers the recruiting team, the function of the human resources suite and its supplier. The impact assessment AIIA-007 asks what the system does to people. This register asks what could go wrong with our plan to do it well, and who acts.

Each risk is one chain: because of a cause, the system or the people behave in a certain way, so that somebody suffers an effect [1]. "Bias" is no entry here, because nobody can treat a word.

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Likelihood and impact run from 1 to 5, and the score is their product. High starts at 15 and medium at 6. The scale of impact has a column for people, as our method requires [2]. The higher of the two columns counts.

<a id="tbl-scale"></a>**Table 1.** Scale of impact, our four levels spread over five [3]

| Impact | For a person | For the company |
| :--- | :--- | :--- |
| 1 | Annoyance | Under 10,000 euros |
| 2 | Effort or delay | Up to 100,000 euros |
| 3 | Delay with consequences, unfair effort | Up to 250,000 euros |
| 4 | Lost opportunity, private data exposed | Up to 5 million euros, authority involved |
| 5 | Loss of income, health or rights for many | The use must end; survival of an area at risk |

**Limits.** No high risk may remain open at the start without a treatment that has begun. A risk with an impact of 4 or more for a person cannot be shared with an insurer or a supplier, since this pays us and does not help the person [4]. The board accepts what remains, not the owner.

Where a test exists, the likelihood follows from it. R-02 and R-03 rest on 2,400 files. R-04 rests on only 20 manipulated ones: none rose after the conversion, and a rate of one in seven would still fit that result. The others are judgements [3].

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 2.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 3 | 8 | 1 | 12 |
| Assumption | 3 | 0 | 0 | 3 |
| Issue | 1 | 0 | 1 | 2 |
| Dependency | 2 | 1 | 0 | 3 |
| Technical debt | 1 | 0 | 0 | 1 |
| **Total** | **10** | **9** | **2** | **21** |

<a id="tbl-risk-summary-band"></a>**Table 3.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 4 | 0 | 4 |
| Medium | 4 | 4 | 1 | 9 |
| Low | 0 | 0 | 0 | 0 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **4** | **8** | **1** | **13** |

Four weeks after the approval nothing has happened yet, because nothing is in operation. Two changes came from the training on 14 and 15 December. The recruiters worked with 30 real files each and found requirements in the vacancies that no store needs: a driving licence for work at the till, "fluent" for the night shift in the warehouse. **R-09 was raised from 2 to 4 in likelihood.** The system had read those requirements correctly. We had written them.

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | — | R-01, R-08, R-09 | — |
| 3 | — | R-04 | R-10, R-11 | R-02, R-03, R-06 | R-05 |
| 2 | — | — | — | R-07, R-12, T-01 | — |
| 1 | — | — | — | — | — |

<a id="tbl-risk-register"></a>**Table 5.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-01 | Suitable person refused unread | 16 | High |
| R-08 | Autumn peak | 16 | High |
| R-09 | Requirements that nobody needs | 16 | High |
| R-05 | Group treated as an automated decision | 15 | High |
| R-02 | Hidden disadvantage for a group | 12 | Medium |
| R-03 | Unreadable formats | 12 | Medium |
| R-06 | Change by the supplier | 12 | Medium |
| R-10 | Duties of December 2027 not met | 9 | Medium |
| R-11 | Recruiters lose their judgement | 9 | Medium |
| R-07 | Use for another purpose | 8 | Medium |
| R-12 | Same filter at many employers | 8 | Medium |
| T-01 | Manual switch-off | 8 | Medium |
| R-04 | Manipulated applications | 6 | Medium |

<a id="tbl-risk-treatment"></a>**Table 6.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-01 | Reduce | Head of recruiting | 2027-01-29 | In progress |
| R-08 | Reduce | Head of recruiting | 2027-06-30 | In progress |
| R-09 | Reduce | Head of recruiting | 2027-01-08 | In progress |
| R-05 | Reduce | Data protection officer | 2027-04-23 | In progress |
| R-02 | Reduce | AI risk specialist | 2027-04-23 | In progress |
| R-03 | Reduce | HR systems manager | 2027-01-08 | In progress |
| R-06 | Reduce | HR systems manager | 2027-01-08 | In progress |
| R-10 | Share | Legal department | 2027-09-30 | Open |
| R-11 | Reduce | Head of recruiting | 2027-06-30 | Open |
| R-07 | Avoid | HR systems manager | 2026-12-11 | Closed |
| R-12 | Retain | AI governance board | 2027-11-19 | Open |
| T-01 | Reduce | HR systems manager | 2027-05-20 | Open |
| R-04 | Reduce | HR systems manager | 2027-01-08 | In progress |

**Three risks are one.** R-01, R-05 and R-08 describe the same moment from three sides: a recruiter in September with 30 new files, and a group that has been right all summer. For the applicant it is a lost job, for the lawyer an automated decision and for the planner a peak. The Court of Justice looks at how strongly the final decision draws on the system's result [5]. We conclude that a procedure alone will not convince a court. The treatment must therefore change what recruiters do, and not only what we have written.

**R-12 is retained.** We cannot treat it alone. If ten retailers use the same suite with the same settings, a person overlooked by one is overlooked by all. We send our results to the supplier each quarter and have asked for an exchange among customers. The board knows that this is little.

<a id="sec-assumptions"></a>

# Assumptions

- **A-01 A recruiter opens every file before a refusal.** The approval of the board rests on this sentence. If it is wrong, R-01 and R-05 have already happened. Its basis is a procedure and a training. The suite's log could show it, and the report does not (D-01). Until then, the recruiters confirm it each quarter.
- **A-02 The top-group share is a fair substitute.** Test T-2 pointed in the same direction, with too few files for proof. If the yearly test shows that it is not, the quarterly comparison has no meaning, and we need another measure.
- **A-03 A quicker answer brings more accepted offers.** Today 61% of offers are accepted [6]. If this does not rise, the use has no benefit that would justify any of the other lines.

<a id="tbl-raid-assumptions"></a>**Table 7.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | A recruiter opens every file before a refusal | Head of recruiting | 2027-04-23 | Open |
| A-02 | The share in the top group is a fair substitute for equal errors | AI risk specialist | 2027-10-29 | Open |
| A-03 | A quicker answer brings more accepted offers | Head of recruiting | 2027-05-31 | Open |

<a id="tbl-raid-issues"></a>**Table 8.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | The suite shows the group before the file is open | HR systems manager | 2027-05-20 | Open |
| I-02 | The project stood still from July to September | Head of recruiting | 2026-09-28 | Closed |

<a id="tbl-raid-dependencies"></a>**Table 9.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Supplier: share of opened files in the report | HR systems manager | 2027-03-31 | Open |
| D-02 | Supplier: declaration of conformity | Procurement | 2027-09-30 | In progress |
| D-03 | Two temporary readers for the autumn | Head of recruiting | 2027-06-30 | Open |

<a id="sec-issues"></a>

# Issues

- **I-01** The suite shows the group in the list. Exception AIX-04 ends on 20 May 2027.
- **I-02** The project stood still for the summer because "everything has been postponed". The high-risk duties had moved to December 2027, and data protection and employment law had not moved at all [7]. The issue is closed.

<a id="sec-dependencies"></a>

# Dependencies

Two of three dependencies point to the supplier. D-02 is covered by the contract, with a progress report each quarter until the declaration of conformity [8]. D-01 is a wish: the supplier has confirmed the request and given no date. The AI risk specialist asked on 16 December whether we could read the log ourselves until then. The HR systems manager will examine this in the first quarter.

<a id="sec-technical_debt"></a>

# Technical Debt

- **T-01** The switch-off is manual. In the test of 9 December it took 14 minutes, on a Wednesday morning [3]. Nobody has tried it on a Saturday.

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 10.** Treatment, evidence and expected score [3]

| Item | What we do | How we see that it works | Expected afterwards |
| :--- | :--- | :--- | :--- |
| R-01 | File opened before each refusal; 60 files a month read a second time; reason beside the group | Suitable people found in the sample; more than 8 of 60, or 16 in a quarter, stop the use | 2 × 4 = 8 |
| R-02 | Criterion on gaps off; comparison each quarter; no groups in two languages until their test on 26 February | Ratio at least 0.90; below 0.80 stops the use | 2 × 4 = 8 |
| R-03 | Unreadable files go to a recruiter; accessible form | Share without a group; complaints | 1 × 4 = 4 |
| R-04 | Conversion to visible text; 20 manipulated files in every release test | None rises | 1 × 2 = 2 |
| R-05 | As R-01; changes of group reported for the team; DPIA-131 names the limits | Share of changed groups; below 2% we ask why | 2 × 5 = 10 |
| R-06 | Notice 30 days before; test set repeated | Result before the release goes live | 2 × 3 = 6 |
| R-08 | Two temporary readers; no leave for more than two recruiters at once | Days to the first answer in September | 2 × 4 = 8 |
| R-09 | Each requirement confirmed by a store manager; 140 vacancy texts read again | Requirements removed; done for 60 of 140 | 2 × 4 = 8 |
| R-10 | Supplier reports each quarter; decision about renewal in September | Declaration received | 2 × 3 = 6 |
| R-11 | Beginners judge 100 files without groups in their first month | Agreement with experienced recruiters | 2 × 3 = 6 |
| T-01 | Automatic trigger requested; monthly test, once on a weekend | Minutes until the function is off | 1 × 4 = 4 |

R-07 is closed: the rights of all other teams were withdrawn on 11 December, which is a change of access and not of the suite. The access list shows 14 recruiters and two administrators.

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The owner reads the register every month, and the board sees it with each quarterly review, first in April 2027. Three signs lead to a meeting within a day: a stop value is reached, an applicant or an authority contests a refusal, or a recruiter reports that files are being refused unread. The works council may call the meeting too.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.1: Sources of AI Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.2: Risk Assessment with ISO/IEC 23894 and NIST*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
3. DocForge enterprise AI governance examples (2026). *Candidate screening case: illustrative assumptions (cases/candidate-screening/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.5: Treatment, Acceptance and Residual Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
5. Court of Justice of the European Union (2023). *Judgment of 7 December 2023, SCHUFA Holding (Scoring), C-634/21, ECLI:EU:C:2023:957*. https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62021CJ0634
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 13.6: Worked Example — Assessing Candidate Screening*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch13-ai-risk-and-impact-assessment.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 11.1: The EU AI Act and Its Timeline*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch11-ai-regulatory-landscape.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 21.2: Conformity Assessment*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch21-assurance-audit-and-certification.qmd
