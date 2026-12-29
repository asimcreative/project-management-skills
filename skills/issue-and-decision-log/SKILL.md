---
name: issue-and-decision-log
description: "Sets up and runs a project issue log and decision log, with priority rules, owners, dated next actions and an escalation path for issues, and a record of each decision with options, reasons, who made it and when to revisit it, often combined into a RAID log with risks and assumptions. Use when someone asks \"issue log template\", \"RAID log\", \"decision log\", \"track project issues\", \"how do I escalate this problem\", \"escalation path\", \"we keep re-deciding the same thing\", or problems on the project have no owner."
license: MIT
---

# Issue Log, Decision Log and RAID Log

Issues are problems happening now that need action. Decisions are choices the project has made and must not keep reopening. Both get lost in chat threads and meeting notes unless they live in one place with an owner. This skill sets up the two logs, the rules for using them and the escalation path, and can fold them into a RAID log (risks, assumptions, issues, decisions) alongside the risk register.

## Issue or risk?

- **Risk:** may happen. Lives in the risk register.
- **Issue:** has happened or is certain. Lives in the issue log.
- When a risk's trigger fires, close the risk with a note and open an issue that refers to it.
- A question waiting for an answer is often an issue in disguise if work is blocked by it.

## Issue log columns

```text
| ID | Date raised | Raised by | Description (what, where, effect) | Impact on (time / cost / scope / quality) | Priority | Owner | Next action | Due | Escalated to | Status | Resolution | Date closed |
```

Write the description so someone outside the meeting understands it: "Test environment down since Tuesday; 3 testers blocked; system testing will slip 1 day per day of outage."

## Priority rules

Agree simple rules with the user so priority does not depend on who shouts loudest. One example:

- **Critical:** blocks the critical path or a milestone, or creates a safety, legal or security exposure. Action within one working day, sponsor told.
- **High:** will affect a milestone or budget if not fixed within the reporting period.
- **Medium:** causes rework or inconvenience; can be handled within normal work.
- **Low:** minor; fix when convenient or close.

Security incidents, data breaches and safety events usually have their own organisational process and sometimes legal reporting duties that vary by country. Point the user to that process; do not handle them only in the project log.

## Escalation path

Write the path down at the start:

```text
Level 1: work package owner resolves within <n> days
Level 2: project manager, if not resolved or if it affects another workstream
Level 3: sponsor or steering group, if it needs money, scope change, people from outside the project, or a date change past a milestone
```

When escalating, give the decision maker a short note: the issue, its effect, options with their cost and consequences, a recommendation and the date a decision is needed. Escalation is not failure; late escalation is.

## Decision log

Decisions need a record because people forget, staff change and the same debate returns months later.

```text
| ID | Date | Decision | Context (why it was needed) | Options considered | Reason for choice | Made by | Consulted | Impact | Revisit if |
```

Example entry:

```text
D-014 | 12 May | Use the vendor's standard report templates for launch; custom reports move to phase 2
Context: custom reports would add an estimated 3 weeks and miss the training window
Options: (a) build custom now, (b) standard now, custom later, (c) drop custom reports
Reason: (b) keeps go-live date; finance confirmed standard reports meet month-end needs
Made by: Sponsor   Consulted: Finance lead, PM, Tech lead
Impact: Scope statement updated v1.3; change request CR-07 closed
Revisit if: finance finds a regulatory report the standard set cannot produce
```

The "revisit if" column is what stops endless reopening. A decision is reopened only when that condition is met or new facts appear.

## RAID log

Many teams keep risks, assumptions, issues and decisions as four tabs of one workbook with shared IDs (R-, A-, I-, D-). This makes cross-references easy: an assumption proved false becomes an issue; an issue resolution becomes a decision. Use whatever the organisation already uses; do not create a second log in a different tool.

## Running the logs

- Review open critical and high issues in every team meeting, each with an owner and a dated next action.
- Close issues with a resolution note; do not delete them.
- Read new decisions back at the end of the meeting where they were made, and add them to the log that day.
- Feed overdue issues and recent key decisions into the status report.
- At project close, both logs feed the lessons learned review.

## Traps

- **Issues with no next action.** "Owner: Tech lead. Action: look into it." Replace with a concrete step and date.
- **Log as a dumping ground** for every small task. Tasks go in the plan; the log holds problems needing attention.
- **Decisions made in hallways.** If it is not logged, it will be contested. Ask the user to confirm verbal decisions in writing.
- **Two logs in two tools.** Pick one source of truth.

## Output

Provide the log structure for the user's tool, priority and escalation rules filled in for their project, and any issues or decisions already known entered as first rows. Escalation notes are drafted for the user to send; the agent does not message the sponsor or change a shared log without the user's OK.
