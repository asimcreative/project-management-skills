---
name: status-report-writer
description: "Writes a clear one-page weekly or monthly project status report that leads with overall status and decisions needed, gives honest red, amber or green ratings tied to tolerances, shows milestones against baseline, budget forecast, top risks and issues, and next steps. Use when someone asks \"write a status report\", \"project status report template\", \"weekly project update\", \"RAG status\", \"project update for the sponsor\", \"steering committee report\", \"how do I report that we are behind\", or turns rough notes into an update for leadership."
license: MIT
---

# Project Status Report Writer (RAG Status)

A status report exists so the people who fund and steer the project can act. Most reports fail because they list activity ("held 4 meetings") instead of showing whether the project will hit its goals and what help it needs. This skill produces a one-page report that a busy sponsor can read in two minutes and that tells the truth, including the uncomfortable parts.

## Collect the facts

Ask for, or pull from the project files:

- Milestones with baseline date, forecast date and status.
- What was completed this period and what is planned for the next.
- Budget: approved, actual to date, forecast at completion. Earned value figures if tracked.
- Top risks and open high-priority issues, with owners and actions.
- Change requests raised, approved or pending.
- Decisions or help the project needs from the reader, with a date.
- The previous report, to show trend and to keep the format the same.

Report forecasts, not hopes. If the team says "we should still make it", ask what has to be true for that.

## Rating rules

Agree definitions with the user so ratings mean the same thing each week. One common set:

- **Green:** on track to meet the milestone, budget and scope within agreed tolerance.
- **Amber:** at risk; a forecast is outside tolerance or will be unless a planned action works; the team can recover within its own authority.
- **Red:** will miss the milestone, budget or scope tolerance without a decision or help from above.

Rate overall status and each area (schedule, cost, scope, risk, resources). Every amber or red needs a reason and a recovery action. A report that is green for months and then suddenly red is a reporting failure, not bad luck; amber exists to warn early.

## Template

```text
PROJECT STATUS: <project>   Period ending <date>   Report <n>
Overall: <RED / AMBER / GREEN>  (last period: <rating>)

Summary
<Two or three sentences: where the project stands and the main message.>

Decisions or help needed
1. <decision>, by <date>, from <whom>. Options and recommendation: <short>.

Milestones
| Milestone | Baseline | Forecast | Status | Note |

Area status
| Area | Rating | Reason |
| Schedule | | |
| Budget | | Approved X, actual Y, forecast Z |
| Scope | | n changes approved, total effect |
| Resources | | |

Top risks and issues
| ID | Description | Rating | Action and owner | Trend |

Done this period
- <outcome, not activity>

Next period
- <planned outcomes>
```

## Worked summary lines

Hypothetical, to show tone:

- Weak: "Good progress this week. Some delays in testing but the team is working hard."
- Better: "Overall amber. System testing is 4 days behind because the test environment was down from Monday to Thursday. The 30 June go-live still holds if the vendor fixes the remaining login defect by 14 June; if not, go-live moves to 7 July. Decision needed from the sponsor by 10 June: approve weekend testing (estimated cost 3,000) to protect the date."

The better version gives the cause, the effect on the goal, the condition and the decision. It does not blame anyone.

## Delivering bad news

- Tell the sponsor by call or in person before the written red appears. Nobody should first learn of a red from a distributed report.
- Bring options and a recommendation, not only the problem.
- Do not soften a red into amber because the reader is senior. Ratings lose meaning fast once people suspect they are managed.
- Do not bury it. Put it in the summary, not in row 14 of a table.

## Traps

- **Watermelon reporting:** green outside, red inside. Check each green against the milestone forecasts and budget numbers.
- **Activity lists.** Replace "worked on design" with "design for checkout approved".
- **Changing format each week.** Readers find things by position; keep the layout stable.
- **Too long.** If it does not fit on one page, move detail to an appendix.
- **Same risk list every week.** Show trend arrows and remove closed risks.

## Final check

- Overall rating is consistent with the area ratings and milestone forecasts.
- Every amber and red has a reason and an action.
- Decisions needed are at the top, with dates.
- Numbers match the budget and schedule files.
- Nothing in it would surprise the sponsor if they had been told verbally first.

The agent drafts the report for the user to review. It does not send it, post it to a channel or update a dashboard until the user approves the wording.
