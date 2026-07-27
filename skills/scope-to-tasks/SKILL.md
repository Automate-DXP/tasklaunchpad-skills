---
name: scope-to-tasks
description: Turn a spec, work request, SOW, or meeting notes into properly-formed Task LaunchPad tasks on the right project and milestone. Use when the user says "break this down into tasks", "scope this out", "create tasks from these notes", "turn this work request into tasks", or pastes requirements and asks for a plan.
---

# Scope to Tasks

`create_task` requires the **complete** task form — fourteen fields, no defaults. That
is the whole difficulty of this skill: most of those fields are business decisions.
Draft everything, get approval, then write.

## 1. Ground yourself

Call `get_creation_requirements`. It returns `today`, the actor, the active
`taskTypes`, and the `teamMembers` roster. Every task type you use must be an active
value from that list.

## 2. Find the destination

`list_projects` (with `search`) → project `id` and `milestonesEnabled`.

If the project has milestones, `list_milestones` and pick one. `milestoneId` may only be
`null` when the project has no active milestones — a task without one on a
milestone-enabled project will be rejected.

If the source is a work request, `list_work_requests` (filter by `projectId` or
`search`) gives you the name, description, priority, and type of work to inherit.

## 3. Decompose

Good tasks are one person, one deliverable, one to three days. Split anything larger.
Do not create a task for a step that is really an acceptance criterion — put those in
the description.

Check `list_tasks` on the project first. Do not recreate work that already exists;
propose updating those instead. That call stops at 50 rows and sets `nextOffset` when
there are more — page until it clears, because a half-read list is how you end up
creating a duplicate of something already in flight.

## 4. Fill the form

For each task, decide:

| Field | How to decide |
|---|---|
| `title` | Verb-first, specific. "Add CSV export to invoice list", not "Invoices". |
| `description` | What done looks like, plus acceptance criteria. Required, non-empty. |
| `taskType` | Active value from `taskTypes`. |
| `assigneeId` | From `teamMembers`, resolved by `id` — names are not unique. |
| `startDate` / `dueDate` | YYYY-MM-DD, due on or after start, sequenced so dependent work starts after its predecessor is due. |
| `status` | `backlog` for unstarted scoped work; `todo` when it's ready to pick up. |
| `priority` | `urgent`/`high`/`med`/`low` — inherit from the work request when there is one. |
| `complexity` | `xs`/`s`/`m`/`l`/`xl`. |
| `active` | `true` for the working views; `false` for backlog-state work you don't want cluttering boards. |
| `hoursBillable` / `hoursNonBillable` | Scheduled estimate, both required, `0` where none. |

**Never silently choose a business decision.** Assignee, dates, billable split, and
priority are the ones you will be tempted to guess. If the source material doesn't
determine them, ask — one batched question listing what you need, not a drip of them.
Complexity and task type you may infer, stating your reasoning.

## 5. Confirm, then write

Show the full set as a table and get explicit approval. Then call `create_task` per
task, in dependency order.

Each call returns the saved task — report titles and IDs from those responses rather
than re-listing. If one fails partway through, say exactly which tasks were created
before the failure; there is no batch rollback for task creation.
