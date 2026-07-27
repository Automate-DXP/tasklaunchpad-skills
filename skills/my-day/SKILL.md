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

- **Overdue** — `assigneeId`, `dueTo: <yesterday>`
- **Due today** — `assigneeId`, `dueFrom: today`, `dueTo: today`
- **This week** — `assigneeId`, `dueFrom: today`, `dueTo: <today+7>`
- **Blocked** — `assigneeId`, `status: 'blocked'`
- **At risk** — `assigneeId`, `status: 'atrisk'`
- **In QA** — `assigneeId`, `status: 'inqa'`

Note on QA: the queue is the `inqa` status. Tasks there are usually waiting on a
reviewer, not on the assignee — call that out rather than listing them as "your work".

## 3. Rank

Order by what actually costs the most if ignored, not by due date alone:

1. Blocked work that is also overdue — someone else is the blocker; nudging is the job.
2. Overdue, `urgent` or `high` priority.
3. Due today.
4. At risk.
5. Everything else this week.

Deprioritize anything sitting in `inqa` awaiting review — it isn't the user's move.

## 4. Report

Compact. One line per task: title, project, due date, priority, and *why it's ranked
there*. Group under the headings above; drop empty groups entirely rather than printing
"none".

Close with **one** recommended first action and a single sentence of reasoning. If
nothing is overdue or blocked, say the queue is clean and name the highest-value thing
to pull forward — don't manufacture urgency.
