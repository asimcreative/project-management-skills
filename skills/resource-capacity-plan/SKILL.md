---
name: resource-capacity-plan
description: "Compares the work a project needs with the real capacity of the people available, week by week, finds over-allocated people, skill gaps and key-person risk, and resolves them by smoothing within float, reassigning, levelling, adding help or cutting scope, showing the effect on dates. Use when someone asks \"do we have enough people for this project\", \"resource plan\", \"resource capacity planning\", \"who is over-allocated\", \"resource levelling vs smoothing\", \"my team is overloaded\", or a schedule assumes people will work on several things at once."
license: MIT
---

# Resource Capacity Planning and Resource Levelling

A schedule says what should happen when. A capacity plan says whether the people exist to make it happen. The two often disagree, because schedules quietly assume everyone is free full time. This skill sets demand against honest availability, week by week, and fixes the clashes before they turn into missed dates and burnt-out staff.

## Honest availability first

Ask the user for each person or role:

- Contracted hours per week.
- Share of time on this project, agreed with their manager. If no one has agreed it, that is the first action.
- Regular non-project load: support duty, other projects, line management, recurring meetings.
- Planned leave and public holidays in the period. Calendars differ by country; ask which apply.
- Skills, so work is matched to people who can do it.

A common working assumption is that a full-time person gives fewer productive project hours than their contracted hours, once meetings, email and interruptions are taken out. The right figure depends on the organisation; ask the user, or use their timesheet history if it exists, and state the figure used.

## Build the demand

Take the schedule's tasks with their effort, owner and dates. Spread each task's effort across the weeks it runs. A 10-day task over 2 weeks is 5 days per week; if it runs over 4 weeks because of waiting, the load per week is lower but lasts longer.

## Capacity grid

Lay out demand against capacity per person per week.

```text
Person: Developer A   Capacity: 3.0 days/week (60% of a 5-day week)

Week        1    2    3    4    5    6
Task 1.4.1  2.0  2.0
Task 1.4.2       2.0  3.0  1.0
Task 1.4.3            2.0  3.0  2.0
Support     0.5  0.5  0.5  0.5  0.5  0.5
Total       2.5  4.5  5.5  4.5  2.5  0.5
Capacity    3.0  3.0  3.0  3.0  3.0  3.0
Spare (+) / over (-)
           +0.5 -1.5 -2.5 -1.5 +0.5 +2.5
```

Weeks 2 to 4 are over-allocated by 1.5 + 2.5 + 1.5 = 5.5 days in total. Week 6 has spare time. Spotting this before week 2 is the whole point. Note that the spare 3.0 days in weeks 5 and 6 do not cancel the overload: work that is late in week 3 cannot be done in week 6 without moving its finish, and possibly the tasks that depend on it.

Summarise across people with a heat table (person by week, showing load as a percent of capacity) so overloads stand out.

## Ways to resolve over-allocation

Try them roughly in this order and show the user the effect of each.

1. **Use float.** Move tasks that are not on the critical path into weeks with spare capacity. This is resource smoothing: the end date does not move.
2. **Reassign.** Give work to someone with the skill and spare capacity. Check that it does not overload them in turn.
3. **Split the task.** Part of a task can sometimes move to a quieter week.
4. **Level the schedule.** Delay tasks until the person is free. This can push out the end date when the delayed task is critical. Show the new date plainly.
5. **Add capacity.** Extra staff, contractors or overtime. Costs money and time to onboard; new people slow the team at first. Overtime for more than a short burst lowers quality and raises errors.
6. **Reduce scope.** Remove or defer work, with the sponsor's agreement.

Do not resolve overloads by assuming people will just work harder. Write down which option was chosen and why.

## Skill and key-person risk

- If a skill exists in only one person, list it as a risk in the risk register with a mitigation (pairing, documentation, a backup).
- Watch for the same expert being critical on several projects at once. Ask the user whether other projects claim the same people.
- Specialists brought in for short bursts (security review, legal check, data work) need booking early. Add the booking as a dependency.

## Multi-project view

When people work across several projects, a single-project plan always looks fine. If the user manages a portfolio or a team, build the grid across all projects for the shared people. Conflicts between projects are a priority question for whoever owns the portfolio, not something the project manager should settle alone.

## Check the plan

- Every person's load is at or below their agreed capacity in every week, or the overload is accepted and recorded.
- Leave and holidays are reflected.
- Critical tasks have a named backup if the owner is a single point of failure.
- Any date change from levelling has been reflected in the schedule.

## Output

Provide the per-person grid, the heat table, a list of conflicts with the options and their effect on dates or cost, and the questions the user must take to line managers. Asking managers for people, booking contractors or changing assignments in a shared tool are the user's decisions; the agent prepares the case and waits for the OK.
