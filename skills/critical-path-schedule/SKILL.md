---
name: critical-path-schedule
description: "Builds a project schedule from tasks, durations and dependencies, runs the forward and backward pass to find the critical path and total float, handles lags and link types, sets milestones and produces a Gantt-ready table on a real working calendar. Use when someone asks \"make a project timeline\", \"build a project schedule\", \"what is the critical path\", \"how to calculate float\", \"critical path method example\", \"Gantt chart for this project\", \"when will this finish\", \"which tasks can slip\", or has a task list with estimates and needs dates."
license: MIT
---

# Critical Path Method (CPM) Project Schedule

A schedule is more than tasks with dates. It is a network of dependencies, and its finish date is set by the longest chain through that network: the critical path. Any delay on that chain delays the project; tasks off it have float and can slip a little without harm. This skill builds the network, finds the path and turns it into dates people can plan around.

## What to gather

- Task list, ideally from a work breakdown structure, with IDs.
- Duration for each task in working days (not effort; see the task-estimation skill if only effort is known).
- Dependencies: which tasks must finish (or start) before each task can begin.
- Who does each task, so one person is not booked on two things at once.
- Project start date, working days per week, public holidays and known leave. Holidays differ by country and region; ask the user which calendar applies.
- Fixed dates: contract deadlines, events, vendor delivery dates.

## Dependency types

- **Finish to start (FS):** B starts after A finishes. The normal case; use it unless there is a reason not to.
- **Start to start (SS):** B can start once A starts. Example: testing starts when build starts, on a rolling basis.
- **Finish to finish (FF):** B cannot finish until A finishes.
- **Lag:** a wait between tasks, such as 5 days for paint to dry or a review window. Write lags explicitly instead of inflating task durations.
- **Lead:** B starts before A finishes (negative lag). Use sparingly; it hides risk.

Every task except the first should have a predecessor, and every task except the last a successor. A task with no successor is a loose end: its late finish defaults to the project end, so it shows large float and a slip on it never appears to move anything, even when it really feeds a later task.

## Forward and backward pass

```text
Forward pass (earliest dates):
  ES = latest EF of all predecessors (0 for the first task)
  EF = ES + duration

Backward pass (latest dates):
  LF = earliest LS of all successors (project finish for the last task)
  LS = LF - duration

Total float = LS - ES   (zero float = critical)

With lags and other link types (forward pass):
  FS + lag:  ES(B) = EF(A) + lag
  SS + lag:  ES(B) = ES(A) + lag
  FF + lag:  EF(B) = EF(A) + lag, then ES(B) = EF(B) - duration
  Take the latest result across all of B's links.
```

The pass uses offsets: ES 0 means the start of working day 1, and EF 5 means the end of working day 5. A task with ES 5 starts on day 6. Mixing this up with "starts on day 5" is a common off-by-one error in hand-built schedules; say which convention the table uses.

## Worked example

Hypothetical project, durations in working days, all links finish to start.

| ID | Task | Dur | Pred | ES | EF | LS | LF | Float |
|---|---|---|---|---|---|---|---|---|
| A | Requirements | 5 | none | 0 | 5 | 0 | 5 | 0 |
| B | Design | 6 | A | 5 | 11 | 5 | 11 | 0 |
| C | Backend build | 10 | A | 5 | 15 | 9 | 19 | 4 |
| D | Frontend build | 8 | B | 11 | 19 | 11 | 19 | 0 |
| E | Integration testing | 4 | C, D | 19 | 23 | 19 | 23 | 0 |
| F | Training prep | 3 | B | 11 | 14 | 20 | 23 | 9 |
| G | Go-live | 1 | E, F | 23 | 24 | 23 | 24 | 0 |

Critical path: A, B, D, E, G = 24 working days. Backend build has 4 days of float; training prep has 9. If design slips by 2 days, go-live slips by 2. If the backend slips by 3, nothing moves; by 5, go-live moves 1 day and the backend joins the critical path.

Day numbers are offsets from the start date. Convert them to calendar dates using the agreed working calendar, skipping weekends and holidays.

## Resources change the answer

The calculation above assumes unlimited people. If the same developer does both backend and frontend, they cannot run in parallel and the real path is longer. After the pass, check each person's assignments for overlap. Where one person is double booked, either sequence their tasks (adding a dependency) or find more capacity. The resulting resource-constrained path is the one to commit to. Point the user to the resource-capacity-plan skill for detailed levelling.

## Milestones

Add zero-duration milestones for events that matter to stakeholders: design approved, build complete, testing passed, go-live. Report progress against milestones; few sponsors want to read task-level dates.

## Buffers

A schedule with every task at its most likely duration will usually finish late. Rather than padding each task, add a visible buffer before key milestones or the end date, sized from the estimate ranges and the risk register. Say plainly which date is the target and which includes buffer.

## Sanity checks

- No circular dependencies.
- No task without a predecessor or successor, apart from start and finish.
- No hard-coded start dates on tasks that should follow dependencies; fixed dates break the logic when things change.
- Long tasks (several weeks) are broken down so slippage is seen early.
- The critical path makes sense to the team. If it runs through a trivial task, a dependency is probably wrong.
- Near-critical paths (float of a day or two) are listed too, since they can become critical quickly.

## Output

Give the table above for the user's tasks, the critical path in words, the finish date on the chosen calendar, the near-critical tasks, and resource clashes found. Offer a table with ID, name, start, finish, predecessors and owner columns that imports into common spreadsheet or scheduling tools. The agent does not change dates in a shared plan or notify the team without the user's OK.
