---
name: timesheet
description: Reconstruct a day or week of work from notes, calendar entries, meeting recaps, or git history and log it to Task LaunchPad as time entries. Use when the user says "log my time", "fill in my timesheet", "I forgot to track this week", "log yesterday", or pastes a list of what they worked on.
---

# Timesheet

Turn a messy recollection of work into correctly-formed time entries. **Always draft
first, write only after approval.**

## 1. Ground yourself

Call `get_creation_requirements` once. Use its `today` and `timeZone` (US Central) to
resolve "yesterday", "this week", "last Friday" — never your own clock, never UTC.
It also returns the actor, their role, and the team roster.

Internal users may only log to themselves. Managers may log for another active member
returned in `teamMembers`; if the user says "log 3h for Dana", resolve Dana by `id`
from that roster — names are not unique, so if two match, ask which.

## 2. Gather the raw material

Take whatever the user gave you. If they gave nothing, ask for one of: their notes,
their calendar for the period, or a repo path you can run `git log --author=... --since=...`
against. Do not invent work.

## 3. Match work to tasks

For each chunk of work, find the task with `list_tasks` (use `search`, `projectId`, or
`assigneeId`). Rows already carry `projectName`, `milestoneName`, and `assigneeName` —
report from them, don't re-resolve.

- Remember `list_tasks` returns **open work only**. If the work was on something already
  finished, pass `includeCompleted: true`.
- No confident match → do not guess a task. Ask, or offer to create one (see the
  `scope-to-tasks` skill).
- One task, several days → one entry per day, not one lump.

## 4. Draft the table

Show a markdown table before writing anything:

| Date | Task | Project | Who | Minutes | Billable | Title |

Rules for the draft:
- **Round to quarter hours** — minutes must be a multiple of 15. Round the day's total,
  not each entry, so a 7h55m day doesn't inflate to 8h30m.
- Flag any day whose total exceeds 10h or falls under 4h on a stated working day.
- `billable` is a real business decision. Client project work is billable; internal
  meetings, admin, sales, and unbilled rework are not. If you cannot tell, ask — never
  default silently.
- `title` is a short summary a client could read. `description` is required too: 1–3
  sentences of what actually happened and why. "Worked on task" is not acceptable in
  either field.

Ask for confirmation or corrections.

## 5. Write

Use **`log_time_entries`** for more than one entry — it validates everything up front
and inserts atomically, so a rejected batch never leaves a half-logged week. Max 100
per call. `log_time_entry` is the single-entry form.

Omit `projectId`/`milestoneId`; the task determines both.

The response returns the saved entries plus billable and non-billable totals. Report
those totals back — do not re-read with `list_time_entries`.

## Fixing mistakes

`update_time_entry` for a wrong duration, date, or billable flag; changing `taskId`
alone moves the entry. `delete_time_entry` is permanent and needs `confirm: true` —
ask the user immediately before calling it.
