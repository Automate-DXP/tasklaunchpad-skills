---
name: chase-missing-time
description: Find tasks on a Task LaunchPad project with no logged time and ask each assignee to log it, in the task comments, @mentioning them so they get notified. Manager-only. Use when the user says "who hasn't logged time", "find tasks with no time entries", "chase missing time", "nudge people to log hours", "unlogged work on <project>", or "which tasks have no hours".
---

# Chase missing time

Find the tasks on a project that have **no time logged against them at all** and ask each
assignee to fill it in, in the task's own comment thread. **Manager-only. Draft the whole
batch, post nothing until the user approves it.**

Unlogged work is money you can't invoice and a project that looks cheaper than it was, so
this is worth running before a billing period closes — but a nudge on a task nobody has
started yet is just noise. The filtering in step 3 is the skill.

## 1. Scope it to one project

`get_creation_requirements` first, for the actor, the roster, and `today` in the org time
zone.

Then resolve the project with `list_projects`. This skill runs **one project at a time**:
"no time logged" only means something against a project's own rhythm, and a whole-account
sweep would post hundreds of comments. If the user names several, do them one at a time
and say so.

## 2. Find the tasks with zero logged time

Two calls, no diffing of paged time entries:

1. `list_tasks({ projectId, includeCompleted: true })` — page until `nextOffset` is null.
   Include completed work: a **done** task with no logged hours is the single most
   expensive case here.
2. `time_report({ groupBy: 'task', projectId })` — Manager-only, and it aggregates *every*
   matching time entry rather than one page, so it is authoritative.

Every `groups[].key` in the report is a task id **with** logged time. Any task from step 1
whose id is absent from that set has zero. Do not try to establish this by paging
`list_time_entries` — a partial read makes tasks look unlogged when they aren't, and you
would be nudging people over your own truncation.

## 3. Drop the ones where zero is the right answer

Zero logged time is only a problem once work should have started. Remove, and report each
as a count:

- **`backlog` and `todo`** — not started. Nothing to log.
- **`startDate` in the future** — same.
- **No assignee** — nobody to ask. List these separately.
- **Created in the last 2 days** — give people the week.
- **Already asked** — see step 4.

What's left, in the order worth caring about:

1. **`done` with zero time** — finished work nobody billed. Chase these first.
2. **`inqa`** — it was built, so time exists somewhere unlogged.
3. **`inprogress`, `blocked`, `atrisk`, past `startDate`** — in flight with nothing logged.

## 4. Don't ask twice

`list_comments({ taskId })` on every candidate. Skip it when **the actor already asked for
time on that task and the assignee hasn't commented since**. Also skip when the thread
already answers it ("this was done under the retainer task instead") — surface that to the
user rather than asking again.

## 5. The done-task catch

A task marked done **rejects new time entries**: the database refuses with *"This task is
marked done — reopen it before logging more time."* So for a `done` task, asking someone to
"log your time" sends them into an error.

Say the real thing instead:

```
@Jane Doe this is marked done but has no time logged against it. Tell me the hours and
I'll reopen it so you can add them, or reopen it yourself, log, and close it again.
```

Never tell someone to log time on a done task without that. For every other status the
plain ask is fine:

```
@Ryan McGonagle no time is logged against this yet and it's been in progress since
2026-07-20 — can you add your hours?
```

## 6. Draft

Show the batch before anything posts:

```
Acme Portal · 34 tasks · 9 with no logged time · 6 will be commented on

| Task                          | Status      | Started    | Est.  | Assignee       |
|-------------------------------|-------------|------------|-------|----------------|
| Wire up the export button     | done        | 2026-07-18 | 6h    | Jane Doe       |
| Migrate the invoice templates | inprogress  | 2026-07-20 | 12h   | Ryan McGonagle |

Skipped: 2 not started, 1 unassigned (Fix the footer links)
```

Rules:
- **`@` + the exact roster display name**, taken verbatim from the row's `assigneeName`.
  `@Jane` notifies nobody.
- One comment per task, mentioning **only the assignee**.
- Ask for the hours; don't guess them, and never log time on someone's behalf. If the user
  wants that, the `timesheet` skill does it properly with their own numbers.
- Mention the estimate only when there is one — "no hours against a 12h estimate" is a
  fair thing to point out; inventing an expectation is not.
- Two sentences. Plain text.
- **Default cap: 25 comments**, then ask.

## 7. Post

`add_comment` per approved task. Check each response: `mentioned` names the assignee,
`unresolvedMentions` is empty. A comment whose mention didn't resolve notified nobody —
report that rather than counting it as chased.

Close with the totals: how many tasks have no time, how many you asked about, the
unassigned list, and — if the user is heading into invoicing — that `billing-check` audits
the time that *is* logged.
