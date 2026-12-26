# A Second Provider for Six Critical Uses and a Third for Sensitive Data

2026-06-26
<a id="sec-context"></a>

# Context and Problem Statement

Eight of our twelve funded uses depend on one model provider [1]. The gateway makes a change technically easy: one line of configuration. Behaviour is the difficult part. Answers become longer, a format breaks, and a rule that worked is ignored [2].

The order assistant has had a tested second model since its launch in March. It comes from the same provider. It helps when a version is withdrawn, and it does not help when the provider fails [3].

Which provider, if any, should stand behind the six critical uses, and does the same choice fit data on applicants and employees?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- A switch within one hour.
- Processing in the European Union.
- Nine languages.
- Answers at most three percentage points worse than those of the first model.
- At most 90,000 euros a year in addition.
- A decision within four months [1].

The board of directors had added a wish: "digital sovereignty in AI". We translated it into three classes of use [4]. Class A needs a provider under EU law and keys of our own. Class B needs processing in the EU and, for critical uses, a tested alternative. Class C has no further conditions. Every use in class A would have cost 1.9 million euros [4].

<a id="sec-options"></a>

# Considered Options

- Stay with one provider and two of its models
- Provider B for critical uses and C for class A
- Provider C for critical uses and class A
- Provider D for critical uses and C for class A
- Open-weight model E for critical uses and class A

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Provider B for critical uses and C for class A", because it meets all conditions within the budget and gives twelve months of notice before a version ends. B is a large provider that we reach through our cloud platform. C is a European provider. The two uses of class A need only four languages, and there its answers pass.

Eleven offers were reduced to four by the knock-out criteria. We tested these with 2,400 cases, at least 40 for each use and language [1]. The first provider is called A in this record. Staying with one provider was not tested, since it fails the first condition.

<a id="tbl-candidates"></a>**Table 1.** Candidates in the final test [1]

| Candidate | Quality against the first model | Notice for versions | Yearly cost | Conditions met |
| :--- | ---: | :--- | ---: | :--- |
| **B, cloud platform** | **−2 points** | **12 months** | **71,000 euros** | **All** |
| C, European | −4 points | 12 months | 66,000 euros | Quality missed in three languages |
| D, direct | −1 point | 6 months | 84,000 euros | All, but over budget together with C |
| E, own operation | −7 points | Unlimited | 210,000 euros | Quality and budget missed |

**Class A was compared separately**, with 320 cases from the two uses, which belong to human resources and stand outside the twelve [3]. B and D were excluded, since neither of them is under EU law. C stayed one point below the first model. E stayed five points below it, and its operation would cost more than both uses bring. These two uses have no second provider. They can wait for a week, and people can do the work.

**B had a head start, and we say so.** Two colleagues had used it since April through the existing cloud contract. To be fair, all four candidates received the same cases, and the assessors did not know which answer came from which model [3].

The diagram shows what the order assistant depends on after the decision.

<a id="fig-layers"></a>

![In the business layer, the order service serves the customer. In the application layer, the order assistant realizes the service and is served by the model gateway. In the technology layer, provider one and provider B both serve the gateway, and the cloud region in the European Union serves the gateway.](draft_files/diagram-1.svg)

Figure 1. Layered view diagram: Order assistant with two providers

<a id="sec-consequences"></a>

## Consequences

- Good, because each critical use has an alternative that was tested with its own cases.
- Good, because the 2,400 cases stay. About half of the 95 days of work went into them [1], and the next change of version will use them.
- Good, because every new use can choose among three contracts. Today 91% of calls go to one provider [1].
- Neutral, because the board of directors preferred C for all uses for reasons of sovereignty. We repeat the test in June 2027.
- Bad, because three contracts cost 78,000 euros a year more than one [1].
- Bad, because each critical use now has two prompts to maintain, and the second one is easily forgotten.
- Bad, because the alternative is billed by a platform that we also use for other things. A dispute about one would touch both.

<a id="sec-confirmation"></a>

## Confirmation

The evaluation service runs the cases of the six uses on both models before each release. The gateway switches to the second model only if its last passed test covers the current prompt and the current policies. The switch is exercised once a year. The share of calls per provider goes to the AI governance board every quarter.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-one"></a>

## Stay with one provider and two of its models

- Good, because it costs nothing more and keeps one contract with the best price.
- Good, because it covers the most frequent case, the end of a version.
- Bad, because an outage, a new price or a change of terms reaches eight uses at once.

<a id="sec-option-b"></a>

## Provider B for critical uses and C for class A

- Good, because twelve months of notice give us two test cycles.
- Good, because the offer includes reserved capacity for our volume at no further cost, to be activated by us [3].
- Good, because access, invoices and keys follow rules that we already operate.
- Bad, because two languages are visibly weaker, at three points below the first model.

<a id="sec-option-c"></a>

## Provider C for critical uses and class A

- Good, because its contract, its operation and its keys are under EU law.
- Bad, because Czech, Slovak and Hungarian miss the threshold, and customers use all three.
- Good for class A, because in its four languages it is one point below the first model.

<a id="sec-option-d"></a>

## Provider D for critical uses and C for class A

- Good, because its answers are closest to those of the first model.
- Neutral, because a direct contract gives us our own contact.
- Bad, because six months of notice are the minimum that we accept for important uses.
- Bad, because with C for class A it costs 91,000 euros and exceeds the limit by a thousand. We would have asked for the money if B had failed.

<a id="sec-option-e"></a>

## Open-weight model E for critical uses and class A

- Good, because nobody can change or withdraw it.
- Bad, because seven points are too many for customers.
- Bad, because our volume would use the hardware for about 15% of the time, and the price per call is computed at 80% [3].

<a id="sec-more"></a>

# More Information

The matrix has 34 criteria per provider, with evidence for each [1]. The calculation over three years is in the total cost of ownership of the same date. We would decide again if B changes its terms, if C passes in nine languages, or if fewer than four uses remain critical.

The six critical uses are the order assistant, the agents' copilot, the store assistant, the call summaries, the delivery-note matching and the invoice reader [3]. The store assistant is the use that the portfolio calls policy search for stores. The call summaries come from a supplier, whose product has called models through our gateway since June.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 18.6: Worked Example — Choosing a Second Model Provider*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch18-sourcing-models-and-vendors.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 16.4: Multi-Provider and Portability Strategy*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch16-shared-ai-platform-strategy.qmd
3. DocForge enterprise AI governance examples (2026). *One access, second provider case: illustrative assumptions (cases/one-access-second-provider/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 18.4: Concentration, Sovereignty and Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch18-sourcing-models-and-vendors.qmd
