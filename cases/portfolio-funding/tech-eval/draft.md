# Technology Evaluation: Product Descriptions

*One of the eighteen tests: 200 products, four ways to write about them, and a category we decline*

2025-11-07
<a id="sec-context_and_question"></a>

# Context and Question

Merchandising proposed generated descriptions for the entire catalogue and expected to save 380,000 euros a year [1]. The triage of October sent the proposal to a test, because the figure rested on something nobody had measured: the share of generated texts that an editor can publish without rewriting them. If the editor has to rewrite, the text costs as much as before, plus the reading.

Finance calculated the point at which the tool pays for itself. At least **55%** of the texts must be usable [1]. The question of this evaluation is therefore narrower than "should we use AI for texts": *which way of producing them passes 55%, and in which categories?*

The evaluation is written for the merchandise director, who decides, and for the investment committee, which funds the use on 21 November as part of the portfolio. Product content is an efficiency use in our strategy: any competitor can generate descriptions [2]. We look for a sound standard solution and not for an advantage.

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

- **Writing tool on our gateway.** A standard content tool, rented per editor. It sends our product data and style guide to an approved model through our own gateway, under our contract and with a spending limit.
- **Module of the product information suite.** The text generator that the supplier of our product information system has added to the suite. It runs on a model that the supplier chooses.
- **Templates without AI.** Sentences with gaps, filled from the product attributes by a rule: "Shirt in {material}, {fit}, washable at {temperature}".
- **Editors and an agency.** Today's method with more capacity: our own editors for the main ranges and an agency for the rest.

The third option is here on purpose. Every use in this round had to be compared with a solution without AI [3]. Training a model of our own on 48,000 articles was left out before the test, because it would build an advantage in a field where we have decided to have none.

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

The 55% is a condition, not a criterion. An option that misses it in a category is not eligible for that category, whatever its total. The five criteria compare the options beyond that point; the groups follow ISO/IEC 25010, with cost added.

<a id="tbl-anchors"></a>**Table 1.** Criteria, weights and anchors

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Usable texts | 30% | Under 40% | 55% to 60% | Over 90% |
| Correct facts | 20% | Over 30 wrong in 200 | 10 to 15 wrong | None wrong |
| Cost per published text | 20% | Over 22 euros | 13 to 16 euros | Under 6 euros |
| Control of model and data | 15% | Supplier decides alone | Contract with notice of changes | Ours to read, record and exchange |
| Effort to introduce and keep | 15% | New system and new roles | A new tool with training | Installed, nothing to maintain |

The weights were agreed on 10 October, before the first text was generated [4].

<a id="sec-experiment"></a>

# The Experiment

**One question:** what share of the texts can be published without rewriting? **Real cases:** 200 products drawn at random from the launches of the summer, 100 in clothing, 50 in home and 50 in electronics. **Time:** two weeks, from 13 to 24 October. **Criterion:** 55%, signed by the merchandise director and the finance partner before the start [1] [4].

Two editors judged all texts without knowing how each had been written. They answered two questions per text: would you publish it as it is, and does it contain a fact that the product data contradicts? They disagreed on 23 of the 200 products for the winning option. A third editor decided those, and the disagreement is a result in itself: we do not yet have a written definition of a usable text.

<a id="tbl-usable"></a>**Table 2.** Share of usable texts per category

| Usable without rewriting | Clothing | Home | Electronics | All 200 |
| :--- | ---: | ---: | ---: | ---: |
| Writing tool on our gateway | **81%** | **66%** | 34% | 66% |
| Module of the suite | 72% | 56% | 28% | 57% |
| Templates without AI | 44% | 48% | 40% | 44% |
| Editors and an agency | 97% | 96% | 92% | 96% |

The shares for clothing and electronics with the writing tool are the ones the funding decision rests on [1]; the others come from the same two weeks [4].

<a id="tbl-errors"></a>**Table 3.** Errors and cost, including the texts that had to be rewritten

| | Wrong facts in 200 texts | Cost per published text |
| :--- | ---: | ---: |
| Writing tool on our gateway | 7 | 12 euros |
| Module of the suite | 13 | 15 euros |
| Templates without AI | 0 | 18 euros |
| Editors and an agency | 5 | 28 euros |

