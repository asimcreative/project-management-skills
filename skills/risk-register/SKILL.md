---
name: risk-register
description: "Builds and maintains a project risk register: finds risks with prompts, writes each as cause, event and effect, scores probability and impact on an agreed 5x5 matrix, assigns owners, plans responses with triggers, fallbacks and dates, and reviews the log so it stays current. Use when someone asks \"create a risk register\", \"risk register template\", \"risk log\", \"what could go wrong on this project\", \"project risk assessment\", \"probability impact matrix\", \"risk mitigation plan\", or the project keeps being hit by problems everyone saw coming."
license: MIT
---

# Project Risk Register and Risk Assessment

A risk is something uncertain that, if it happens, would affect the project's objectives. A risk register is the list of those, each with an owner and a planned response. Its value is not the list itself. It is the conversation it forces and the actions it triggers before a risk turns into an issue. A register filled in once at kickoff and never opened again is worth almost nothing.

## Finding risks

Use several prompts, because each one surfaces different risks:

- **Walk the plan.** Go through the WBS and schedule: what could make this package late, costly or wrong?
- **Check assumptions and dependencies.** Every assumption in the scope statement is a possible risk. Every outside dependency is one too.
- **Use categories.** People (availability, skills, turnover), technical (new tools, integrations, performance, data quality), suppliers (delivery, quality, contract terms), organisation (priorities, approvals, funding, restructure), external (regulation, market, weather, events), and project management itself (estimates, scope clarity).
- **Ask the team privately.** People often raise risks one to one that they will not raise in a group.
- **Look back.** Lessons from earlier similar projects.

Opportunities (uncertain events that would help) can go in the same register with responses to exploit or enhance them.

## Write each risk properly

Use a cause, event, effect form:

```text
Because <cause or fact>, <uncertain event> may happen, which would <effect on time, cost, quality or scope>.
```

| Weak | Better |
|---|---|
| Vendor risk | Because the billing vendor has not confirmed API access, access may arrive after week 6, which would delay integration testing and the go-live date |
| Resources | Because our only data engineer is shared with the finance project, she may be unavailable in month 3, which would stop the migration work |

A "risk" that is already happening is an issue. Move it to the issue log.

## Scoring

Score probability and impact on simple scales agreed with the user, and define them so people score the same way. One example:

```text
Probability  1 Rare (<10%)  2 Unlikely (10-30%)  3 Possible (30-50%)  4 Likely (50-80%)  5 Almost certain (>80%)
Impact       1 Minimal  2 Minor (absorbed in float)  3 Moderate (milestone slips, uses contingency)
             4 Major (end date or budget moves)  5 Severe (objective cannot be met)
Score = probability x impact (1 to 25)
```

Write the impact scale in the project's own terms (days of delay, money amounts, quality effects). Bands such as 1 to 6 low, 8 to 12 medium, 15 to 25 high are a common choice, but agree the bands with the user. Scores are for ranking, not precise measurement; do not debate a 3 versus a 4 for long.

## Responses

For each threat choose a strategy:

- **Avoid:** change the plan so the risk cannot happen (drop the risky feature, use a proven tool).
- **Reduce:** lower probability or impact (prototype the integration early, train a backup person).
- **Transfer:** move the impact to another party (fixed-price contract, insurance, warranty). The risk still exists; someone else carries the cost.
- **Accept:** do nothing now, but set a contingency or a fallback and watch the trigger.
- **Escalate:** the risk is outside the project's authority; hand it to the sponsor or portfolio owner, and record that they accepted it.

Each response needs an action, an owner and a date. "Monitor" is not a response for a high risk.

## Register columns

```text
| ID | Risk (cause, event, effect) | Category | Owner | P | I | Score | Strategy | Response actions | Action owner | Due | Trigger / early warning | Fallback | Status | Last reviewed |
```

The **trigger** is the sign that the risk is starting to happen ("API access not received by end of week 4"). The **fallback** is what you do if it does. Triggers turn a register into an early warning system.

## Keeping it alive

- Review the top risks in every team meeting or status cycle, and the whole register at each phase change.
- Ask three questions each time: any new risks? any scores changed? are the actions done?
- Close risks that can no longer happen, with a note. Do not delete rows; the history helps the lessons learned review.
- Put the top three to five risks, their trend and the help needed in the status report.

## Traps

- **Vague entries** that no one can act on.
- **Everything high.** If most risks score high, the scales are miscalibrated or the project should not start as planned. Raise that with the sponsor.
- **Owner is the project manager for everything.** The owner should be the person best placed to watch and act.
- **Only threats to the schedule.** Include quality, safety, legal, reputation and people risks.
- **Hiding risks to look good.** A register with no real risks gives a false sense of safety. Encourage honest entries.

## Output

Deliver the register as a table sorted by score, a short list of the top risks with actions due in the next two weeks, and any risk that needs the sponsor to decide. The agent drafts and updates the register; assigning owners or sending the register to others is done with the user's OK.
