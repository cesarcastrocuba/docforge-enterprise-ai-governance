# Control Matrix: Candidate Screening

*All 31 controls of the high-risk profile, seven weeks before the first use*

2026-11-20
<a id="sec-scope_and_context"></a>

# Scope and Context

The AI governance board has approved the grouping of applications for stores and logistics until 19 November 2027. This matrix shows which controls must work before the first use on 11 January 2027, and which of them do today.

Our control set has three profiles. A minimal use carries 4 controls, an elevated one 17 and a high-risk one all 31 [1]. Candidate screening is one of only two high-risk uses among 47, and it is the first to pass through the complete profile. Some of what follows is therefore a finding about the profile and not about recruiting.

This document follows [ISO/IEC 27001:2022 (clause 6.1.3 and Annex A)](https://www.iso.org/standard/27001) and [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The format is that of a statement of applicability, and the control set is our own. The names follow ISO/IEC 42001 and 27001 where these have a counterpart, and the matrix is no statement of applicability for either.

<a id="sec-method"></a>

# Method

The tier decides the profile, and characteristics add modules [1]. The owner proposed a status for each control. The AI risk specialist opened the evidence. In seven cases the specialist lowered the status, six of them from implemented to partial [2].

<a id="tbl-status"></a>**Table 1.** What each status means

| Status | Meaning |
| :--- | :--- |
| Implemented | It works today, and somebody else has seen the evidence |
| Partial | It works for part of the cases, or it depends on a person's attention |
| Planned | It has an owner and a date before or shortly after the first use |
| Not implemented | It does not exist, and an exception covers it |

**Who performs the controls.** For uses on our AI platform, 12 of the 31 controls run automatically [1]. The human resources suite is a purchased product outside the platform. Here, only three do: the logs, the conversion of files and the alarm [2]. The rest is work for people. A purchased high-risk use costs more to control than one of our own, and this belongs in the next decision to buy.

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

<a id="tbl-subjects"></a>**Table 2.** Controls by subject on 20 November 2026

| Subject | Controls | Implemented | Partial | Planned or missing |
| :--- | ---: | ---: | ---: | ---: |
| Governance | 8 | 8 | 0 | 0 |
| Fairness | 4 | 2 | 1 | 1 |
| Transparency | 6 | 2 | 1 | 3 |
| Oversight | 6 | 1 | 3 | 2 |
| Operation | 7 | 5 | 1 | 1 |
| **Total** | **31** | **18** | **6** | **7** |

The pattern deserves attention. All eight controls on paper are complete. Of the six on oversight, one is. This is normal seven weeks before a start, and it would be alarming on the first day.

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| G-01 | Register entry with a named owner | Yes | Implemented | Head of recruiting | — | Register entry 047 with owner confirmed on 2 November |
| G-02 | Risk assessment with a reviewer | Yes | Implemented | AI risk specialist | — | Risk register 1.0 reviewed on 13 November |
| G-03 | Supplier gives notice before AI features are activated | Yes | Implemented | Procurement | — | Contract amendment of 30 October |
| G-04 | Purpose and use confirmed at every relevant change | Yes | Implemented | Head of recruiting | — | Triggers entered in the register |
| G-05 | Impact assessment | Yes | Implemented | Head of recruiting | — | AIIA-007 |
| G-06 | Release by the board with an end date | Yes | Implemented | AI governance board | — | Minutes of 20 November; valid until 19 November 2027 |
| G-07 | Our purpose matches the supplier's declared purpose | Yes | Implemented | Legal department | — | Comparison of 9 October |
| G-08 | Employee representatives consulted | Yes | Implemented | Chief people officer | — | Agreement with the works council of 18 November |
| F-01 | Test with difficult language and groups | Yes | Partially implemented | AI risk specialist | — | Groups in tests T-1 and T-2; results by language for two of four |
| F-02 | Fairness defined in one sentence | Yes | Implemented | Head of recruiting | — | Method note F-1 |
| F-03 | Quarterly comparison with thresholds | Yes | Planned | AI risk specialist | — | First comparison due 23 April 2027 |
| F-04 | Paired applications | Yes | Implemented | AI risk specialist | — | 200 pairs in test T-2 |
| T-01 | Internal rule of use | Yes | Implemented | Head of recruiting | — | Procedure RP-7 |
| T-02 | Notice to the people affected | Yes | Planned | Head of recruiting | — | Text tested with applicants; online by 8 January 2027 |
| T-03 | Reason shown beside the result | Yes | Implemented | HR systems manager | — | Configuration check of 4 November |
| T-04 | Way to a person | Yes | Planned | Head of recruiting | — | Name and telephone number in each reply from 11 January 2027 |
| T-05 | Explanation of the individual case | Yes | Partially implemented | Head of recruiting | — | Reasons exist in the suite; letters written for 9 of 14 types of reason |
| T-06 | Objection answered by a person not involved | Yes | Planned | Head of recruiting | — | Process starts on 11 January 2027 |
| O-01 | Owner looks at samples | Yes | Planned | Head of recruiting | — | Sampling plan; 60 files a month |
| O-02 | Oversight role defined | Yes | Implemented | Head of recruiting | — | Role description of the recruiter; two temporary readers in autumn |
| O-03 | Indicators for oversight | Yes | Partially implemented | HR systems manager | — | Changes of group and time per file reported for the team; opened files are in the log and not in the report |
| O-04 | Five conditions checked | Yes | Partially implemented | AI risk specialist | — | Four of five met; competence after the training of 18 December |
| O-05 | Planted errors | Yes | Planned | AI risk specialist | — | First test in March 2027 agreed with the works council |
| O-06 | A person opens every file before a refusal | Yes | Partially implemented | Head of recruiting | — | Procedure RP-7 and training; the suite does not enforce it |
| P-01 | Approved model | Yes | Implemented | Enterprise AI architect | — | List of approved suppliers |
| P-02 | Test set run at every release | Yes | Implemented | HR systems manager | — | 2400 files; repeated before each supplier release |
| P-03 | Logs kept and protected | Yes | Implemented | HR systems manager | — | Twelve months in the suite; export tested on 5 November |
| P-04 | Alarm on unusual results | Yes | Partially implemented | HR systems manager | — | Alarm on share of each group; none by type of vacancy |
| P-05 | Automatic switch-off | Yes | Not implemented | HR systems manager | — | The suite offers no trigger; manual switch-off in 20 minutes under exception AIX-05 |
| P-06 | Test by somebody outside the project | Yes | Implemented | Evaluation lead | — | T-2 run by the evaluation team |
| P-07 | Protection against manipulated input | Yes | Implemented | HR systems manager | — | Conversion to visible text; 0 of 20 in T-2 |
| M-01 | Module: talks to customers | No | — | — | — | — |
| M-02 | Module: acts through tools | No | — | — | — | — |
| M-03 | Module: generates images | No | — | — | — | — |

<a id="sec-exclusions"></a>

# Exclusions

Three modules do not apply. If the supplier adds a conversation with applicants, the first one does, and the use returns to the board.

<a id="tbl-control-exclusions"></a>**Table 4.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| M-01 | Module: talks to customers | No conversation with applicants takes place through the system |
| M-02 | Module: acts through tools | The system proposes a group and has no right to send or refuse |
| M-03 | Module: generates images | No content is generated |

<a id="sec-implementation_status"></a>

# Implementation Status

[Figure 1](#fig-status) shows the controls that decide whether the use is acceptable to the people concerned. The others are in the table above.

<a id="fig-status"></a>

![Three columns. Fairness: definition in one sentence and paired applications are fully in place, the test with groups is partial; the quarterly comparison is not yet. Transparency: the reason beside the result is in place, the explanation of the individual case is partial, notice, way to a person and objection are not yet in place. Oversight: the role is defined, indicators, five conditions and opening of every file are partial, samples and planted errors are not yet in place.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Controls that protect applicants, 20 November 2026

**Fairness.** Our definition is one sentence: *suitable people should be overlooked equally often in all groups* [2]. We chose equal errors and not equal selection, because being overlooked is the main harm here [3]. The definition has a price. We can only measure it where recruiters have judged files without the system. In test T-2, 7.4% of suitable applicants with a gap were overlooked and 5.4% of the others, a difference that these numbers cannot confirm or exclude. In operation, the quarterly comparison uses the share in the top group as a substitute. Once a year, 600 files are judged again without groups to test whether the substitute still holds.

**Transparency.** Each letter names the part the system played, as principle AIP-02 requires. The text of the notice says: "We use an AI system to put applications in an order of reading. A person decides. You can ask for a second reading." Nine of eleven applicants could repeat it in their own words [2]. The letters are the slower part. A reason such as "the position requires a forklift licence, and we did not find one in your documents" helps a person; "various factors" does not [4]. Five types of reason still need such a sentence.

**Oversight.** O-06 is the control on which the approval rests. It is a procedure, and the suite does not enforce it. The specialist therefore refused the status "implemented".

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-gaps"></a>**Table 5.** Gaps on 20 November 2026 [2]

| Control | What is missing | Treatment | Due |
| :--- | :--- | :--- | :--- |
| F-01 | Results for two of the four languages of our vacancies | 300 more files judged by recruiters who speak them; until then these files get no group | 2027-02-26 |
| T-02, T-04 | Notice and contact are not online | Publish with the vacancies; test with a screen reader | 2027-01-08 |
| T-05 | Letters for five types of reason | Recruiting writes, legal department reads | 2026-12-18 |
| T-06 | No process for objections | Second recruiter, ten working days | 2027-01-08 |
| O-01 | No samples yet | Sixty files a month, first in January | 2027-01-29 |
| O-03 | Share of opened files is not reported | Ask the supplier for a field in the report | No date from the supplier |
| O-04 | Training | Fourteen recruiters, half a day | 2026-12-18 |
| O-06 | The suite does not enforce the reading | Procedure, training and samples; enforcement requested from the supplier | No date from the supplier |
| O-05 | Planted errors | First test after two months of use | 2027-03-26 |
| P-04 | No alarm by type of vacancy | After the first quarter, when normal values are known | 2027-04-23 |
| F-03 | No operation yet | First comparison | 2027-04-23 |

**Rule for the start.** The use does not start on 11 January unless T-02, T-04, T-05, T-06 and O-04 are implemented. O-06 cannot be more than partial with this product. The board knew this and accepted the procedure, the training and the samples in its place. The remaining gaps need operation before they can be closed.

**Two exceptions.** An exception needs a compensating measure and an end date, at most six months away, with one extension. None is possible for a legal duty or a red line [5].

<a id="tbl-exceptions"></a>**Table 6.** Exceptions granted on 20 November 2026 [2]

| Exception | Control | Compensating measure | Expires |
| :--- | :--- | :--- | :--- |
| AIX-04 | The group is hidden until the file is open (AIP-01) | Monthly sample from the lowest group; training on the effect | 2027-05-20 |
| AIX-05 | Automatic switch-off (P-05) | Manual switch-off in 20 minutes by three named people; monthly test | 2027-05-20 |

The board discussed AIX-04 for longer than anything else. "People decide about people" is our first principle, and the board of directors has excluded a system that decides alone on hiring. No exception touches that. The hidden group is the control that the principles name for it. It has no number among the 31, and here another way must do the same. If the supplier cannot hide the group by May, the board decides again. It has not promised an extension.

<a id="sec-approval"></a>

# Approval

Approved by the AI governance board on 20 November 2026. The matrix is read again on 8 January 2027, the last working day before the start, and then with every quarterly review. A control returns from implemented to partial when its evidence is older than its interval.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 14.6: Worked Example — A Control Set by Risk Tier*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch14-responsible-ai-policies-and-controls.qmd
2. DocForge enterprise AI governance examples (2026). *Candidate screening case: illustrative assumptions (cases/candidate-screening/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 14.2: Fairness and Bias Controls*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch14-responsible-ai-policies-and-controls.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 14.3: Transparency, Marking and Disclosure*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch14-responsible-ai-policies-and-controls.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 20.4: Exceptions, Debt and Waivers*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch20-architecture-governance-for-ai.qmd
