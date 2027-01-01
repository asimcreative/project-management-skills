# Project Management Skills: 20 agent skills for project managers who need a charter, a WBS, a critical path schedule, a risk register, earned value and honest status reports

**Project Management Skills is a free, open-source collection of 20 agent skills for project managers, covering the whole project life cycle from charter to close-out: scope statements, work breakdown structures (WBS), PERT estimates, critical path schedules, budgets, risk registers, RACI matrices, change requests, earned value (EVM), RAG status reports and lessons learned. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the formulas with worked examples, the traps and the checks for one project management task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/project-management-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/project-management-skills/actions/workflows/ci.yml) [![Skills: 20](https://img.shields.io/badge/skills-20-0c6b4e.svg)](#all-20-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/project-management-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/project-management-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/project-management-skills --skill project-charter-writer
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/project-management-skills
/plugin install project-management-skills@project-management-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 20 skills

| Skill | What it does |
| --- | --- |
| [change-request-review](skills/change-request-review/SKILL.md) | Handles a project change request from intake to decision: records what is asked and why, analyses the impact on scope, schedule, cost, quality and risk, lays out options such as a trade-off or deferral, and prepares the decision for the approver or change control board, then updates the baseline if approved. |
| [critical-path-schedule](skills/critical-path-schedule/SKILL.md) | Builds a project schedule from tasks, durations and dependencies, runs the forward and backward pass to find the critical path and total float, handles lags and link types, sets milestones and produces a Gantt-ready table on a real working calendar. |
| [earned-value-analysis](skills/earned-value-analysis/SKILL.md) | Runs earned value analysis on a project: planned value, earned value and actual cost, then cost and schedule variance, CPI, SPI, estimate at completion, variance at completion and the to-complete performance index, with a worked example, a plain reading of what the numbers mean and where they mislead. |
| [issue-and-decision-log](skills/issue-and-decision-log/SKILL.md) | Sets up and runs a project issue log and decision log, with priority rules, owners, dated next actions and an escalation path for issues, and a record of each decision with options, reasons, who made it and when to revisit it, often combined into a RAID log with risks and assumptions. |
| [lessons-learned-review](skills/lessons-learned-review/SKILL.md) | Plans and facilitates a lessons learned review or project retrospective: gathers input safely before the session, brings baseline-versus-actual facts, separates facts from opinions, finds root causes with a timeline and repeated "why", and turns findings into three to five owned actions that change how the next project runs. |
| [project-budget-plan](skills/project-budget-plan/SKILL.md) | Builds a bottom-up project budget from the work breakdown and estimates, with labour, non-labour and running costs, a contingency reserve sized from the risk register, a management reserve, a monthly spend profile and a tracker of committed and actual spend against plan. |
| [project-charter-writer](skills/project-charter-writer/SKILL.md) | Writes a one to two page project charter that names the sponsor, the problem, measurable objectives, high-level scope with exclusions, key dates, budget envelope, known risks and the authority the project manager holds, ready for sponsor sign-off. |
| [project-close-out](skills/project-close-out/SKILL.md) | Closes a project properly: confirms formal acceptance of each deliverable, hands over to operations or the client with documentation and support terms, closes contracts and finances, releases people, removes access, archives records and writes a closure report against the original objectives. |
| [project-health-check](skills/project-health-check/SKILL.md) | Runs a quick, evidence-based health check on a project in progress or one just inherited: reviews the key documents, interviews a few people with the same questions, rates ten areas from clear goals to team strain, and returns a ranked list of findings and the first actions for the next two weeks. |
| [project-kickoff-plan](skills/project-kickoff-plan/SKILL.md) | Plans and runs a project kickoff meeting: a readiness check, who to invite, a timed agenda, the short pack to send ahead, the working agreements to settle, and the follow-up note with decisions and actions. |
| [project-plan-baseline](skills/project-plan-baseline/SKILL.md) | Assembles the separate planning pieces (scope, WBS, schedule, budget, RACI, risks, communication and quality approach) into one concise project management plan, runs seven consistency checks between them, sets tolerances and records the approved baseline that progress and changes are measured against. |
| [raci-matrix-builder](skills/raci-matrix-builder/SKILL.md) | Builds a RACI or similar responsibility matrix that says, for each deliverable or decision, who does the work, who is accountable, who must be consulted and who is informed, then checks each row and column for missing owners, double approvers and overloaded people. |
| [resource-capacity-plan](skills/resource-capacity-plan/SKILL.md) | Compares the work a project needs with the real capacity of the people available, week by week, finds over-allocated people, skill gaps and key-person risk, and resolves them by smoothing within float, reassigning, levelling, adding help or cutting scope, showing the effect on dates. |
| [risk-register](skills/risk-register/SKILL.md) | Builds and maintains a project risk register: finds risks with prompts, writes each as cause, event and effect, scores probability and impact on an agreed 5x5 matrix, assigns owners, plans responses with triggers, fallbacks and dates, and reviews the log so it stays current. |
| [schedule-recovery-plan](skills/schedule-recovery-plan/SKILL.md) | Builds a recovery plan for a project that is behind schedule: re-forecasts the real size of the slip, finds the cause, and compares re-sequencing, fast-tracking, crashing, scope cuts and a new date by time saved, cost and risk, then drafts a decision paper for the sponsor. |
| [scope-statement-writer](skills/scope-statement-writer/SKILL.md) | Writes a project scope statement with the deliverables, what is in and out of scope, testable acceptance criteria for each deliverable, assumptions, constraints, dependencies and change control, so the team and client agree on what "done" means before work starts. |
| [stakeholder-register](skills/stakeholder-register/SKILL.md) | Builds a stakeholder register for a project, maps each person or group on a power-interest grid, records what they want and fear, sets how and how often to engage them with an owner for each relationship, and turns it into a communication plan. |
| [status-report-writer](skills/status-report-writer/SKILL.md) | Writes a clear one-page weekly or monthly project status report that leads with overall status and decisions needed, gives honest red, amber or green ratings tied to tolerances, shows milestones against baseline, budget forecast, top risks and issues, and next steps. |
| [task-estimation](skills/task-estimation/SKILL.md) | Estimates effort and duration for project tasks using three-point and PERT estimates, analogous and parametric methods and team input, shows a range rather than one number, and keeps effort, elapsed time and contingency apart. |
| [work-breakdown-structure](skills/work-breakdown-structure/SKILL.md) | Breaks a project's scope into a work breakdown structure of deliverables and work packages, applies the 100% rule, numbers and sizes each package so it can be estimated, assigned and tracked, and writes a short WBS dictionary. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| We have an idea and a sponsor. How do I get it approved as a real project? | [project-charter-writer](skills/project-charter-writer/SKILL.md) |
| The client keeps adding things and nobody agrees what we promised. | [scope-statement-writer](skills/scope-statement-writer/SKILL.md) |
| I have a task list with estimates. When will we actually finish? | [critical-path-schedule](skills/critical-path-schedule/SKILL.md) |
| I need to tell the sponsor we are behind without it blowing up. | [status-report-writer](skills/status-report-writer/SKILL.md) |
| We are going to miss the deadline. What are my real options? | [schedule-recovery-plan](skills/schedule-recovery-plan/SKILL.md) |
| I just took over a project halfway and something feels off. | [project-health-check](skills/project-health-check/SKILL.md) |

## Who it is for

For project managers, team leads, freelancers and agency owners who run projects for clients or inside a company, and for people who became the project manager without the title. You get skills that turn a loose idea into an approved charter, break scope into work that can be estimated and scheduled, find the critical path, keep a risk register that actually triggers action, handle change requests without fights, write status reports that tell the truth, and close projects cleanly. The agent drafts and checks; you decide what is sent, approved or changed.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the project-charter-writer skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is the critical path in project management?

It is the longest chain of dependent tasks from start to finish, and it sets the earliest possible end date. Tasks on it have zero total float, so any delay to them delays the project unless something else changes.

### What is the difference between a risk and an issue?

A risk is something that may happen and would affect the project; an issue is something that has already happened or is certain. Risks go in the risk register with responses and triggers, and issues go in the issue log with an owner and a dated next action.

### How do you calculate a PERT estimate?

Ask for an optimistic (O), a most likely (M) and a pessimistic (P) value. The PERT mean is (O + 4M + P) / 6 and a rough standard deviation is (P - O) / 6; present the result as a range rather than a single promise.

### How do you calculate CPI and SPI in earned value management?

CPI is earned value divided by actual cost (EV / AC) and SPI is earned value divided by planned value (EV / PV). A value below 1 means over cost or behind schedule, and BAC / CPI gives one common estimate at completion.

### What should a weekly project status report include?

Lead with the overall RAG rating and any decisions needed from the reader, then milestones with baseline and forecast dates, budget against forecast, the top risks and issues with actions, and what is planned next. Keep it to one page and give a reason and recovery action for every amber or red.

### How do you prevent scope creep in a project?

Write a scope statement with clear exclusions and testable acceptance criteria, and agree a change control process at the start. Then route every request that alters the agreed scope through an impact analysis and a decision by the named approver, and report the total effect of approved changes.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/project-management-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
