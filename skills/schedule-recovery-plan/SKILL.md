---
name: schedule-recovery-plan
description: "Builds a recovery plan for a project that is behind schedule: re-forecasts the real size of the slip, finds the cause, and compares re-sequencing, fast-tracking, crashing, scope cuts and a new date by time saved, cost and risk, then drafts a decision paper for the sponsor. Use when someone says \"the project is late\", \"project behind schedule\", \"we are going to miss the deadline\", \"how do I get back on schedule\", \"crashing vs fast tracking\", \"recovery plan\", \"replan the project\", or a milestone has already slipped."
license: MIT
---

# Schedule Recovery Plan for a Late Project

When a project slips, the instinct is to push the team harder and promise the date still holds. That usually makes the slip larger and the eventual conversation worse. A recovery plan starts with an honest forecast, fixes the cause and offers real options with their price. The sponsor then chooses with open eyes.

## Step 1: measure the real slip

- Update the schedule with actual progress and fresh estimates for remaining work from the people doing it. Remaining estimates matter more than percent complete.
- Recalculate the critical path. The slip on the end date is what counts, not the slip on any one task.
- Check near-critical paths. Recovery on one path can expose the next one.
- If earned value is tracked, look at SPI and CPI trends; they help tell a one-off delay from a systemic problem.

State the forecast as a range: "most likely 3 weeks late, between 2 and 5 depending on the vendor fix."

## Step 2: find the cause

Recovery that ignores the cause repeats the slip. Common causes and what they imply:

| Cause | Implication |
|---|---|
| One-off event (outage, illness, late delivery) | Remaining estimates may be fine; recover the lost time |
| Underestimated work across the board | Remaining estimates are likely wrong too; re-estimate all of it |
| Scope grew without change control | Count the added work; decide formally what stays |
| People not available as planned | Fix availability first; more tasks will not help |
| Slow decisions or approvals | Escalate the decision process, not the team's speed |
| Rework from unclear requirements | Clarify acceptance criteria before more building |

Ask the team privately as well as in the group. People will say "the requirements keep changing" one to one more readily than in front of the client.

## Step 3: options

Assess each on time saved, cost, risk and effect on quality.

- **Re-sequence:** change task order so blocked people work on other critical items. Low cost; check dependencies are real.
- **Fast-track:** run tasks in parallel that were planned in sequence (start build on approved parts of design). Saves time; adds risk of rework if earlier work changes.
- **Crash:** add people or money to critical tasks (contractors, overtime, a specialist). Works only on critical tasks, only where work can be split, and new people slow a team at first while they learn. Compare cost per day saved across tasks and crash the cheapest first.
- **Reduce scope:** move features or deliverables to a later release. Often the fastest lever; needs the sponsor and often the client to agree.
- **Reduce quality targets:** for example less testing. Usually a false saving; if offered at all, list the risk plainly and let the sponsor own it.
- **Move the date:** sometimes the honest answer. A realistic new date set once is better than three missed ones.
- **Combine:** most real plans mix two or three of these.

## Crashing example

Hypothetical critical tasks:

| Task | Normal duration | Crash duration | Days saved | Extra cost | Cost per day saved |
|---|---|---|---|---|---|
| Frontend build | 8 | 6 | 2 | 2,400 | 1,200 |
| Integration testing | 4 | 3 | 1 | 1,800 | 1,800 |
| Data migration | 6 | 4 | 2 | 1,600 | 800 |

To save 3 days, crash data migration first (2 days at 800 = 1,600), then frontend by 1 day (1,200), for 2,800 in total. That only works if both tasks sit in sequence on the path that drives the end date, and if no other path has less than 3 days of float; otherwise the end date moves less than the days crashed. Recalculate the path after each step; once a parallel path becomes critical, crashing the old one saves nothing and both paths must then be shortened together. The table also assumes cost per day is constant across the crash range, which is rarely exact; ask the people doing the work.

## Step 4: the decision paper

```text
RECOVERY OPTIONS: <project>   <date>
Situation: <milestone> forecast <date range>, baseline <date>. Cause: <short>.
Options:
  A. <description>  New date: <>  Extra cost: <>  Risk: <>
  B. ...
  C. ...
Recommendation: <option and why>
What we are already doing within our authority: <actions>
Decision needed by: <date>, because <what closes after that date>
```

## Step 5: after the choice

- Rebaseline the schedule (and budget, if it changed) with the sponsor's approval, and record it in the decision log. Keep the original baseline for the lessons learned review.
- Tell the team and stakeholders the new plan and why. Stay factual; do not blame.
- Track recovery actions weekly in the status report until the plan is back in tolerance.

## Traps

- **Promising to catch up later** without a specific change in how the work is done.
- **Adding people late** to a task they cannot learn quickly.
- **Long overtime.** It may help for a short burst; over weeks, errors and attrition cost more than it gains.
- **Hiding the slip** until it is too late for cheaper options. Every week of delay removes choices.

## Ask before acting

The agent analyses and drafts. Committing to a new date, hiring contractors, approving overtime or telling a client about a delay are the user's and sponsor's decisions. The agent waits for the user's OK before sending anything.
