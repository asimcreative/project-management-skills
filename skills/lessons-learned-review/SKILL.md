---
name: lessons-learned-review
description: "Plans and facilitates a lessons learned review or project retrospective: gathers input safely before the session, brings baseline-versus-actual facts, separates facts from opinions, finds root causes with a timeline and repeated \"why\", and turns findings into three to five owned actions that change how the next project runs. Use when someone asks \"lessons learned meeting\", \"lessons learned template\", \"project retrospective\", \"post-project review\", \"project post-mortem\", \"what went well and what didn't\", or a project has ended or reached a phase gate and the team wants to stop repeating mistakes."
license: MIT
---

# Lessons Learned Review and Project Retrospective

Most lessons learned documents are written once and never read. The review is only worth doing if something changes on the next project. This skill runs a review that is honest without becoming a blame session, finds causes rather than symptoms, and produces a short list of actions with owners. The same method works at the end of a phase, not only at the end of a project.

## Set it up

- **Timing:** within a few weeks of the end or the phase, while memory is fresh but emotions have cooled. On long projects, hold short reviews at each phase and a final one.
- **People:** the core team, key stakeholders and, where possible, the client. Consider whether the sponsor's presence will make people less open; if so, hold a team session first and share findings with the sponsor after.
- **Facilitator:** ideally someone who was not running the project, so the project manager can take part and is not judging their own work.
- **Ground rules:** focus on the process and decisions, not on people's character; what is said is used to improve, not to assess individuals.

## Gather before the session

A short anonymous survey or private notes help quieter people and give the session a head start. Ask:

1. What helped the project most?
2. What got in the way most?
3. What surprised you?
4. If we started again tomorrow, what one thing would you do differently?

Also bring the facts: baseline vs actual dates and budget, number of change requests, risks that happened vs those that were logged, defects found late, and the decision log. Facts stop the discussion from being only the loudest memory.

## Session plan (about 90 minutes)

```text
10 min  Purpose and ground rules
15 min  Timeline: walk through the project's key events together on a shared board
20 min  What worked: practices to keep, with evidence
25 min  What hurt: problems, grouped into themes
15 min  Root causes for the top two or three themes
 5 min  Actions: owner, date, how we will know it worked
```

Building the timeline together is often the most useful step. People see that a problem in month four began with a decision in month one.

## Getting to causes

For each major theme, ask "why did that happen?" several times until you reach something the organisation can change. Example, hypothetical:

```text
Problem: user acceptance testing found many defects late
Why? Users tested against what they expected, not the written criteria
Why? Acceptance criteria were vague for half the features
Why? The scope statement was signed before criteria were written, under date pressure
Why? The kickoff date was fixed before planning, leaving no time for criteria
Cause the organisation can act on: dates committed before scope and criteria are ready
Action: next project's charter states that dates are targets until scope and acceptance criteria are agreed
```

Stop at a cause within reach. "The market was difficult" is true but not actionable; "we had no early warning trigger for supplier delays" is.

## Writing lessons that travel

Each lesson should say what happened, the effect, the cause and the recommendation, so someone on a different project can use it. The examples below are hypothetical; use the project's own facts and numbers.

| Weak | Useful |
|---|---|
| Communication was poor | Steering group met monthly but decisions were needed weekly; two milestones waited 3 weeks for approvals. Recommendation: set a decision turnaround rule in the charter and a fast route for urgent decisions |
| Testing went well | Writing test cases from acceptance criteria during design found 12 gaps before build. Recommendation: keep this as a standard step |

## Actions, not a document

- Limit to three to five actions. A list of twenty means none get done.
- Each action has an owner with the authority to make the change, a date, and a sign of success.
- Some actions belong to the wider organisation (templates, approval rules). Name who owns the process and send it to them.
- Store lessons where future project managers look at project start, such as the project template or the kickoff checklist. A lessons folder no one opens changes nothing.
- At the next project's kickoff, read the relevant lessons out loud.

## Traps

- **Blame.** Once a name is attached to a failure, people stop speaking. Talk about decisions and conditions.
- **Only negatives.** Recording what worked protects good practice from being dropped.
- **Hindsight.** Judge decisions by what was known at the time, not by how they turned out.
- **Skipping stopped or failed projects,** which have the most to teach.

## Ask before acting

The agent prepares the survey questions, agenda, timeline, analysis and the draft report. Sending surveys or invitations, and sharing findings beyond the team, happen with the user's OK. If comments could identify individuals, the agent anonymises them in anything shared more widely.
