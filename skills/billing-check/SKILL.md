---
name: billing-check
description: Pre-invoice audit of a Task LaunchPad billing period — catches mis-flagged billable time, junk entry descriptions, projects with activity but no logged hours, and unusual billable mix, before anything reaches a client invoice. Use when the user says "billing check", "pre-invoice review", "clean up time before invoicing", or "audit last month's time".
---

# Billing Check

Manager-only. **Read-only by default** — this skill finds problems and proposes fixes;
it does not correct them unless the user explicitly approves specific edits (see the
last section).

Money leaves the building based on this data. Be thorough before being brief.

## 1. Ground yourself

Call `get_creation_requirements`. Stop if `actor.role` is not `Manager`.

Default period: the previous calendar month relative to `today` (US Central). Confirm
the window with the user before auditing — invoicing periods vary by client.

## 2. Establish the shape of the period

- `time_report` `groupBy: 'project'` for the window
- `time_report` `groupBy: 'billable'` for the window
- `time_report` `groupBy: 'user'` for the window
- `task_report` `groupBy: 'project'` — to spot projects with activity but no time

Reports cover every matching row, so these totals are authoritative. Minutes → hours,
one decimal.

## 3. Hunt for the specific defects

Page `list_time_entries` for the window per project (use `limit`/`offset`, follow
`nextOffset` until exhausted). Flag:

- **Suspect billable flag** — internal-sounding work marked billable (admin, sales,
  internal meetings, rework on a bug you caused), or clearly client-facing delivery
  marked non-billable. Both directions cost money.
- **Unbillable descriptions** — a client will read these. Flag entries whose `title` is
  vague ("work", "misc", "catch up", a bare ticket number) or where `hasDescription` is
  false. Fetch the body with `get_time_entry` only for the ones you're about to flag.
- **Suspicious durations** — a single entry over 10 hours, or a day whose per-user total
  exceeds 12 hours. Also entries not on a quarter-hour boundary, which usually means a
  typo.
- **Weekend and holiday time** on client projects — legitimate sometimes, worth a look
  always.
- **Silent projects** — open tasks and recent task activity but zero hours in the
  window. Unlogged work is unbilled work; this is the most expensive finding in the list.
- **Billable mix drift** — a project's non-billable share well above its norm for the
  period.

## 4. Report

Group findings by project, worst first. Per finding: entry date, who, hours, what's
wrong, and the suggested correction. Give the period total, billable/non-billable split,
and the **hours at risk** — the sum of everything flagged.

## 5. Fixing (only on explicit approval)

Present corrections as a numbered list. The user picks which to apply. Then
`update_time_entry` per approved item (omitted fields stay unchanged). Never batch-apply
the whole list off a single "yes" — read back what you're about to change first.

Do not delete time entries here. `delete_time_entry` is permanent; unlogging billable
work is not a cleanup step.

## Known limits

The MCP surface exposes hours, not rates, budgets, or contract terms. This audit cannot
compute dollars, margin, or whether a retainer's included hours have been exceeded. Say
so rather than estimating.
