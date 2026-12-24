---
title: "Total Cost of Ownership: A Second Model Provider"
subtitle: "What six tested alternatives cost, and why the calculation does not pay for them"
doc_type: "tco"
currency: "EUR"
horizon_years: 3
discount_rate: 3.5
scenarios:
  - "One provider"
  - "B on the cloud platform"
  - "C European"
  - "D direct"
  - "E own operation"
language: "en"
date: "2026-06-26"
diagram_style: classic
data:
  costs: "data/costs.csv"
  benefits: "data/benefits.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Finance partner"
  reviewers:
    - "Enterprise AI architect"
    - "AI platform team"
    - "Procurement"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2026-06-26"
      author: "Finance partner and enterprise AI architect"
      changes: "Five scenarios for the decision on a second provider"
---

# Executive Summary {#sec-executive_summary}

Provider B for our six critical uses and provider C for two sensitive ones cost **333,000 euros over three years**, undiscounted. B alone accounts for 312,000 of them. Discounted at 3.5%, the present value is about 312,000 euros for both and 292,000 for B. The outages that it avoids would cost us about 13,500 euros in the same time, also undiscounted [@prov-assumptions]. The calculation is negative, and no assumption that we can support turns it around.

We recommend it nevertheless. The finance partner asked that this be said on the first page: **it is insurance with a known price, not an investment.** What the money buys is a customer service that does not stop with one supplier, and the time to say no when that supplier changes its price or its terms.

Provider B is the cheapest of the candidates that meet the threshold for quality.

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

The calculation covers the use of models by the twelve funded uses, and by two uses of human resources in class A, for three years from July 2026. It contains the contracts, our own work on the second model and one change in the gateway.

It does not contain the gateway itself, which we need in every scenario, nor the 95 days of the selection [@prov-handbook-18-6]. These are spent, and they are the same for all. **One more cost is left out on purpose:** one of the two uses of class A must change its provider, for 70,000 euros once [@prov-handbook-18-4]. It follows from the classes that the board of directors has approved, and it arises whichever candidate wins. The budget must contain it nevertheless.

| Assumption | Value | Source |
| :--- | :--- | :--- |
| Yearly use of models at the first provider | 182,000 euros after consolidation | Derived from the saving of about 140,000 euros [@prov-handbook-16-6] |
| Yearly cost of the candidates | 84,000, 71,000, 66,000 and 210,000 euros | Offers [@prov-handbook-18-6] |
| Provider C for the two class A uses | 7,000 euros a year | Difference between 78,000 and 71,000 euros [@prov-handbook-18-6] |
| Second prompts and tests | 36 days a year, 6 for each critical use | Experience of the platform team [@prov-assumptions] |
| Day of internal work | 640 euros | Finance [@prov-assumptions] |
| Discount rate | 3.5% | As in the business case of the assistant |

: Assumptions {#tbl-assumptions}

**How the first line was derived.** The combined contract lowered the price per call by 18%, and a better choice of models lowered the rest by a further 31% [@prov-handbook-16-6]. Together, 57% of the old cost remains. If the missing 43% are 140,000 euros, the old cost was about 322,000 and the new one is 182,000.

# Cost Model {#sec-cost_model}

| Category | What it contains | Behaviour |
| :--- | :--- | :--- |
| Usage | Calls to external models, by contract | Grows with customers; limits per use at the gateway |
| Infrastructure | Reserved capacity for E | Paid whether used or not |
| People | Second prompts, tests at each release, switch in the gateway | Grows with the number of critical uses and not with calls |

: Categories of cost {#tbl-categories}

The first provider's line is the same in all scenarios. If a use later moves for reasons of price, that line falls and another one rises, and this calculation does not guess it. The 71,000 euros for B contain reserved capacity for our volume, which we must activate [@prov-assumptions].

The third line is easily overlooked. **The board's limit of 90,000 euros a year refers to contracts.** B and C together stay below it at 78,000. With our own work it is 101,000. We show both numbers, because the people come from the same two teams that build the next use.

# Scenarios Compared {#sec-scenarios_compared}

<!-- tco-summary -->

@fig-price shows the yearly price of the alternatives above "one provider", without the work in the first year.

```diagram
type: stats
id: fig-price
title: "Yearly price of an alternative, contracts and own work"
alt: "Yearly additional cost: provider D 114,000 euros, provider B 101,000 euros, provider C 96,000 euros but below the quality threshold, own operation 240,000 euros and below the threshold."
items:
  - {value: "101,000 €", label: "B cloud platform", text: "Passes, within the limit"}
  - {value: "96,000 €", label: "C European", text: "Fails in three languages"}
  - {value: "114,000 €", label: "D direct", text: "Passes, over the limit"}
  - {value: "240,000 €", label: "E own operation", text: "Fails on quality"}
```

C is 5,000 euros cheaper than B, and it is not an option for customers in three languages. E has a price per call that looks attractive at 80% use. Ours would be about 15%, since stores and customers sleep at night [@prov-assumptions].

# Benefits and ROI {#sec-benefits_and_roi}

We count only what we can measure, the additional work when the models are not available.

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

: Value of an avoided outage [@prov-assumptions] {#tbl-outage}

To pay for itself, provider B would have to avoid about 350 hours of outage a year: 312,000 euros over three years are 104,000 a year, at 300 euros an hour. That is almost an hour every day. Provider C is not in this comparison, because the uses of class A can wait and it avoids no outage of the critical ones. The 15 hours in the table are already cautious, since the first provider was silent for two hours in the first half of 2026 [@prov-assumptions].

**What we do not count.** A customer who does not get through before Christmas may not order again. A provider that knows we cannot leave has no reason to negotiate. When a version ends, we can choose the date. The AI governance board weighed these three points, and none of them has a figure in this document, because we could only have invented one.

# Sensitivity and Risks {#sec-sensitivity_and_risks}

| Change | Effect on B over three years | Would it change the choice? |
| :--- | ---: | :--- |
| Volume of the critical uses doubles | +213,000 euros | No; D grows in the same way |
| Only four uses remain critical | about −94,000 euros | No; the question of need returns |
| Provider C passes in nine languages | −15,000 euros with C for all | Yes, C would be chosen |
| Outages ten times as long | −121,500 euros | No; still no gain |
| The first provider raises its price by 20% | +109,200 euros in every scenario | No; but it could then be answered |

: Sensitivity [@prov-assumptions] {#tbl-sensitivity}

The largest financial risk is neglect. If nobody maintains the second prompts, we save 23,000 euros a year and pay 78,000 for an alternative that does not work.

# Recommendation {#sec-recommendation}

Approve **B for the six critical uses and C for the two uses of class A**, with 78,000 euros a year for contracts, 23,000 euros of internal work and 30,000 euros once. The approval should contain three conditions:

1. The internal work stands in the plans of the use teams and not only in this document.
2. The number of critical uses is confirmed each year. A use that can wait for a day does not need an alternative.
3. The board reviews the insurance after two years, with the outages that really occurred.
