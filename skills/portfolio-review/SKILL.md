---
name: portfolio-review
description: Manager weekly review across all Task LaunchPad projects — where hours are going, which projects are stalling, who is overloaded, and what is overdue or unassigned. Use when the user says "portfolio review", "weekly review", "how are projects doing", "where did the hours go", or "who's overloaded".
---

# Portfolio Review

Manager-only (the report tools reject Internal users). Read-only — **never call a write
tool from this skill.** Surface the problems; let the manager decide the fix.

## 1. Ground yourself

Call `get_creation_requirements`. If `actor.role` is not `Manager`, stop and say the
review needs manager access.

Default window: the last 7 days ending on `today` (US Central). Accept any window the
user names instead.

## 2. Pull the aggregates

Reports summarize **every** matching row, not one page — use them instead of paging
through `list_tasks` or `list_time_entries`. Issue these together:

- `time_report` `groupBy: 'project'`, `fromDate`, `toDate`
- `time_report` `groupBy: 'user'`, `fromDate`, `toDate`
- `time_report` `groupBy: 'billable'`, `fromDate`, `toDate`
- `task_report` `groupBy: 'project'`
- `task_report` `groupBy: 'assignee'`

Minutes come back as integers — convert to hours for reporting, one decimal place.

## 3. Find the actual problems

Cross-reference the two report families. A project only matters here if something is
off. Look for:

- **Burning without shipping** — meaningful hours in the time report, `completedCount`
  near zero in the task report. The most expensive pattern there is.
- **Overdue clusters** — high `overdueCount` on one project or one assignee. One person
  with overdue work across several projects is a capacity problem, not a discipline one.
- **Silent projects** — open tasks in the task report, zero hours in the time report.
  Either stalled or being worked untracked; both are worth naming.
- **Billable mix** — non-billable share of the week. Call it out when it looks unusual
  for a client project.
- **Load imbalance** — the per-user time report against per-assignee open counts.
  Someone with the most open tasks and the fewest logged hours is blocked or drowning.
- **Scheduled vs actual** — `scheduledHours` from the task report against logged hours
  for the same project. A wide gap means the estimates are fiction or the scope moved.

Only drill into a specific project with `list_tasks` when a headline number needs an
explanation. Don't enumerate every task.

## 4. Report

Lead with **three to five findings, worst first**. Each one: what the numbers show, the
likely cause, and the decision it forces. Then a compact per-project table:

| Project | Hours | Billable % | Open | Overdue | Completed |

No finding is a valid outcome — say the portfolio looks healthy and give the table.
Don't pad the list to hit a count.
