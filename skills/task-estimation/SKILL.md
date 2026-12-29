---
name: task-estimation
description: "Estimates effort and duration for project tasks using three-point and PERT estimates, analogous and parametric methods and team input, shows a range rather than one number, and keeps effort, elapsed time and contingency apart. Use when someone asks \"how long will this take\", \"estimate this project\", \"three-point estimate\", \"PERT formula\", \"PERT estimate calculator\", \"how many hours for these tasks\", \"effort vs duration\", \"our estimates are always wrong\", or needs numbers for a schedule or a quote."
license: MIT
---

# Task Estimation with Three-Point and PERT Estimates

An estimate is a forecast with uncertainty, not a promise. Most estimating trouble comes from treating one optimistic number as a commitment. This skill produces estimates as ranges, shows where the number came from, and keeps effort, duration and contingency apart so nobody double counts or hides padding.

## Effort, duration and cost are different numbers

- **Effort:** person-hours or person-days of work. "12 days of developer effort."
- **Duration:** calendar time from start to finish. Depends on how many people, how much of their week they give, waiting time and dependencies. 12 days of effort for one person at half time is about 24 working days of duration, before any waiting.
- **Cost:** effort times rate, plus non-labour costs.

Ask which one the user needs. Quotes usually need effort and cost; schedules need duration.

## Before estimating

1. Work from a work breakdown structure. Estimating a whole project in one number hides the forgotten work.
2. Ask who will do the work. The person doing it should give or review the estimate. Estimates made for others are usually optimistic.
3. Ask for history. Past projects, timesheets or tickets for similar work beat any formula. If the team estimated a similar job before, compare the estimate with the actual.
4. Write the assumptions for each task (what "done" includes, what tools exist, what is reused).

## Three-point estimates

For each work package, get three numbers from the person who knows the work:

- **O, optimistic:** if everything goes well, a result that happens rarely.
- **M, most likely:** the realistic normal case.
- **P, pessimistic:** if the plausible problems happen, not a disaster scenario.

Then:

```text
Triangular mean   = (O + M + P) / 3
PERT (beta) mean  = (O + 4M + P) / 6
Spread (rough SD) = (P - O) / 6
```

The PERT mean weights the most likely value. Either mean is fine; use one consistently and say which.

## Worked example

All numbers hypothetical, in person-days.

| Task | O | M | P | PERT mean | Spread |
|---|---|---|---|---|---|
| Login and accounts | 3 | 5 | 13 | 6.0 | 1.67 |
| Order history page | 2 | 4 | 6 | 4.0 | 0.67 |
| Billing integration | 5 | 8 | 20 | 9.5 | 2.50 |
| **Total** | | | | **19.5** | |

The sum of the most likely values is 17, but the expected total is 19.5, because pessimistic tails are longer than optimistic ones. This is why adding up "most likely" numbers produces late projects.

Combined spread, if the tasks were independent: square root of (1.67² + 0.67² + 2.50²) = about 3.1 days. So a rough range of 16 to 23 days covers the expected value plus or minus one spread (19.5 - 3.1 = 16.4, 19.5 + 3.1 = 22.6). If the total were roughly normal, plus or minus one spread holds only about two times in three, so a date the team must be confident in sits nearer the top of the range or above it, not at the mean. In real projects tasks are not independent (the same team, the same unknowns), so the true range is usually wider than this calculation shows. Present it as a lower bound on uncertainty.

## Other methods and when to use them

- **Analogous:** "the last portal took 40 days, this one is about the same size." Fast, good for early ranges, weak on detail.
- **Parametric:** a unit rate from history times a count (pages, records, sites). Good when the work is repetitive and the rate is real data, not a guess.
- **Group estimates:** each person estimates privately, then the group discusses differences. Large disagreement usually means different assumptions about scope; resolve the assumption, not the number.
- **Bottom-up:** sum of work package estimates. Most detailed, but misses work not in the WBS.

Using two methods and comparing them is a useful check.

## Turning effort into duration

- Use real availability. People are rarely 100% on one project; meetings, support work and other projects take time. Ask the user what share of each person's week is truly available.
- Add waiting: approvals, vendor responses, environment access, review cycles.
- Respect sequence. Two tasks done by the same person cannot run in parallel.
- Count holidays and leave in the calendar.

## Contingency, kept visible

Do not pad each task silently. Keep the estimate honest and hold contingency as a separate line, sized from the spread of the estimates and the risk register. Then everyone can see how much buffer exists and how fast it is being used.

## Traps

- **Anchoring.** Once someone hears "about two weeks", estimates gather around it. Ask for estimates before sharing any target.
- **Estimate becomes deadline.** Give the range and say which point in it is being planned to.
- **Forgotten work.** Testing, reviews, rework, deployment and handover. Check against the WBS.
- **Precision theatre.** "37.5 hours" for a task with large unknowns implies certainty that does not exist. Round to a sensible unit.
- **New team or new technology.** History from a different team or stack does not transfer directly; widen the range.

## Output

Give a table with O, M, P, mean and assumptions per task, the total as a range, the contingency line separately, and a list of the assumptions most likely to be wrong. If the estimate goes into a quote or a commitment, tell the user to have the people doing the work confirm it first.
