---
name: work-breakdown-structure
description: "Breaks a project's scope into a work breakdown structure of deliverables and work packages, applies the 100% rule, numbers and sizes each package so it can be estimated, assigned and tracked, and writes a short WBS dictionary. Use when someone asks \"create a WBS\", \"work breakdown structure example\", \"WBS template\", \"break this project into tasks\", \"what are all the pieces of this project\", \"turn the scope into a task list\", or is about to estimate or schedule and has no complete list of the work."
license: MIT
---

# Work Breakdown Structure (WBS) and WBS Dictionary

A work breakdown structure (WBS) is the complete list of the project's work, arranged as a tree from the final result down to work packages small enough to estimate and hand to one owner. It is the base for estimates, the schedule, the budget and the RACI. If something is not in the WBS, it is not in the plan, and it will surprise the team later.

## Start from the scope

Ask for the scope statement or deliverables list. If there is none, collect the deliverables first; a WBS built from a vague idea is just a brainstorm. The top level is the project itself. The next level is usually one of:

- **Deliverables** (Website, Data migration, Training): best when the outputs are clear.
- **Phases** (Discovery, Design, Build, Launch): best when work happens in clear stages.
- **Workstreams or teams** (Legal, Technical, Marketing): useful for large programmes.

Pick one organising idea per level. Mixing "Design" and "Mobile app" at the same level causes double counting.

## The 100% rule

The children of any item must add up to all of the work of that item, and nothing more. Two tests:

- Adding up the level below should reproduce the level above with no gaps.
- No work appears in two branches. If testing appears under every feature and again as its own branch, decide which one owns it.

Work outside the scope does not belong in the WBS. If someone adds it, that is a change request.

## How far to break down

Stop decomposing a branch when the package:

- Has one clear owner.
- Can be estimated with reasonable confidence.
- Produces something you can see is finished.
- Fits within one reporting period, so progress is visible. Many teams use a rough guide of a few days to two weeks of effort, but the right size depends on the project length and reporting rhythm.

Keep breaking down only where uncertainty is high. Over-detailed branches waste planning time and go stale fast.

## Work people forget

Go through this list with the user and add any that apply:

- Project management itself: planning, status reporting, meetings, risk work.
- Requirements and design reviews, and the rework that follows them.
- Testing, fixing defects and retesting.
- Data cleaning and migration.
- Approvals and the wait for them (record as milestones or dependencies, not effort).
- Procurement: quotes, contracts, purchase orders.
- Documentation, training materials and the training sessions.
- Deployment, cutover and rollback plans.
- Handover to support or operations, and early support after go-live.
- Project close-out.

## Numbering and format

Use outline numbers so items can be referenced in estimates, schedules and reports.

```text
1 Customer portal project
  1.1 Project management
      1.1.1 Planning and baseline
      1.1.2 Status reporting and meetings
      1.1.3 Close-out
  1.2 Requirements
      1.2.1 Stakeholder workshops
      1.2.2 Requirements document and sign-off
  1.3 Design
      1.3.1 User flows and wireframes
      1.3.2 Visual design and approval
  1.4 Build
      1.4.1 Account and login features
      1.4.2 Order history features
      1.4.3 Integration with billing system
  1.5 Testing
      1.5.1 Test plan
      1.5.2 System testing and defect fixing
      1.5.3 User acceptance testing
  1.6 Launch
      1.6.1 Data migration
      1.6.2 User training
      1.6.3 Go-live and early support
```

Name packages with nouns or noun plus verb that describe a result ("Requirements document and sign-off"), not vague activities ("Work on requirements").

## WBS dictionary

For each work package, write a short entry. This is what lets someone else pick it up.

```text
ID: 1.4.3
Name: Integration with billing system
Description: Two-way sync of customer and invoice data via the billing API
Deliverable: Working integration in test environment, with test evidence
Acceptance: Sync of test data set passes agreed checks; reviewed by tech lead
Owner: <role or name>
Dependencies: API access from billing vendor (1.2.2 sign-off first)
Assumptions: Billing API supports the needed fields
Estimate: <filled in during estimation>
```

## Final review

- Every deliverable in the scope statement appears in the WBS.
- The 100% rule holds at every level; no work is counted twice.
- Each work package has one owner and a visible finish.
- Project management, testing, training and handover are present.

Give the WBS as an outline and, if useful, as a table with ID, name, parent and owner columns for import into a scheduling tool. The agent does not create tasks in the user's project tool without their OK.
