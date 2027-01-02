# Total Cost of Ownership: A Second Model Provider

*What six tested alternatives cost, and why the calculation does not pay for them*

2026-06-26
<a id="sec-executive_summary"></a>

# Executive Summary

Provider B for our six critical uses and provider C for two sensitive ones cost **333,000 euros over three years**, undiscounted. B alone accounts for 312,000 of them. Discounted at 3.5%, the present value is about 312,000 euros for both and 292,000 for B. The outages that it avoids would cost us about 13,500 euros in the same time, also undiscounted [1]. The calculation is negative, and no assumption that we can support turns it around.

We recommend it nevertheless. The finance partner asked that this be said on the first page: **it is insurance with a known price, not an investment.** What the money buys is a customer service that does not stop with one supplier, and the time to say no when that supplier changes its price or its terms.

Provider B is the cheapest of the candidates that meet the threshold for quality.

This document follows [FinOps Framework cost categories](https://www.finops.org/framework/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_assumptions"></a>

# Scope and Assumptions

The calculation covers the use of models by the twelve funded uses, and by two uses of human resources in class A, for three years from July 2026. It contains the contracts, our own work on the second model and one change in the gateway.

It does not contain the gateway itself, which we need in every scenario, nor the 95 days of the selection [2]. These are spent, and they are the same for all. **One more cost is left out on purpose:** one of the two uses of class A must change its provider, for 70,000 euros once [3]. It follows from the classes that the board of directors has approved, and it arises whichever candidate wins. The budget must contain it nevertheless.

<a id="tbl-assumptions"></a>**Table 1.** Assumptions

| Assumption | Value | Source |
| :--- | :--- | :--- |
| Yearly use of models at the first provider | 182,000 euros after consolidation | Derived from the saving of about 140,000 euros [4] |
| Yearly cost of the candidates | 84,000, 71,000, 66,000 and 210,000 euros | Offers [2] |
| Provider C for the two class A uses | 7,000 euros a year | Difference between 78,000 and 71,000 euros [2] |
| Second prompts and tests | 36 days a year, 6 for each critical use | Experience of the platform team [1] |
| Day of internal work | 640 euros | Finance [1] |
| Discount rate | 3.5% | As in the business case of the assistant |

**How the first line was derived.** The combined contract lowered the price per call by 18%, and a better choice of models lowered the rest by a further 31% [4]. Together, 57% of the old cost remains. If the missing 43% are 140,000 euros, the old cost was about 322,000 and the new one is 182,000.

<a id="sec-cost_model"></a>

# Cost Model

<a id="tbl-categories"></a>**Table 2.** Categories of cost

| Category | What it contains | Behaviour |
| :--- | :--- | :--- |
| Usage | Calls to external models, by contract | Grows with customers; limits per use at the gateway |
| Infrastructure | Reserved capacity for E | Paid whether used or not |
| People | Second prompts, tests at each release, switch in the gateway | Grows with the number of critical uses and not with calls |

The first provider's line is the same in all scenarios. If a use later moves for reasons of price, that line falls and another one rises, and this calculation does not guess it. The 71,000 euros for B contain reserved capacity for our volume, which we must activate [1].

The third line is easily overlooked. **The board's limit of 90,000 euros a year refers to contracts.** B and C together stay below it at 78,000. With our own work it is 101,000. We show both numbers, because the people come from the same two teams that build the next use.

<a id="sec-scenarios_compared"></a>

# Scenarios Compared

<a id="tbl-tco-comparison"></a>**Table 3.** Scenario comparison

| Scenario | Total cost | NPV | Total benefits | ROI | Payback (year) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| One provider | €546,000.00 | €509,897.93 | €0.00 | -100.0% | — |
| B on the cloud platform | €879,000.00 | €821,848.77 | €13,500.00 | -98.5% | — |
| C European | €864,000.00 | €807,840.59 | €13,500.00 | -98.4% | — |
| D direct | €918,000.00 | €858,270.05 | €13,500.00 | -98.5% | — |
| E own operation | €1,296,000.00 | €1,211,276.31 | €13,500.00 | -99.0% | — |

<a id="tbl-tco-1"></a>**Table 4.** One provider — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €0.00 | €182,000.00 | €182,000.00 | €182,000.00 |
| 2 | €0.00 | €182,000.00 | €182,000.00 | €364,000.00 |
| 3 | €0.00 | €182,000.00 | €182,000.00 | €546,000.00 |
| **Total** | **€0.00** | **€546,000.00** | **€546,000.00** | **€546,000.00** |

<a id="tbl-tco-2"></a>**Table 5.** B on the cloud platform — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €30,000.00 | €283,000.00 | €313,000.00 | €313,000.00 |
| 2 | €0.00 | €283,000.00 | €283,000.00 | €596,000.00 |
| 3 | €0.00 | €283,000.00 | €283,000.00 | €879,000.00 |
| **Total** | **€30,000.00** | **€849,000.00** | **€879,000.00** | **€879,000.00** |

<a id="tbl-tco-3"></a>**Table 6.** C European — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €30,000.00 | €278,000.00 | €308,000.00 | €308,000.00 |
| 2 | €0.00 | €278,000.00 | €278,000.00 | €586,000.00 |
| 3 | €0.00 | €278,000.00 | €278,000.00 | €864,000.00 |
| **Total** | **€30,000.00** | **€834,000.00** | **€864,000.00** | **€864,000.00** |

<a id="tbl-tco-4"></a>**Table 7.** D direct — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €30,000.00 | €296,000.00 | €326,000.00 | €326,000.00 |
| 2 | €0.00 | €296,000.00 | €296,000.00 | €622,000.00 |
| 3 | €0.00 | €296,000.00 | €296,000.00 | €918,000.00 |
| **Total** | **€30,000.00** | **€888,000.00** | **€918,000.00** | **€918,000.00** |

<a id="tbl-tco-5"></a>**Table 8.** E own operation — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €30,000.00 | €422,000.00 | €452,000.00 | €452,000.00 |
| 2 | €0.00 | €422,000.00 | €422,000.00 | €874,000.00 |
| 3 | €0.00 | €422,000.00 | €422,000.00 | €1,296,000.00 |
| **Total** | **€30,000.00** | **€1,266,000.00** | **€1,296,000.00** | **€1,296,000.00** |

[Figure 1](#fig-price) shows the yearly price of the alternatives above "one provider", without the work in the first year.

<a id="fig-price"></a>

![Yearly additional cost: provider D 114,000 euros, provider B 101,000 euros, provider C 96,000 euros but below the quality threshold, own operation 240,000 euros and below the threshold.](draft_files/diagram-1.svg)

Figure 1. Key figures diagram: Yearly price of an alternative, contracts and own work

C is 5,000 euros cheaper than B, and it is not an option for customers in three languages. E has a price per call that looks attractive at 80% use. Ours would be about 15%, since stores and customers sleep at night [1].

<a id="sec-benefits_and_roi"></a>

# Benefits and ROI

We count only what we can measure, the additional work when the models are not available.

<a id="tbl-outage"></a>**Table 9.** Value of an avoided outage [1]

| Input | Value |
| :--- | ---: |
| Contacts an hour in service hours | about 108 |
| Of these, started with the assistant (60%) | 65 |
| Of these, solved without an agent (46%) | 30 |
| Cost of a contact with an agent | 3.10 euros |
| **Additional cost in customer service an hour** | **about 93 euros** |
| Slower work without copilot and store assistant, an hour | about 207 euros |
| Hours of provider outage a year, in service hours | 15 |
| **Avoided cost a year** | **4,500 euros** |

To pay for itself, provider B would have to avoid about 350 hours of outage a year: 312,000 euros over three years are 104,000 a year, at 300 euros an hour. That is almost an hour every day. Provider C is not in this comparison, because the uses of class A can wait and it avoids no outage of the critical ones. The 15 hours in the table are already cautious, since the first provider was silent for two hours in the first half of 2026 [1].

**What we do not count.** A customer who does not get through before Christmas may not order again. A provider that knows we cannot leave has no reason to negotiate. When a version ends, we can choose the date. The AI governance board weighed these three points, and none of them has a figure in this document, because we could only have invented one.

<a id="sec-sensitivity_and_risks"></a>

# Sensitivity and Risks

<a id="tbl-sensitivity"></a>**Table 10.** Sensitivity [1]

| Change | Effect on B over three years | Would it change the choice? |
| :--- | ---: | :--- |
| Volume of the critical uses doubles | +213,000 euros | No; D grows in the same way |
| Only four uses remain critical | about −94,000 euros | No; the question of need returns |
| Provider C passes in nine languages | −15,000 euros with C for all | Yes, C would be chosen |
| Outages ten times as long | −121,500 euros | No; still no gain |
| The first provider raises its price by 20% | +109,200 euros in every scenario | No; but it could then be answered |

The largest financial risk is neglect. If nobody maintains the second prompts, we save 23,000 euros a year and pay 78,000 for an alternative that does not work.

<a id="sec-recommendation"></a>

# Recommendation

Approve **B for the six critical uses and C for the two uses of class A**, with 78,000 euros a year for contracts, 23,000 euros of internal work and 30,000 euros once. The approval should contain three conditions:

1. The internal work stands in the plans of the use teams and not only in this document.
2. The number of critical uses is confirmed each year. A use that can wait for a day does not need an alternative.
3. The board reviews the insurance after two years, with the outages that really occurred.

# References

1. DocForge enterprise AI governance examples (2026). *One access, second provider case: illustrative assumptions (cases/one-access-second-provider/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 18.6: Worked Example — Choosing a Second Model Provider*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch18-sourcing-models-and-vendors.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 18.4: Concentration, Sovereignty and Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch18-sourcing-models-and-vendors.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 16.6: Worked Example — Consolidating Five Model Accesses into One*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch16-shared-ai-platform-strategy.qmd
