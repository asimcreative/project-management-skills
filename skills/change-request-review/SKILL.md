---
name: change-request-review
description: "Handles a project change request from intake to decision: records what is asked and why, analyses the impact on scope, schedule, cost, quality and risk, lays out options such as a trade-off or deferral, and prepares the decision for the approver or change control board, then updates the baseline if approved. Use when someone says \"the client wants to add a feature\", \"change request form\", \"change request template\", \"scope creep\", \"how do I handle this change\", \"impact analysis for a change\", \"change control process\", or a request arrives mid-project that was not in the agreed scope."
license: MIT
---

# Change Request Impact Analysis and Approval

Change is normal on projects. Unmanaged change is what hurts: small additions accepted in passing until the date and budget no longer hold and nobody can say why. Change control does not mean saying no. It means every change gets looked at, its cost is made visible, someone with authority decides, and the plan is updated to match.

## When something is a change

A request is a change if it alters an approved baseline: the scope statement, deliverables or acceptance criteria, the schedule milestones, the budget, or the agreed quality standard. Compare the request against the latest approved scope statement. Typical forms:

- New features, reports, pages or integrations.
- A different way of doing agreed work ("can it also run on mobile?").
- A moved date or a changed phase order.
- Changes forced from outside: a new regulation, a supplier dropping a product.

A correction that brings work back to the agreed scope (fixing a defect) is not a change request. Interpretations of vague scope are a grey area; flag them to the user rather than deciding alone, as they may have contract consequences.

## Intake

Record every request, even ones likely to be rejected.

```text
CR-<n>  Date: <date>  Raised by: <name, role>
Description: <what is wanted, specifically>
Reason: <problem it solves or benefit it brings>
Urgency: <needed by date and why>
Linked items: <requirement, deliverable or issue IDs>
```

If the request is vague, go back to the requester before analysis. "Better reporting" cannot be costed.

## Impact analysis

Work with the people who would do the work. Cover each area:

| Area | Question |
|---|---|
| Scope | What deliverables, criteria and WBS items change? What else is affected downstream? |
| Schedule | Extra effort and duration; is it on the critical path; which milestones move? |
| Cost | Labour, purchases and running costs; is contingency available or is new money needed? |
| Resources | Who would do it, and what do they stop or delay? |
| Quality | Extra testing; does it raise the defect risk of existing work? |
| Risk | New risks, or existing risks that get worse |
| Benefits | What value it brings, and to whom |
| Contract | Does it require a contract variation or client sign-off? |

Show the cost of not doing it as well. Sometimes rejection has a real price (a regulatory gap, a lost customer).

## Options

Give the decision maker more than yes or no:

1. **Approve as asked,** with the new date and cost.
2. **Approve with trade-off:** add this, remove or defer something of similar size.
3. **Defer** to a later phase or release.
4. **Reject,** with the reason recorded.
5. **Approve a smaller version** that meets the core need.

Recommend one and say why, but the choice belongs to the approver named in the charter or scope statement.

## Worked example

Hypothetical. Client asks for export of order history to a spreadsheet file.

```text
CR-07  Export order history to spreadsheet file
Effort: 4 dev days + 1 test day (team estimate, range 3 to 7 days)
Schedule: build task on critical path; go-live moves about 5 working days if added now (3 to 7 on the range)
Cost: 5 days at the project rate; contingency covers about half
Risk: adds load to the order history query; needs a performance check
Options: (a) add now, go-live +5 days; (b) swap for the "saved filters" feature of similar size, date holds;
         (c) defer to the first release after go-live; (d) reject
Recommendation: (c), because launch training dates are fixed and the client confirmed export is not needed in week one
Decision needed by: <date>, from the client sponsor
```

## After the decision

- Log the decision and reason in the decision log and on the change request.
- If approved: update the scope statement version, WBS, estimates, schedule, budget, risk register and RACI as needed, and record the new baseline. Tell the team what changed.
- If the change is to a client contract, the user confirms a signed variation or written approval exists before work starts. Work started on a verbal yes is the usual source of payment disputes.
- If rejected or deferred: tell the requester with the reason, and put deferred items on a backlog.

## Running the process

- Small changes can be approved by the project manager within a threshold set in the charter. Larger ones go to the sponsor or change board. Write the thresholds down.
- Track the cumulative effect. Ten small changes each under the threshold can add up to a big one; report the total in the status report.
- Keep a change log with ID, title, status, decision, date and impact, so anyone can see what moved the baseline.

## Ask before acting

The agent prepares the request, the analysis and the options. It does not tell the client a change is approved, update the shared baseline or start the work. The user, and the named approver, decide.
