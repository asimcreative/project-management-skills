---
name: project-charter-writer
description: "Writes a one to two page project charter that names the sponsor, the problem, measurable objectives, high-level scope with exclusions, key dates, budget envelope, known risks and the authority the project manager holds, ready for sponsor sign-off. Use when someone says \"write a project charter\", \"project charter template\", \"project initiation document\", \"project brief\", \"we need a project brief before we start\", \"get sign-off to start the project\", or has a loose idea and needs it approved as a real project."
license: MIT
---

# Project Charter Writer

A charter is the document that turns an idea into an approved project. It says why the work exists, who pays for it, what success looks like and how much authority the project manager has. It is short on purpose: a sponsor should read it in five minutes and either sign it or say what is wrong. Detail belongs in the plan that comes later.

## Find out before drafting

A charter written from guesses gets signed and then ignored. Get answers to these first, and mark any that remain unknown as open questions in the draft instead of filling them in.

1. **Sponsor.** Who funds the work and can stop it? One named person, not a department. If two people both claim the role, raise it now; split sponsorship is a common reason projects stall.
2. **Trigger.** What happened that makes this worth doing now? A complaint, a contract, a regulation, a target, a broken system.
3. **Problem in the business's words.** "Invoices take 9 days to approve" beats "implement a new workflow tool".
4. **Desired outcome.** What will be different when this is done, and how will anyone tell?
5. **Fixed constraints.** A hard date, a budget ceiling, a required vendor, a platform that cannot change.
6. **Who is affected.** Teams whose work changes, people who must approve, people who will run the result.
7. **What has been tried.** Earlier attempts and why they stopped. This saves the team from repeating them.

## Charter template

Use this structure. Keep each section to a few lines.

```text
PROJECT CHARTER: <name>
Version <n>, <date>, status: draft / approved

1. Purpose
   The problem, who has it, and why now.

2. Objectives (measurable)
   - <objective 1: metric, baseline, target, by when>
   - <objective 2>

3. Scope summary
   In: <major deliverables>
   Out: <things people will assume are included but are not>

4. Key milestones
   <milestone>  <target date or "TBC after planning">

5. Budget envelope
   <amount or range, and what it covers>, approval needed above <threshold>

6. Stakeholders
   Sponsor: <name>   Project manager: <name>
   Key groups: <teams, customers, suppliers>

7. Known risks, assumptions and constraints
   - Risk: <event that may happen and its effect>
   - Assumption: <thing treated as true that has not been checked>
   - Constraint: <fixed limit>

8. Project manager authority
   May: <approve spend up to X, assign named staff, change task order>
   Must escalate: <scope changes, date moves past milestone, spend above X>

9. Success and acceptance
   Who decides the project is done, and on what evidence.

10. Approval
   Sponsor signature / date
```

## Writing objectives that can be checked

Most weak charters fail here. Each objective needs a metric, a starting value, a target and a date. If the baseline is unknown, the first objective of the project may be to measure it, and the charter should say so.

| Weak | Better |
|---|---|
| Improve customer onboarding | Cut median time from signed contract to first login from the current baseline (to be measured in week 1) to under 5 working days by end of Q3 |
| Launch the new website | New site live on the main domain, with the top 20 pages migrated and redirects in place, by 30 June |
| Reduce costs | Retire the old reporting server and its licence before the renewal date |

An output (a website, a tool, a report) is not an outcome. Put the output in scope and the outcome in objectives. A sponsor approves the money for the outcome.

## The authority section matters most later

When the project hits trouble, the first argument is about who could decide what. Write it down while everyone is calm. Name money thresholds, which staff the project manager can direct, and what must go to the sponsor. If the organisation has a change board or a finance approval rule, refer to it rather than inventing a new one.

## Traps

- **Solution in the title.** "CRM Migration Project" assumes the answer. If the solution is not yet decided, name the problem instead.
- **Every stakeholder as a signatory.** One sponsor approves. Others are consulted; list them, do not make them co-signers.
- **Dates before planning.** If a date is not truly fixed, write "target, to be confirmed after planning" so it is not treated as a promise.
- **Hidden exclusions.** The out-of-scope list prevents more arguments than the in-scope list. Ask the user what people will assume is included.
- **Copying a long template.** A twelve-page charter does not get read. Move detail to the project plan.

## Check the draft

Before handing it over, confirm:

- Every objective has a metric, baseline (or a plan to get one), target and date.
- One sponsor is named, with their real authority.
- The out-of-scope list has at least three items.
- Unknowns are listed as open questions with an owner, not filled with guesses.
- A reader outside the team could explain the project in two sentences after reading it.

## Before sending

The agent drafts the charter and shows it to the user. It does not email the sponsor, post it to a shared drive or request signatures unless the user says to. Point out the open questions the user must answer before the charter goes out.
