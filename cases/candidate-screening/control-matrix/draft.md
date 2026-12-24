---
title: "Control Matrix: Candidate Screening"
subtitle: "All 31 controls of the high-risk profile, seven weeks before the first use"
doc_type: "control-matrix"
scope: "Candidate screening in the human resources suite: grouping of applications for stores and logistics, the recruiters who use it and the supplier's service"
framework: "other"
version: "1.0.0"
status: "Approved"
owner: "Head of recruiting"
review_date: "2027-01-08"
language: "en"
date: "2026-11-20"
diagram_style: classic
data:
  controls: "data/controls.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Head of recruiting"
  reviewers:
    - "AI risk specialist"
    - "HR systems manager"
    - "Works council"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2026-11-20"
      author: "Head of recruiting"
      changes: "First matrix for a high-risk use; two exceptions requested and granted"
---

# Scope and Context {#sec-scope_and_context}

The AI governance board has approved the grouping of applications for stores and logistics until 19 November 2027. This matrix shows which controls must work before the first use on 11 January 2027, and which of them do today.

Our control set has three profiles. A minimal use carries 4 controls, an elevated one 17 and a high-risk one all 31 [@scr-handbook-14-6]. Candidate screening is one of only two high-risk uses among 47, and it is the first to pass through the complete profile. Some of what follows is therefore a finding about the profile and not about recruiting.

<!-- standards -->

The format is that of a statement of applicability, and the control set is our own. The names follow ISO/IEC 42001 and 27001 where these have a counterpart, and the matrix is no statement of applicability for either.

# Method {#sec-method}

The tier decides the profile, and characteristics add modules [@scr-handbook-14-6]. The owner proposed a status for each control. The AI risk specialist opened the evidence. In seven cases the specialist lowered the status, six of them from implemented to partial [@scr-assumptions].

| Status | Meaning |
| :--- | :--- |
| Implemented | It works today, and somebody else has seen the evidence |
| Partial | It works for part of the cases, or it depends on a person's attention |
| Planned | It has an owner and a date before or shortly after the first use |
| Not implemented | It does not exist, and an exception covers it |

