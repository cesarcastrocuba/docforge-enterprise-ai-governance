---
title: "Technology Evaluation: Product Descriptions"
subtitle: "One of the eighteen tests: 200 products, four ways to write about them, and a category we decline"
doc_type: tech-eval
question: "How should Quillmere produce its product descriptions, and for which categories is generated text good enough to fund?"
options:
  - "Writing tool on our gateway"
  - "Module of the product information suite"
  - "Templates without AI"
  - "Editors and an agency"
scale: "1-5"
recommendation: "Writing tool on our gateway"
language: en
date: "2025-11-07"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of product content"
  reviewers:
    - "Enterprise AI architect"
    - "Finance partner"
    - "Two product editors who judged the texts"
  approvers:
    - "Merchandise director"
  history:
    - version: "1.0.0"
      date: "2025-10-31"
      author: "Head of product content"
      changes: "Results of the two-week experiment and scores"
    - version: "1.1.0"
      date: "2025-11-07"
      author: "Head of product content"
      changes: "Electronics declined; the condition for a second attempt; answer to the question whether templates would be enough"
---

# Context and Question {#sec-context_and_question}

Merchandising proposed generated descriptions for the entire catalogue and expected to save 380,000 euros a year [@prt-handbook-4-3]. The triage of October sent the proposal to a test, because the figure rested on something nobody had measured: the share of generated texts that an editor can publish without rewriting them. If the editor has to rewrite, the text costs as much as before, plus the reading.

Finance calculated the point at which the tool pays for itself. At least **55%** of the texts must be usable [@prt-handbook-4-3]. The question of this evaluation is therefore narrower than "should we use AI for texts": *which way of producing them passes 55%, and in which categories?*

The evaluation is written for the merchandise director, who decides, and for the investment committee, which funds the use on 21 November as part of the portfolio. Product content is an efficiency use in our strategy: any competitor can generate descriptions [@prt-handbook-2-3]. We look for a sound standard solution and not for an advantage.

<!-- standards -->

# Evaluated Options {#sec-options}

- **Writing tool on our gateway.** A standard content tool, rented per editor. It sends our product data and style guide to an approved model through our own gateway, under our contract and with a spending limit.
- **Module of the product information suite.** The text generator that the supplier of our product information system has added to the suite. It runs on a model that the supplier chooses.
- **Templates without AI.** Sentences with gaps, filled from the product attributes by a rule: "Shirt in {material}, {fit}, washable at {temperature}".
- **Editors and an agency.** Today's method with more capacity: our own editors for the main ranges and an agency for the rest.

The third option is here on purpose. Every use in this round had to be compared with a solution without AI [@prt-handbook-5-4]. Training a model of our own on 48,000 articles was left out before the test, because it would build an advantage in a field where we have decided to have none.

# Criteria and Weights {#sec-criteria_and_weights}

The 55% is a condition, not a criterion. An option that misses it in a category is not eligible for that category, whatever its total. The five criteria compare the options beyond that point; the groups follow ISO/IEC 25010, with cost added.

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Usable texts | 30% | Under 40% | 55% to 60% | Over 90% |
| Correct facts | 20% | Over 30 wrong in 200 | 10 to 15 wrong | None wrong |
| Cost per published text | 20% | Over 22 euros | 13 to 16 euros | Under 6 euros |
| Control of model and data | 15% | Supplier decides alone | Contract with notice of changes | Ours to read, record and exchange |
| Effort to introduce and keep | 15% | New system and new roles | A new tool with training | Installed, nothing to maintain |

