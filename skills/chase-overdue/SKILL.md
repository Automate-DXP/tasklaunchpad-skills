---
name: chase-overdue
description: Find this week's overdue Task LaunchPad tasks and ask each assignee for an update in the task comments, @mentioning them so they get notified. Manager-only. Use when the user says "chase overdue tasks", "ask for updates on late work", "nudge the team on overdue", "who's behind", "follow up on late tasks", or "comment on everything overdue".
---

# Chase overdue

Find the tasks that blew their due date this week and ask each assignee, in the task's
own comment thread, what's going on. **Manager-only. Draft the whole batch, post nothing
until the user approves it.**

This posts public comments and fires a notification per task. A run that nudges the wrong
20 people is worse than not running it, so the filtering below is the point of the skill —
not the commenting.

## 1. Establish today

`get_creation_requirements` gives you the actor, the roster, and **`today` in the org time
zone**. Every date below is derived from that value — never from your own clock, never UTC.

Compute and state these before querying:
- `yesterday` = the day before `today`. Overdue means due **on or before** yesterday.
- `weekStart` = Monday of the week containing `today`.

## 2. Find the overdue work

`list_tasks` with `dueFrom: weekStart` and `dueTo: yesterday`. Page until `nextOffset`
is null — the cap is 50 rows a page and a partial read silently under-reports.

`list_tasks` already excludes done and cancelled work, and returns `assigneeName`,
`projectName`, and `dueDate` on every row, so you need no per-task lookup.

Then run it again with `dueTo: yesterday` and **no** `dueFrom` to get the full overdue
count. The difference is the backlog older than this week. **Report that number and stop
there** — do not comment on it. Chasing something four months late in a comment thread
doesn't move it; tell the user it exists and let them decide.

If the user asked for a single project, add `projectId`. If they asked for everything
overdue regardless of age, drop `dueFrom` and say that's what you're doing.

## 3. Drop the ones a comment won't help

Remove from the batch, and report each group as a count:

- **No assignee** — nobody to mention. This is the manager's problem to fix, not a
  comment. List these separately by name so they can be assigned.
- **`onhold`** — deliberately paused. Nudging is noise.
- **Already asked** — see step 4.

Keep `blocked` and `atrisk`, but the ask changes: for those the question is what they're
waiting on, not where the work is.

## 4. Don't ask twice

For every surviving candidate, `list_comments({ taskId })`. Skip the task when **the
actor already asked for an update on it and the assignee hasn't commented since.** That
is the check that makes this safe to run every Monday; without it the skill turns into a
weekly guilt-trip on the same stale tasks.

If the assignee *did* reply after the last nudge and the task is still overdue, it's fair
to ask again — but reference what they said rather than repeating the original question.

Read the last few comments on each task anyway. If the thread already explains the delay
("waiting on the client until the 14th"), don't ask — surface it to the user instead. That
answer is what they actually wanted.

## 5. Draft

Show the whole batch as a table, then the exact body of each comment. Nothing is posted
until the user says go.

```
7 overdue this week · 5 will be commented on · 2 skipped
Also overdue but older than this week: 9 tasks (not touched)

| Task                          | Project     | Due        | Late | Assignee        |
|-------------------------------|-------------|------------|------|-----------------|
| Wire up the export button     | Acme Portal | 2026-07-24 | 4d   | Jane Doe        |
| Migrate the invoice templates | Acme Portal | 2026-07-22 | 6d   | Ryan McGonagle  |

Skipped: 1 unassigned (Fix the footer links), 1 already asked 2 days ago (SSO cutover)
```

Comment bodies — one per task, and short:

```
@Jane Doe this was due 2026-07-24 — where does it stand? If the date needs to move,
reply with the new one and I'll update it.
```

For a `blocked` or `atrisk` task:

```
@Ryan McGonagle this is marked blocked and went past its 2026-07-22 due date — what
are you waiting on, and who do you need?
```

Rules:
- **`@` + the exact roster display name.** `assigneeName` from `list_tasks` is already
  that spelling — use it verbatim. `@Jane` notifies nobody.
- One comment per task. Never one comment listing five tasks, and never five comments on
  one task.
- Mention **only the assignee.** Not the project manager, not the whole team. A public
  pile-on is not a status request.
- Name the actual due date and ask one answerable question. No "please advise", no
  guilt, no exclamation marks.
- Never assert why it's late or what the new date should be — you don't know.
- Plain text, two sentences at most.
- **Default cap: 25 comments.** Above that, show the count and ask before posting; a
  50-notification morning trains people to ignore mentions.

## 6. Post

`add_comment` per approved task with its `taskId` and `body`.

Check every response: `mentioned` must name the assignee and `unresolvedMentions` must be
empty. If a name didn't resolve, that comment posted but **notified nobody** — say so and
offer to repost with the roster spelling rather than reporting a nudge that never landed.

Report what went out, what was skipped and why, the unassigned list, and the older-overdue
count. Then say the obvious next thing: the due dates that need moving are an
`update_task` away, once people answer.