: What each status means {#tbl-status}

**Who performs the controls.** For uses on our AI platform, 12 of the 31 controls run automatically [@scr-handbook-14-6]. The human resources suite is a purchased product outside the platform. Here, only three do: the logs, the conversion of files and the alarm [@scr-assumptions]. The rest is work for people. A purchased high-risk use costs more to control than one of our own, and this belongs in the next decision to buy.

# Statement of Applicability {#sec-statement_of_applicability}

| Subject | Controls | Implemented | Partial | Planned or missing |
| :--- | ---: | ---: | ---: | ---: |
| Governance | 8 | 8 | 0 | 0 |
| Fairness | 4 | 2 | 1 | 1 |
| Transparency | 6 | 2 | 1 | 3 |
| Oversight | 6 | 1 | 3 | 2 |
| Operation | 7 | 5 | 1 | 1 |
| **Total** | **31** | **18** | **6** | **7** |

: Controls by subject on 20 November 2026 {#tbl-subjects}

The pattern deserves attention. All eight controls on paper are complete. Of the six on oversight, one is. This is normal seven weeks before a start, and it would be alarming on the first day.

<!-- control-matrix -->

# Exclusions {#sec-exclusions}

Three modules do not apply. If the supplier adds a conversation with applicants, the first one does, and the use returns to the board.

<!-- control-exclusions -->

# Implementation Status {#sec-implementation_status}

@fig-status shows the controls that decide whether the use is acceptable to the people concerned. The others are in the table above.

```diagram
type: coverage-matrix
id: fig-status
title: "Controls that protect applicants, 20 November 2026"
alt: "Three columns. Fairness: definition in one sentence and paired applications are fully in place, the test with groups is partial; the quarterly comparison is not yet. Transparency: the reason beside the result is in place, the explanation of the individual case is partial, notice, way to a person and objection are not yet in place. Oversight: the role is defined, indicators, five conditions and opening of every file are partial, samples and planted errors are not yet in place."
legend: none
columns:
  - id: fairness
    label: Fairness
    items:
      - {label: "F-01 Test with groups", coverage: partial}
      - {label: "F-02 Definition", coverage: full}
      - {label: "F-04 Paired applications", coverage: full}
      - {label: "F-03 Quarterly comparison", coverage: none}
  - id: transparency
    label: Transparency
    items:
      - {label: "T-03 Reason beside result", coverage: full}
      - {label: "T-05 Explanation", coverage: partial}
      - {label: "T-02 Notice", coverage: none}
      - {label: "T-04 Way to a person", coverage: none}
      - {label: "T-06 Objection", coverage: none}
  - id: oversight
    label: Oversight
    items:
      - {label: "O-02 Role", coverage: full}
      - {label: "O-06 Every file opened", coverage: partial}
      - {label: "O-04 Five conditions", coverage: partial}
      - {label: "O-03 Indicators", coverage: partial}
      - {label: "O-01 Samples", coverage: none}
      - {label: "O-05 Planted errors", coverage: none}
```

**Fairness.** Our definition is one sentence: *suitable people should be overlooked equally often in all groups* [@scr-assumptions]. We chose equal errors and not equal selection, because being overlooked is the main harm here [@scr-handbook-14-2]. The definition has a price. We can only measure it where recruiters have judged files without the system. In test T-2, 7.4% of suitable applicants with a gap were overlooked and 5.4% of the others, a difference that these numbers cannot confirm or exclude. In operation, the quarterly comparison uses the share in the top group as a substitute. Once a year, 600 files are judged again without groups to test whether the substitute still holds.

**Transparency.** Each letter names the part the system played, as principle AIP-02 requires. The text of the notice says: "We use an AI system to put applications in an order of reading. A person decides. You can ask for a second reading." Nine of eleven applicants could repeat it in their own words [@scr-assumptions]. The letters are the slower part. A reason such as "the position requires a forklift licence, and we did not find one in your documents" helps a person; "various factors" does not [@scr-handbook-14-3]. Five types of reason still need such a sentence.

**Oversight.** O-06 is the control on which the approval rests. It is a procedure, and the suite does not enforce it. The specialist therefore refused the status "implemented".

# Gaps and Treatment {#sec-gaps_and_treatment}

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

: Gaps on 20 November 2026 [@scr-assumptions] {#tbl-gaps}

**Rule for the start.** The use does not start on 11 January unless T-02, T-04, T-05, T-06 and O-04 are implemented. O-06 cannot be more than partial with this product. The board knew this and accepted the procedure, the training and the samples in its place. The remaining gaps need operation before they can be closed.

**Two exceptions.** An exception needs a compensating measure and an end date, at most six months away, with one extension. None is possible for a legal duty or a red line [@scr-handbook-20-4].

| Exception | Control | Compensating measure | Expires |
| :--- | :--- | :--- | :--- |
| AIX-04 | The group is hidden until the file is open (AIP-01) | Monthly sample from the lowest group; training on the effect | 2027-05-20 |
| AIX-05 | Automatic switch-off (P-05) | Manual switch-off in 20 minutes by three named people; monthly test | 2027-05-20 |

: Exceptions granted on 20 November 2026 [@scr-assumptions] {#tbl-exceptions}

The board discussed AIX-04 for longer than anything else. "People decide about people" is our first principle, and the board of directors has excluded a system that decides alone on hiring. No exception touches that. The hidden group is the control that the principles name for it. It has no number among the 31, and here another way must do the same. If the supplier cannot hide the group by May, the board decides again. It has not promised an extension.

# Approval {#sec-approval}

Approved by the AI governance board on 20 November 2026. The matrix is read again on 8 January 2027, the last working day before the start, and then with every quarterly review. A control returns from implemented to partial when its evidence is older than its interval.
