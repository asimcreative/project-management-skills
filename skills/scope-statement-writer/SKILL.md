---
name: scope-statement-writer
description: "Writes a project scope statement with the deliverables, what is in and out of scope, testable acceptance criteria for each deliverable, assumptions, constraints, dependencies and change control, so the team and client agree on what \"done\" means before work starts. Use when someone says \"write a scope document\", \"scope statement template\", \"define the scope\", \"scope of work\", \"statement of work draft\", \"the client keeps adding things\", \"what is in and out of scope\", or needs acceptance criteria for project deliverables."
license: MIT
---

# Project Scope Statement and Acceptance Criteria

Scope creep is rarely a client being unreasonable. It is usually two parties holding different pictures of the same project because nobody wrote the edges down. A scope statement draws those edges: what will be delivered, how each item will be judged complete, and what is excluded. It is the reference every later change request is measured against.

## Inputs

Ask for, or find in existing documents:

- The approved charter or brief, if one exists. Scope must serve its objectives.
- Any contract, proposal or quote already sent to a client. The scope statement must not contradict it. If it does, flag the conflict to the user; do not silently pick one.
- Requirements or wish lists from stakeholders.
- Fixed constraints: deadline, budget, technology, regulations the deliverable must meet.
- Who will accept the deliverables.

## Structure

```text
SCOPE STATEMENT: <project>
Version <n>, <date>, based on charter version <n>

1. Project objective (one paragraph, from the charter)

2. Deliverables
   D1 <name>: <description of what is handed over, in what form>
   D2 ...

3. Acceptance criteria
   D1: <testable conditions>; accepted by <role>; method <demo / test / review>
   D2: ...

4. In scope
   - <work included, at the level a client would recognise>

5. Out of scope
   - <work people may assume is included but is not>

6. Assumptions
   - <statement treated as true>; impact if false: <effect>

7. Constraints
   - <fixed limit on date, money, tools, rules>

8. Dependencies
   - <thing the project needs from someone else>; owner; needed by <date>

9. Change control
   Changes to this document go through <process>; approved by <role>.
```

## Writing deliverables

A deliverable is something that can be handed over and checked: a document, a working system, a trained team, a migrated data set. Describe the form it takes ("a configured instance with 3 user roles", "a 10-page report in the company template"). Avoid activities as deliverables ("support the launch"); ask what output the activity produces.

## Acceptance criteria that stop arguments

Each criterion should let two people independently agree whether it passed.

| Vague | Testable |
|---|---|
| The site is fast | Home and product pages load in under the agreed time on the agreed test setup, measured with the named tool |
| Users are trained | Each of the 25 named users completed the 2-hour session and can create an order unaided in a check at the end |
| Data is migrated | All active customer records from the old system appear in the new one; a sample of 100 chosen at random matches on name, address and balance |
| Report is complete | Covers the 6 sections in the agreed outline and is approved by the finance lead |

Also agree the acceptance window: how many days the client has to review and what happens if they say nothing. Ask the user what the contract says before writing this, since it may already be fixed.

## Out of scope is where the value is

Ask the user, and if possible the delivery team: "What will the client or sponsor assume we are doing?" Common candidates:

- Content writing, translation, data entry or data cleaning.
- Training beyond a stated number of sessions or people.
- Support after go-live, and for how long.
- Integrations with other systems.
- Hardware, licences, hosting or third-party fees.
- Changes requested after sign-off of a phase.
- Work for additional sites, teams, languages or countries.

Write exclusions plainly and without blame: "Copywriting for product pages is not included; the client supplies final text."

## Assumptions and dependencies

An assumption is a risk wearing a disguise. Write each one with its impact if wrong, and copy the important ones into the risk register. A dependency needs an owner and a date, or it will be the reason the schedule slips.

## Review the draft

- Every deliverable has at least one testable acceptance criterion and a named acceptor.
- The out-of-scope list answers the likely "but I thought" questions.
- Nothing contradicts the contract, proposal or charter.
- Assumptions carry an impact; dependencies carry an owner and date.
- The change control section names who approves changes.

## Before it goes out

The agent writes the draft and lists open questions. A scope statement sent to a client can carry contractual weight, so the user decides when and to whom it is sent, and for contracts of real value should have it checked by whoever reviews their agreements. The agent does not send it or upload it to a client portal itself.
