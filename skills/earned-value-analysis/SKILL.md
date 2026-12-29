---
name: earned-value-analysis
description: "Runs earned value analysis on a project: planned value, earned value and actual cost, then cost and schedule variance, CPI, SPI, estimate at completion, variance at completion and the to-complete performance index, with a worked example, a plain reading of what the numbers mean and where they mislead. Use when someone asks \"earned value\", \"EVM\", \"earned value management formulas\", \"calculate CPI and SPI\", \"are we over budget for the work done\", \"estimate at completion\", \"EAC formula\", \"TCPI\", or spend and progress look fine separately but nobody can tell if the project is on track."
license: MIT
---

# Earned Value Analysis (EVM): CPI, SPI, EAC and TCPI

Spend against budget alone says little. Spending 40% of the budget could be fine or terrible depending on how much work is actually done. Earned value puts money, time and progress on one scale, so the project can see early whether it is getting the work it is paying for. This skill calculates the measures, reads them honestly and points out where they mislead.

## The three base numbers

All in money, at a status date:

- **PV, planned value:** the budgeted cost of the work that was scheduled to be done by now. From the baseline spend profile.
- **EV, earned value:** the budgeted cost of the work actually done by now. Sum of (budget of each work package times its percent complete).
- **AC, actual cost:** what the work done so far has really cost, from the finance records, including internal labour if the project tracks it.

Also needed: **BAC, budget at completion**, the total baseline budget (base plus contingency, or base only; state which and be consistent).

## Measuring percent complete

EV is only as good as the progress measure. Agree a rule per work package before tracking starts:

- **0/100:** no credit until finished. Strict; good for short packages.
- **50/50:** half when started, half when finished. Simple, for packages of one or two reporting periods.
- **Milestone weights:** set shares for defined steps (design done 30%, built 70%, tested 100%).
- **Units complete:** records migrated, pages built, sessions delivered, when the work is countable.

Avoid asking people "how far along are you?" Self-reported percentages drift to 90% and stay there.

## Formulas

```text
CV  = EV - AC              cost variance (negative = over cost for work done)
SV  = EV - PV              schedule variance in money (negative = behind)
CPI = EV / AC              cost performance index (below 1 = over cost)
SPI = EV / PV              schedule performance index (below 1 = behind)

EAC (current cost rate continues)   = BAC / CPI
EAC (rest goes to plan)             = AC + (BAC - EV)
EAC (cost and schedule both weigh)  = AC + (BAC - EV) / (CPI x SPI)
ETC = EAC - AC             estimate to complete
VAC = BAC - EAC            variance at completion
TCPI = (BAC - EV) / (BAC - AC)   CPI needed on remaining work to finish on budget
TCPI = (BAC - EV) / (EAC - AC)   use this one once the sponsor has approved a new EAC
```

Check before trusting any result: EV can never exceed BAC, and PV at the planned finish date equals BAC when both are measured the same way (with or without contingency). If either fails, the inputs are wrong, not the project.

## Worked example

Hypothetical project. BAC = 100,000. Status at end of month 4:

- PV = 40,000 (40% of the work was planned by now)
- EV = 32,000 (work worth 32% of the budget is done)
- AC = 38,000

Results:

- CV = 32,000 - 38,000 = -6,000. The done work cost 6,000 more than budgeted.
- SV = 32,000 - 40,000 = -8,000. Behind by work worth 8,000.
- CPI = 32,000 / 38,000 = 0.842 (shown as 0.84). Each unit of money spent produced 0.84 units of planned work. Keep three decimals in the working and round only in the report, or the EACs below drift.
- SPI = 32,000 / 40,000 = 0.80. Work is done at 80% of the planned rate.
- EAC if the cost rate continues = 100,000 / 0.842 = about 118,750 (exactly BAC x AC / EV). VAC = 100,000 - 118,750 = about -18,750.
- EAC if the rest goes to plan = 38,000 + 68,000 = 106,000.
- EAC with cost and schedule pressure: CPI x SPI = 0.842 x 0.80 = 0.674, so EAC = 38,000 + 68,000 / 0.674 = about 138,900.
- TCPI = 68,000 / 62,000 = 1.10. To finish on 100,000, the remaining work must be done 10% more efficiently than planned, while the project has so far run at 0.84.

Present the EACs as a range (here roughly 106,000 to 139,000) and explain which assumption each one makes. Choose the one that fits the cause: a one-off problem that is now fixed suits "rest goes to plan"; a systemic issue such as underestimated work suits the CPI-based forecast.

## Reading the numbers

- A TCPI well above the CPI achieved so far means finishing on budget is unlikely without changing scope, approach or budget. Say so plainly.
- A poor CPI rarely corrects itself without a change in how the work is done. Treat it as a signal to find the cause and act, not to wait for the numbers to recover.
- SPI is measured in money, not days. Near the end of a late project it drifts back to 1.0 because all the planned value is eventually earned. For schedule forecasts late in a project, use the schedule itself, or the earned schedule method if the user knows it.
- SPI does not know about the critical path. An SPI of 1.0 can hide a late critical task offset by early non-critical work. Check the schedule alongside it.
- Look at trends over several periods, not one reading. One month of noise is not a trend.

## Traps

- **Accrual gaps.** Work done but not yet invoiced makes AC look low and CPI look good. Include committed costs for done work or note the gap.
- **Baseline changes.** If an approved change added scope, rebaseline PV and BAC. Otherwise variances mix true performance with scope changes.
- **Contingency in BAC.** Be consistent. Including it hides early overspend; excluding it may make the forecast look worse than the funding.
- **Package too large.** A package lasting months with a 0/100 rule shows no EV until the end. Break it down.

## Output

Give a table of PV, EV, AC, CV, SV, CPI, SPI for this period and earlier periods if available, the EAC range with each assumption explained, the TCPI, and a three to five line summary in plain words for the status report. If the numbers suggest asking the sponsor for budget, scope or time, draft the case for the user to decide on; the agent does not send it.
