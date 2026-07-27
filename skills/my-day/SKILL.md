---
name: my-day
description: Morning triage of your Task LaunchPad work — what's overdue, blocked, sitting in QA, and due today, ranked with a recommendation of what to do first. Use when the user says "what's on my plate", "my day", "standup", "what should I work on", or "what's overdue".
---

# My Day

Read-only. **Never call a write tool from this skill** — no create, update, log, or
delete, even if the triage makes an obvious fix look tempting. Offer it, don't do it.

## 1. Ground yourself

Call `get_creation_requirements`. Use `actor.userId` as the default assignee filter and
`today` (US Central) for every date comparison.

If the user asks about someone else and `actor.mayChooseOtherUsers` is true, resolve
that person from `teamMembers` by `id` and filter on them instead.

## 2. Pull the buckets

Run these `list_tasks` calls (they're independent — issue them together):

- **Recently overdue** — `assigneeId`, `dueFrom: <today−60d>`, `dueTo: <yesterday>`
- **Due today** — `assigneeId`, `dueFrom: today`, `dueTo: today`
- **Rest of the week** — `assigneeId`, `dueFrom: <tomorrow>`, `dueTo: <today+7>`
- **Blocked** — `assigneeId`, `status: 'blocked'`
- **At risk** — `assigneeId`, `status: 'atrisk'`
- **In QA** — `assigneeId`, `status: 'inqa'`

**Always bound the overdue window.** `dueTo` on its own means "everything ever," which
comes back oldest-first and stops at 50 rows. On a real account that returns a wall of
long-dead tasks and silently hides everything overdue this month — the exact opposite of
triage. Sixty days is the default; widen it only if the bounded query comes back empty.

**Check `nextOffset` on every bucket.** If it is not null the list was truncated. Either
page until it clears or say plainly that you are showing part of the bucket. Never
present a truncated list as the whole picture.

**Measure the dead backlog, don't list it.** Run one more `list_tasks` with
`dueTo: <today−60d>` and `limit: 1`. If it returns a row, report a single line — the
oldest due date, and "50+" if `nextOffset` is set — and suggest archiving. There is no
total count in the response, so do not page hundreds of rows just to print a number.
These are records, not work; listing them buries the handful of things that matter
today.

**Deduplicate before reporting.** The buckets overlap by design: a task in QA that is
also due today comes back in both calls. Assign each task to exactly one section using
the ranking below, and never print the same id twice.

Note on QA: the queue is the `inqa` status. Tasks there are usually waiting on a
reviewer, not on the assignee — call that out rather than listing them as "your work".

## 3. Rank

Order by what actually costs the most if ignored, not by due date alone:

1. Blocked work that is also overdue — someone else is the blocker; nudging is the job.
2. Overdue, `urgent` or `high` priority.
3. Due today.
4. At risk.
5. Overdue, medium or low priority.
6. Everything else this week.

Each task lands in one section only, highest rung wins.

Deprioritize anything sitting in `inqa` awaiting review — it isn't the user's move.

Recency breaks ties within a rung. Something four days late on a live client is a
sharper problem than something forty days late that nobody has chased; say so rather
than sorting purely by how overdue it is.

## 4. Report

Compact. One line per task: title, project, due date, priority, and *why it's ranked
there*. Group under the headings above; drop empty groups entirely rather than printing
"none". If a section runs past about eight tasks, list the top ones and give a count for
the remainder.

Close with **one** recommended first action and a single sentence of reasoning. If
nothing is overdue or blocked, say the queue is clean and name the highest-value thing
to pull forward — don't manufacture urgency.
