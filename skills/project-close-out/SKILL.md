---
name: project-close-out
description: "Closes a project properly: confirms formal acceptance of each deliverable, hands over to operations or the client with documentation and support terms, closes contracts and finances, releases people, removes access, archives records and writes a closure report against the original objectives. Use when someone asks \"project closure checklist\", \"project close-out\", \"how do I close out a project\", \"handover to support\", \"final project report\", \"project closure report template\", \"project sign-off\", or the work is finished but the project keeps dragging on."
license: MIT
---

# Project Close-Out Checklist and Closure Report

Many projects never really end. The last tasks drift, the team gets pulled to new work, invoices sit open, and months later someone asks who supports the system. Close-out is the work of ending on purpose: getting formal acceptance, handing over cleanly, closing the money and contracts, and recording what was achieved. It applies to projects that finish and to projects stopped early.

## Before starting close-out

Confirm with the user:

- Is the project finishing as planned, or being stopped early? Early closure follows the same steps but the report must explain why, and some deliverables may be partial.
- Who formally accepts the result? Usually named in the charter or scope statement.
- Who takes over: an internal operations team, a support desk, the client, a supplier?
- What the contract says about acceptance, warranty, final payment and retention, if there is a contract. Ask the user to check the actual terms.

## Acceptance

For each deliverable, show evidence against its acceptance criteria and get written acceptance from the named person.

```text
| Deliverable | Acceptance criteria | Evidence | Accepted by | Date | Open items |
| D1 Customer portal | All criteria in scope statement v1.4 | UAT report, sign-off email | Client sponsor | <date> | 2 low defects, fix by <date> |
```

Open items are fine if listed with owners and dates and accepted by the client as not blocking. Avoid "accepted subject to everything being fixed"; that is not acceptance.

## Handover

The receiving team must be able to run the result without the project team.

- **Documentation:** how it works, how to operate it, known issues and workarounds, configuration, credentials handled through the organisation's approved secure method (never pasted into the handover document).
- **Training:** for support staff and for users, with attendance recorded.
- **Support terms:** early-life support period, who to call, how fast, and the date the project team steps back.
- **Ownership:** a named owner for the product or service after the project, with budget for running costs.
- **Open defects and backlog:** moved to the receiving team's tracker with priorities.
- **Formal handover meeting** where the receiving team confirms they accept responsibility.

## Contracts and money

- Confirm all supplier deliverables were received and accepted.
- Close purchase orders; check for unbilled work and outstanding invoices.
- Release or track retention and warranty periods according to the contract.
- Cancel or transfer licences, subscriptions and hosting the project paid for. Ask who pays from now on.
- Final budget figure: approved, actual, variance with reasons.
- Close project cost codes once finance confirms nothing more will be charged.

## People

- Confirm release dates for team members with their managers.
- Give feedback to team members and their managers on contributions; for contractors, follow the agreed end process.
- Recognise the work. A short thank-you from the sponsor costs little and matters to people.

## Records

- Archive the final versions of charter, scope, plan, logs, reports, decisions, acceptance evidence and contracts in the organisation's records location.
- Follow any record retention rules the organisation or the law sets. These vary by country and sector; ask the user what applies.
- Remove project team access to systems that is no longer needed. Access to client systems, shared drives and tools should be ended on purpose, not left open.

## Closure report

One or two pages, for the sponsor and the record:

```text
PROJECT CLOSURE REPORT: <project>   <date>
1. Summary: what was delivered, when, and the overall result
2. Objectives: each objective from the charter, target, result achieved, or when it will be measured
3. Scope: delivered as agreed, changes approved (count and effect), items deferred and where they went
4. Schedule: baseline vs actual for key milestones
5. Budget: approved vs actual, variance and reasons
6. Quality: acceptance outcome, open defects
7. Handover: receiving owner, support arrangement
8. Lessons: link to the lessons learned review
9. Benefits still to be measured: what, by whom, when
10. Formal closure: sponsor approval
```

Many benefits only appear months after go-live. Name who will measure them and when, so they are not forgotten once the project team is gone.

## Traps

- **No formal acceptance,** which leaves the door open to "we never agreed it was finished".
- **Handover by email** with a link to a folder. Hold the meeting and get confirmation.
- **Zombie costs:** subscriptions and environments still billing months later.
- **Skipping close-out on a stopped project.** Stopped projects hold the most useful lessons.

## Ask before acting

The agent builds the checklist, the acceptance table and the closure report draft. Requesting sign-off, telling suppliers contracts are closed, cancelling subscriptions, removing access or archiving files are done by the user or after the user's explicit OK, since several of them cannot be undone.
