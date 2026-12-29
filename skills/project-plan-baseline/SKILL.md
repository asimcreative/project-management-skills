---
name: project-plan-baseline
description: "Assembles the separate planning pieces (scope, WBS, schedule, budget, RACI, risks, communication and quality approach) into one concise project management plan, runs seven consistency checks between them, sets tolerances and records the approved baseline that progress and changes are measured against. Use when someone asks \"write a project plan\", \"project management plan template\", \"baseline the plan\", \"what is a project baseline\", \"pull the plan together for approval\", \"plan sign-off\", or has a schedule and a budget that no longer match each other."
license: MIT
---

# Project Management Plan and Baseline

A project plan is not the Gantt chart. It is the agreed answer to how the project will deliver its scope, on what timeline, at what cost, with whom, and how it will be controlled. Its most important job is consistency: the schedule must contain the scope, the budget must pay for the schedule, and the people in the RACI must have the capacity the schedule assumes. Once approved, it becomes the baseline that every status report and change request is measured against.

## Pieces to collect

Ask the user which of these exist and in what state. Point to the matching skill for any that are missing.

- Charter (project-charter-writer)
- Scope statement with acceptance criteria (scope-statement-writer)
- Work breakdown structure (work-breakdown-structure)
- Estimates (task-estimation)
- Schedule with critical path (critical-path-schedule)
- Resource plan (resource-capacity-plan)
- Budget with reserves (project-budget-plan)
- Roles (raci-matrix-builder) and stakeholders and communication (stakeholder-register)
- Risk register (risk-register)

The plan document summarises each and links to the detailed file. It does not repeat them in full.

## Consistency checks

Run these before writing anything. Each mismatch is a question for the user, not something to quietly fix.

1. **Scope to WBS.** Every deliverable in the scope statement appears in the WBS; nothing in the WBS is outside scope.
2. **WBS to schedule.** Every work package has at least one scheduled task; no scheduled work lacks a WBS item.
3. **Schedule to resources.** No person is booked beyond agreed capacity in any week; leave and holidays are in the calendar.
4. **Schedule to budget.** Labour costs match the effort in the schedule; the spend profile follows the task dates.
5. **Risks to reserves.** Contingency in the budget and buffer in the schedule relate to the risks logged, and the major risks have response actions that appear as tasks.
6. **Charter to plan.** Milestones and the total budget are within what the charter allowed; if not, the sponsor must approve the difference.
7. **RACI to stakeholders.** Every approver in the RACI is in the stakeholder register and the communication plan.

## Plan outline

```text
PROJECT MANAGEMENT PLAN: <project>   Version <n>   <date>

1. Summary: objectives, scope in brief, key dates, total budget
2. Scope and deliverables: link to scope statement version <n>
3. Approach: phases or iterations, delivery method, key technical or process choices
4. Schedule: milestone table, critical path in words, buffer and where it sits
5. Budget: base, contingency, management reserve; spend profile chart or table
6. Organisation: team, roles, RACI summary, time allocations
7. Stakeholders and communication: audiences, reports and meetings, rhythm
8. Quality: how deliverables are reviewed and tested, who accepts, standards that apply
9. Risk: approach, scoring scales, top risks today
10. Change control: what counts as a change, thresholds, who approves
11. Tolerances: how far schedule and cost can move before escalation
12. Baseline approval: approvers, date
Appendices: links to detailed files
```

## Tolerances

Write the limits the project manager may work within before escalating, for example "milestones may move up to 5 working days and cost forecasts up to 5% without sponsor approval". These numbers are the user's and sponsor's choice; offer the idea and let them set the values. Tolerances also define green, amber and red in status reports, which keeps ratings honest.

## Setting the baseline

- Once the sponsor approves the plan, save a copy of the schedule and budget as the baseline. Most scheduling tools have a baseline function; in a spreadsheet, freeze the columns as "baseline start", "baseline finish", "baseline cost".
- Record the baseline version and date in the decision log.
- From then on, report forecasts against the baseline. Do not overwrite baseline dates with current ones; the gap between them is the information.
- Rebaseline only through approved change requests or a recovery decision, and keep the earlier baselines.

## Keep it short

A plan that runs to dozens of pages will not be read or kept current. Aim for a document a sponsor can read in under half an hour, with links for those who want depth. Use tables over prose where possible.

## Check before approval

- All seven consistency checks pass, or the gaps are listed for the sponsor.
- Tolerances and change thresholds are stated.
- Each section names its source file and version.
- The milestone dates and budget match the latest schedule and budget files exactly.

## Ask before acting

The agent assembles the plan and lists open questions. Requesting approval, saving a baseline in a shared tool or distributing the plan are the user's actions, taken after they review the draft.
