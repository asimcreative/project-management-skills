---
name: project-budget-plan
description: "Builds a bottom-up project budget from the work breakdown and estimates, with labour, non-labour and running costs, a contingency reserve sized from the risk register, a management reserve, a monthly spend profile and a tracker of committed and actual spend against plan. Use when someone asks \"make a project budget\", \"project budget template\", \"how much will this project cost\", \"project cost estimate\", \"how much contingency should I add\", \"contingency vs management reserve\", \"track project spend\", or the budget is one number with nothing behind it."
license: MIT
---

# Project Budget Plan with Contingency Reserve

A project budget that is one number with no workings cannot be defended when someone asks to cut it, and cannot be tracked once spending starts. This skill builds the budget from the bottom up, separates reserves from the base cost, profiles spend over time and sets up a tracker that shows trouble while there is still time to act.

## Gather the inputs

- Work breakdown structure and effort estimates per work package.
- Rates for each role. Ask the user for the figures their finance team uses: internal day rates, contractor rates, agency quotes. Never invent rates.
- Non-labour items: software licences, hosting, hardware, travel, venue, printing, training, external services, fees.
- Currency, whether tax is included or excluded, and whether the budget is capital or operating spend if the organisation splits them. These rules come from the organisation's finance team; ask, do not assume.
- Any fixed budget ceiling or approval thresholds from the charter.

## Cost structure

```text
| WBS ID | Item | Type | Basis | Qty | Rate | Cost | Notes / source |
| 1.2 | Requirements | Labour | BA 8 days + PM 2 days | 10 d | <rate> | ... | rates from finance sheet |
| 1.4.3 | Billing integration | Labour | Dev 9.5 d (PERT) | 9.5 d | <rate> | ... | estimate v2 |
| 1.4 | Test environment | Non-labour | Hosting, 4 months | 4 | <monthly> | ... | vendor quote, date |
| 1.6.2 | Training venue | Non-labour | 2 sessions | 2 | <per day> | ... | to confirm |
```

Every line needs a basis and a source. "Vendor quote dated 3 March" lets anyone check it later.

## Layers of the budget

Keep these as separate lines, never buried inside tasks:

1. **Base estimate:** the sum of all cost lines.
2. **Contingency reserve:** money for known risks, the ones in the risk register. Size it from those risks, for example the expected cost of each significant risk (probability times cost impact) summed, then reviewed for sense. The project manager usually controls its use within agreed rules.
3. **Management reserve:** money for unknown problems, held above the project, often by the sponsor. Using it needs approval. Some organisations do not hold one; ask the user.

The base plus contingency is the figure the project is tracked against. Base plus contingency plus management reserve is the total funding request. Showing the layers stops a common fight: the sponsor seeing padding and cutting it, or the team hiding it inside estimates.

## Worked example of contingency

Hypothetical risks from a register:

| Risk | Probability | Cost if it happens | Expected cost |
|---|---|---|---|
| Billing API needs extra work | 40% | 6,000 | 2,400 |
| Extra round of design changes | 30% | 4,000 | 1,200 |
| Test environment costs more than quoted | 20% | 2,000 | 400 |
| **Total** | | | **4,000** |

The expected cost is 4,000. If one high-impact risk would sink the project, the user may prefer to cover more of its full cost. This is a judgement for the user and sponsor; present the numbers and let them decide.

## Spend profile

Spread each cost line across the months when it will be incurred, following the schedule. The result is a planned spend curve. It tells finance when cash is needed and gives the baseline for tracking. Labour usually follows the resource plan; purchases land when ordered or invoiced, depending on how the organisation records them. Ask which.

## Tracking spend

Track three numbers per line and per month:

- **Planned:** from the spend profile.
- **Committed:** purchase orders raised and contracts signed but not yet paid.
- **Actual:** invoiced or paid, per the finance system.

```text
| Line | Budget | Committed | Actual | Forecast to complete | Forecast at completion | Variance |
```

Forecast at completion = actual + committed not yet invoiced + estimate of remaining work. Variance = budget minus forecast at completion. Spending less than plan is not always good news: it often means work is late. Compare spend with progress; the earned-value-analysis skill does this properly.

## Traps

- **Labour treated as free.** Internal staff time is a real cost even if no invoice arrives. Ask whether the organisation charges it to projects.
- **Forgotten running costs.** Licences, hosting and support after go-live. Show them separately so the sponsor sees the cost of ownership, not just the build.
- **Currency and price drift.** For long projects or foreign suppliers, note the exchange rate and quote date used, and flag the risk.
- **Tax confusion.** Mixing amounts with and without sales tax in one sheet. Pick one and label it.
- **Contingency spent on scope.** Contingency is for risks to the agreed scope. New scope needs a change request and new money.

## Check the budget

- Every line traces to a WBS item and has a source.
- Base, contingency and management reserve are separate and explained.
- Running costs after go-live are shown.
- The spend profile adds up to the total.
- Assumptions on rates, tax and currency are written at the top.

The agent prepares the budget and tracker. Raising purchase orders, approving spend or sending figures to finance are the user's actions, taken after they review the numbers.