A text written by an editor costs 28 euros. The cost of the other options is 2 to 3 euros for producing and reading a draft, plus 28 euros for each draft that has to be rewritten [4]. That is why templates, almost free to run, come out as expensive. Licences, training and the monthly samples are not in this table. They are fixed costs, and the 55% is the share at which the savings cover them.

<a id="sec-money"></a>

## From the share to the money

A usable draft saves the 28 euros of an editor's text, and every draft costs about 2.50 euros to produce and read. At a usable share of 55%, a text therefore saves 28 × 55% − 2.50 = 12.90 euros. That is also the fixed cost per text, since the tool is rented per editor and the samples grow with the number of texts. The table applies this to the texts we publish in a year [4].

<a id="tbl-saving"></a>**Table 4.** Yearly saving of the writing tool by category

| Per year | Clothing | Home | Clothing and home | Electronics |
| :--- | ---: | ---: | ---: | ---: |
| New texts | 9,500 | 1,150 | 10,650 | 4,250 |
| Usable share | 81% | 66% | | 34% |
| Saving per text, euros | 20.18 | 15.98 | | 7.02 |
| **Saving in editors' work, euros** | 191,710 | 18,377 | **210,087** | 29,835 |
| Fixed cost at 12.90 a text, euros | 122,550 | 14,835 | 137,385 | 54,825 |
| Left after fixed cost, euros | 69,160 | 3,542 | 72,702 | −24,990 |

The proposal's 380,000 euros are the same calculation for all 14,900 texts, with every draft usable. Both figures count the work saved and not the money left, which is about 73,000 euros a year for the two categories. Home adds little to it. It is funded because the tool, the definition and the samples exist already once clothing has them.

<a id="sec-surprises"></a>

## Three things we did not expect

**The average would have misled us.** Across all 200 products, the winning option reaches 66%, well above 55%. Funded on the average, we would have bought the tool for the entire catalogue and rewritten two of every three texts in electronics.

**Electronics fails with every generator, and even templates do better.** The cause is the product data. Of the attributes that a buyer of electronics looks for, a large part is missing in our product system. A template leaves the gap visible. A language model writes around it, and the text reads well and says nothing.

**People also make mistakes.** The editors' texts had five wrong facts, nearly as many as the tool's seven. We had never counted ours.

<a id="sec-limits"></a>

## What the experiment does not show

It says nothing about whether customers buy more, whether search engines rank the pages differently, or how editors will read the thousandth text. The editors compared the texts with the product data. They were not asked to judge anything else.

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Writing tool on our gateway | Module of the product information suite | Templates without AI | Editors and an agency |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Usable texts | Functional Suitability | 30% | 4 | 3 | 2 | 5 |
| Correct facts | Reliability | 20% | 4 | 3 | 5 | 4 |
| Cost per published text | Cost | 20% | 4 | 3 | 2 | 1 |
| Control of model and data | Security | 15% | 4 | 2 | 5 | 4 |
| Effort to introduce and keep | Maintainability | 15% | 3 | 5 | 2 | 3 |
| **Weighted Total** |  |  | **3.85** | 3.15 | 3.05 | 3.55 |
| **Rank** |  |  | **1** | 3 | 4 | 2 |

<a id="tbl-rationale"></a>**Table 6.** Why each option scored as it did

| Criterion | Tool on our gateway | Module of the suite | Templates | Editors and agency |
| :--- | :--- | :--- | :--- | :--- |
| Usable texts | 4: passes in clothing and home | 3: passes, narrowly in home | 2: passes nowhere | 5: passes everywhere |
| Correct facts | 4: 7 wrong in 200 | 3: 13 wrong in 200 | 5: none | 4: 5 wrong in 200 |
| Cost per published text | 4: 12 euros | 3: 15 euros | 2: 18 euros | 1: 28 euros |
| Control of model and data | 4: our contract and limit; prompts sit in the tool | 2: supplier changes the model without notice | 5: a rule we can read | 4: agency contract with our data terms |
| Effort to introduce and keep | 3: a new tool and training | 5: already installed | 2: one rule per product type, about 140 | 3: no system; recruiting and briefing |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

<a id="tbl-sensitivity"></a>**Table 7.** Totals under other weightings

