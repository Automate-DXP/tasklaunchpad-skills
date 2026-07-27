---
name: project-brief
description: Write a client-ready status update for one Task LaunchPad project — what shipped, what's in flight, what's blocked, hours used, and open requests. Use when the user says "status update", "client update", "project brief", "write up where <project> stands", or "what do I tell the client".
---

# Project Brief

Read-only. **Never call a write tool from this skill.**

The output is going to a client, or to a manager who will forward it to one. Write like
that is true: no internal jargon, no status enum names, no UUIDs, no staff-blaming.

## 1. Ground yourself

Call `get_creation_requirements` for `today` (US Central), then `list_projects` with
`search` to resolve the project. If the name is ambiguous, ask which one — do not pick.

Default reporting window: the last 14 days. Accept whatever period the user names.

## 2. Gather

- `list_milestones` for the project — the structure the update hangs on.
- `list_tasks` `projectId`, `status: 'done'`, plus `dueFrom` covering the window —
  what shipped.
- `list_tasks` `projectId`, `status: 'inprogress'` — what's in flight.
- `list_tasks` `projectId`, `status: 'blocked'` and `status: 'atrisk'` — the honest part.
- `list_tasks` `projectId`, `dueFrom: today` — what's next.
- `list_work_requests` `projectId` — open client asks and where they stand.
- Managers only: `time_report` `groupBy: 'project'` with `projectId` and the window,
  for hours. Skip silently if the tool isn't available to this user.

Task rows already carry `projectName`, `milestoneName`, and `assigneeName`. Pull
descriptions with `get_task` only for the two or three items that need a sentence of
explanation.

`list_tasks` stops at 50 rows and sets `nextOffset` when there are more. A long-running
project will hit that on the completed bucket. Page until `nextOffset` is null before
you claim what shipped — a status update that silently omits work is worse than a late
one. Bound `dueFrom` to the reporting window so you aren't paging through project
history to describe a fortnight.

## 3. Write

```
## <Project> — status as of <date>

<Two or three sentences: overall trajectory, and whether it is on track.
Lead with the honest verdict, not a list.>

**Completed since <date>**
- <Outcome in client language, not the task title verbatim>

**In progress**
- <Item> — <what remains, expected completion>

**Needs your input**
- <Blocked item> — <exactly what is needed and from whom>

**Coming up**
- <Next milestone or batch of work, with dates>

**Open requests**
- <Work request> — <current standing>

**Hours** — <billable> billable / <non-billable> non-billable this period
```

Rules:
- Translate statuses into plain English. "Blocked on client feedback", not `blocked`.
- Never name a staff member as the reason something slipped. Name the dependency.
- Blockers waiting on the *client* go under "Needs your input" with a specific ask —
  this is the section that actually moves a project.
- Drop empty sections rather than writing "none".
- Omit the hours line entirely if the time report wasn't available.

## 4. Hand off

Present the draft and offer to adjust tone or length. Do not send it anywhere — this
skill writes the update, the human sends it.