: Criteria, weights and anchors {#tbl-anchors}

The weights were agreed on 10 October, before the first text was generated [@prt-assumptions].

# The Experiment {#sec-experiment}

**One question:** what share of the texts can be published without rewriting? **Real cases:** 200 products drawn at random from the launches of the summer, 100 in clothing, 50 in home and 50 in electronics. **Time:** two weeks, from 13 to 24 October. **Criterion:** 55%, signed by the merchandise director and the finance partner before the start [@prt-handbook-4-3] [@prt-assumptions].

Two editors judged all texts without knowing how each had been written. They answered two questions per text: would you publish it as it is, and does it contain a fact that the product data contradicts? They disagreed on 23 of the 200 products for the winning option. A third editor decided those, and the disagreement is a result in itself: we do not yet have a written definition of a usable text.

| Usable without rewriting | Clothing | Home | Electronics | All 200 |
| :--- | ---: | ---: | ---: | ---: |
| Writing tool on our gateway | **81%** | **66%** | 34% | 66% |
| Module of the suite | 72% | 56% | 28% | 57% |
| Templates without AI | 44% | 48% | 40% | 44% |
| Editors and an agency | 97% | 96% | 92% | 96% |

: Share of usable texts per category {#tbl-usable}

The shares for clothing and electronics with the writing tool are the ones the funding decision rests on [@prt-handbook-4-3]; the others come from the same two weeks [@prt-assumptions].

| | Wrong facts in 200 texts | Cost per published text |
| :--- | ---: | ---: |
| Writing tool on our gateway | 7 | 12 euros |
| Module of the suite | 13 | 15 euros |
| Templates without AI | 0 | 18 euros |
| Editors and an agency | 5 | 28 euros |

: Errors and cost, including the texts that had to be rewritten {#tbl-errors}

A text written by an editor costs 28 euros. The cost of the other options is 2 to 3 euros for producing and reading a draft, plus 28 euros for each draft that has to be rewritten [@prt-assumptions]. That is why templates, almost free to run, come out as expensive. Licences, training and the monthly samples are not in this table. They are fixed costs, and the 55% is the share at which the savings cover them.

## From the share to the money {#sec-money}

A usable draft saves the 28 euros of an editor's text, and every draft costs about 2.50 euros to produce and read. At a usable share of 55%, a text therefore saves 28 × 55% − 2.50 = 12.90 euros. That is also the fixed cost per text, since the tool is rented per editor and the samples grow with the number of texts. The table applies this to the texts we publish in a year [@prt-assumptions].

| Per year | Clothing | Home | Clothing and home | Electronics |
| :--- | ---: | ---: | ---: | ---: |
| New texts | 9,500 | 1,150 | 10,650 | 4,250 |
| Usable share | 81% | 66% | | 34% |
| Saving per text, euros | 20.18 | 15.98 | | 7.02 |
| **Saving in editors' work, euros** | 191,710 | 18,377 | **210,087** | 29,835 |
| Fixed cost at 12.90 a text, euros | 122,550 | 14,835 | 137,385 | 54,825 |
| Left after fixed cost, euros | 69,160 | 3,542 | 72,702 | −24,990 |

: Yearly saving of the writing tool by category {#tbl-saving}

The proposal's 380,000 euros are the same calculation for all 14,900 texts, with every draft usable. Both figures count the work saved and not the money left, which is about 73,000 euros a year for the two categories. Home adds little to it. It is funded because the tool, the definition and the samples exist already once clothing has them.

## Three things we did not expect {#sec-surprises}

**The average would have misled us.** Across all 200 products, the winning option reaches 66%, well above 55%. Funded on the average, we would have bought the tool for the entire catalogue and rewritten two of every three texts in electronics.

**Electronics fails with every generator, and even templates do better.** The cause is the product data. Of the attributes that a buyer of electronics looks for, a large part is missing in our product system. A template leaves the gap visible. A language model writes around it, and the text reads well and says nothing.

**People also make mistakes.** The editors' texts had five wrong facts, nearly as many as the tool's seven. We had never counted ours.

## What the experiment does not show {#sec-limits}

It says nothing about whether customers buy more, whether search engines rank the pages differently, or how editors will read the thousandth text. The editors compared the texts with the product data. They were not asked to judge anything else.

# Scoring Matrix {#sec-scoring_matrix}

<!-- tech-eval-matrix -->

| Criterion | Tool on our gateway | Module of the suite | Templates | Editors and agency |
| :--- | :--- | :--- | :--- | :--- |
| Usable texts | 4: passes in clothing and home | 3: passes, narrowly in home | 2: passes nowhere | 5: passes everywhere |
| Correct facts | 4: 7 wrong in 200 | 3: 13 wrong in 200 | 5: none | 4: 5 wrong in 200 |
| Cost per published text | 4: 12 euros | 3: 15 euros | 2: 18 euros | 1: 28 euros |
| Control of model and data | 4: our contract and limit; prompts sit in the tool | 2: supplier changes the model without notice | 5: a rule we can read | 4: agency contract with our data terms |
| Effort to introduce and keep | 3: a new tool and training | 5: already installed | 2: one rule per product type, about 140 | 3: no system; recruiting and briefing |

: Why each option scored as it did {#tbl-rationale}

# Sensitivity Analysis {#sec-sensitivity_analysis}

| Weighting | Tool | Module | Templates | Editors |
| :--- | ---: | ---: | ---: | ---: |
| As agreed | **3.85** | 3.15 | 3.05 | 3.55 |
| All criteria equal | **3.80** | 3.20 | 3.20 | 3.40 |
| Cost at 40% | **3.89** | 3.11 | 2.79 | 2.91 |
| Correct facts at 40% | **3.89** | 3.11 | 3.54 | 3.66 |
| Cost without weight | 3.81 | 3.19 | 3.31 | **4.19** |
| Effort at 40% | 3.60 | **3.69** | 2.74 | 3.39 |

: Totals under other weightings {#tbl-sensitivity}

Templates pass the 55% in no category. By our own condition they are not eligible, and the table shows them only for comparison.

The recommendation changes in two cases, and both describe a real position. If money did not matter, people would write every text. If all that counted were to avoid a new system, the module would win by a small margin. We do not hold either position, but a reader who does should know that the matrix would support it.

The more the correctness of facts weighs, the closer templates come. That result shaped the solution in the next section.

# Recommendation {#sec-recommendation}

Fund the **writing tool on our gateway for clothing and home**. Release clothing first, and home when a second sample confirms it. Decline electronics. The expected saving falls from 380,000 to **210,000 euros a year** [@prt-handbook-4-3], and this time there is a test behind it (@tbl-saving).

Home needs the second sample because 33 usable texts of 50 are a thin proof. With so few cases, the true share may lie anywhere between about 52% and 78%, and the lower end is under our mark. Clothing, with 81 of 100, is safe.

The four options were presented as rivals, and the best solution uses two of them. Exact facts such as size, material and care come from a template, because a model that repeats a known fact from memory can only add errors [@prt-handbook-5-4]. The tool writes the prose around them. We did not test this combination. Before the release it runs on the same 200 products, and it must do at least as well as the tool alone. @fig-text shows the way of one text.

```diagram
type: swimlane
id: fig-text
title: "How one description is made"
alt: "The product system supplies the attributes. If the required attributes are complete, the template writes the lines with exact facts and the writing tool drafts the prose. An editor reads every text, corrects it where needed and the product system publishes it. If attributes are missing, the product goes back to the buyer, who completes them."
lanes:
  - {id: buyer, label: Buyer}
  - {id: pim, label: Product system}
  - {id: tool, label: Writing tool}
  - {id: editor, label: Product editor}
steps:
  - {id: check, lane: pim, kind: decision, label: "Data complete?", at: 0}
  - {id: fill, lane: buyer, kind: task, label: Completes attributes, at: 0}
  - {id: facts, lane: pim, kind: task, label: "Template writes the facts", at: 1}
  - {id: prose, lane: tool, kind: task, label: Drafts the prose, at: 2}
  - {id: read, lane: editor, kind: task, label: "Reads and corrects", at: 3}
  - {id: publish, lane: pim, kind: task, label: Publishes, at: 4}
flows:
  - {from: check, to: fill, label: "no"}
  - {from: check, to: facts, label: "yes"}
  - {from: facts, to: prose}
  - {from: prose, to: read}
  - {from: read, to: publish}
```

The module of the suite loses for a reason that is not in its texts. Its supplier may change the model without telling us, and we learned in August what a silent change in a purchased suite can do. If the supplier offers notice and a fixed model version, the module deserves a second look at the next renewal.

## Electronics {#sec-electronics}

Electronics is **declined with a condition**. The condition is that the attributes of the category's main products are complete. The owner is the merchandising data owner, and the review is in autumn 2026. The test cases are kept, so a second attempt takes days.

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation | Owner |
| :--- | :--- | :--- |
| Editors stop reading once most texts are good | Each month 40 published texts are judged again by a second editor | Head of product content |
| Written faster, published at the same speed | Time from product data to publication is measured, not writing time alone | Head of product content |
| Consumption grows with regenerated texts | Limit per month at the gateway; a text is generated again only when its data changed | Writing tool administrator |
| "Usable" means something else to each editor | One-page definition with ten examples before the release | Product editors |
| The tool is used for electronics anyway | The category is blocked in the tool | Writing tool administrator |

: Risks of the recommended solution {#tbl-risks}

# Decision and Next Steps {#sec-decision}

The merchandise director approved the recommendation on 7 November 2025. The use is proposed to the investment committee with 160,000 euros for the first year [@prt-handbook-6-6] and with the merchandise director as the person who answers for the saving. The committee decides on 21 November.

1. The one-page definition of a usable text is ready by 5 December, first for clothing.
2. The combination of template and tool runs on the 200 products of this test by 12 December.
3. The tool is connected to the gateway during the winter peak and released for clothing in January.
4. Home follows when 200 more texts, judged by the written definition, confirm the 55%.
5. Writing and correction time are measured for the first 500 texts against the baseline.
6. The published result of this experiment, with electronics in the first line, goes to the list where the proposal started.