| Weighting | Tool | Module | Templates | Editors |
| :--- | ---: | ---: | ---: | ---: |
| As agreed | **3.85** | 3.15 | 3.05 | 3.55 |
| All criteria equal | **3.80** | 3.20 | 3.20 | 3.40 |
| Cost at 40% | **3.89** | 3.11 | 2.79 | 2.91 |
| Correct facts at 40% | **3.89** | 3.11 | 3.54 | 3.66 |
| Cost without weight | 3.81 | 3.19 | 3.31 | **4.19** |
| Effort at 40% | 3.60 | **3.69** | 2.74 | 3.39 |

Templates pass the 55% in no category. By our own condition they are not eligible, and the table shows them only for comparison.

The recommendation changes in two cases, and both describe a real position. If money did not matter, people would write every text. If all that counted were to avoid a new system, the module would win by a small margin. We do not hold either position, but a reader who does should know that the matrix would support it.

The more the correctness of facts weighs, the closer templates come. That result shaped the solution in the next section.

<a id="sec-recommendation"></a>

# Recommendation

Fund the **writing tool on our gateway for clothing and home**. Release clothing first, and home when a second sample confirms it. Decline electronics. The expected saving falls from 380,000 to **210,000 euros a year** [1], and this time there is a test behind it ([Table 4](#tbl-saving)).

Home needs the second sample because 33 usable texts of 50 are a thin proof. With so few cases, the true share may lie anywhere between about 52% and 78%, and the lower end is under our mark. Clothing, with 81 of 100, is safe.

The four options were presented as rivals, and the best solution uses two of them. Exact facts such as size, material and care come from a template, because a model that repeats a known fact from memory can only add errors [3]. The tool writes the prose around them. We did not test this combination. Before the release it runs on the same 200 products, and it must do at least as well as the tool alone. [Figure 1](#fig-text) shows the way of one text.

<a id="fig-text"></a>

![The product system supplies the attributes. If the required attributes are complete, the template writes the lines with exact facts and the writing tool drafts the prose. An editor reads every text, corrects it where needed and the product system publishes it. If attributes are missing, the product goes back to the buyer, who completes them.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: How one description is made

The module of the suite loses for a reason that is not in its texts. Its supplier may change the model without telling us, and we learned in August what a silent change in a purchased suite can do. If the supplier offers notice and a fixed model version, the module deserves a second look at the next renewal.

<a id="sec-electronics"></a>

## Electronics

Electronics is **declined with a condition**. The condition is that the attributes of the category's main products are complete. The owner is the merchandising data owner, and the review is in autumn 2026. The test cases are kept, so a second attempt takes days.

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 8.** Risks of the recommended solution

| Risk | Mitigation | Owner |
| :--- | :--- | :--- |
| Editors stop reading once most texts are good | Each month 40 published texts are judged again by a second editor | Head of product content |
| Written faster, published at the same speed | Time from product data to publication is measured, not writing time alone | Head of product content |
| Consumption grows with regenerated texts | Limit per month at the gateway; a text is generated again only when its data changed | Writing tool administrator |
| "Usable" means something else to each editor | One-page definition with ten examples before the release | Product editors |
| The tool is used for electronics anyway | The category is blocked in the tool | Writing tool administrator |

<a id="sec-decision"></a>

# Decision and Next Steps

The merchandise director approved the recommendation on 7 November 2025. The use is proposed to the investment committee with 160,000 euros for the first year [5] and with the merchandise director as the person who answers for the saving. The committee decides on 21 November.

1. The one-page definition of a usable text is ready by 5 December, first for clothing.
2. The combination of template and tool runs on the 200 products of this test by 12 December.
3. The tool is connected to the gateway during the winter peak and released for clothing in January.
4. Home follows when 200 more texts, judged by the written definition, confirm the 55%.
5. Writing and correction time are measured for the first 500 texts against the baseline.
6. The published result of this experiment, with electronics in the first line, goes to the list where the proposal started.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 4.3: The Business Case Under Uncertainty*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch04-ai-value-economics-and-funding.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 2.3: Where AI Creates Advantage*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch02-ai-strategy-and-ambition.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 5.4: When AI Is Not the Answer*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch05-use-case-discovery-and-intake.qmd
4. DocForge enterprise AI governance examples (2026). *Portfolio funding case: illustrative assumptions (cases/portfolio-funding/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 6.6: Worked Example — From Thirty-One Proposals to Twelve Funded*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch06-portfolio-prioritization-and-roadmap.qmd
