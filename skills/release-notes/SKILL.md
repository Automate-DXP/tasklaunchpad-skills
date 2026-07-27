---
name: release-notes
description: Read everything that happened on the current git branch and add it to the day's release doc on a Task LaunchPad project, so each project accumulates a dated set of daily release documents. Use when the user says "document this release", "write release notes", "I just finished this feature", "log what shipped", "add this to the release doc", or asks what shipped on a project.
---

# Release Notes

Turn a finished branch into release documentation on the project's **Releases** tab.
Run it when the work is done — right before or right after the PR lands. **Draft first,
write only after approval.**

## The model: one doc per day

A project's releases are organized as **one document per calendar day** (US Central).
There is no "create a doc" step — the doc for a day exists as soon as the first entry is
filed against that date, and every later entry with the same `releasedOn` lands in that
same doc. So running this skill three times today appends three entries to today's doc;
running it tomorrow starts tomorrow's.

Practically: leave `releasedOn` alone unless the work shipped on an earlier day, and
never split one day across several dates to keep entries apart.

## 1. Read the branch

Everything you need is in git. Run these from the repo root:

```
git rev-parse --abbrev-ref HEAD                 # branch
git rev-parse HEAD                              # head commit sha
git merge-base origin/main HEAD                 # where the branch diverged  →  $BASE
git log --no-merges --format='%h %s%n%b' $BASE..HEAD
git diff --stat $BASE..HEAD
```

If the branch **is** the default branch, or `$BASE..HEAD` is empty, say so and ask what
range to document rather than inventing one. If the user names a PR instead, `gh pr view
<n> --json title,body,commits,files` is an acceptable substitute.

Read the commit bodies and the changed file list, not just the subject lines — the
subjects say what was touched, the bodies and the diffstat say what actually changed.
Read the actual diff for anything you can't explain from the commit messages.

## 2. Resolve the project

`list_projects` with `search`. If the repo maps cleanly to one project, propose it and
let the user confirm. If the name is ambiguous or there is no obvious match, **ask** —
never pick for them, and never invent an id.

Then `list_release_notes` with that `projectId` and `releasedFrom` set to a week ago.
Three reasons: you see what is already in today's doc so you append rather than repeat,
you can match the house style, and you can tell whether this branch was already
documented (same `branch` value → you are about to duplicate it; ask before adding
another).

## 3. Split the work into entries

One entry per shippable thing, not one per commit and not one per branch. Several
entries filed on the same date read as sections of that day's doc, so err toward
separate entries over one lumped entry.

- A branch that builds one feature → **one** `feature` entry.
- A branch that also fixed unrelated bugs along the way → the feature entry plus a
  separate `fix` entry for each, because someone scanning for "when did we fix X" needs
  to find X on its own line.
- Dependency bumps, refactors, and config changes with no user-visible effect → one
  `chore` entry, or leave them out entirely if nothing changed for anyone.

`kind` is `feature`, `fix`, or `chore`.

## 4. Draft

Show the entries before writing. For each:

```
[feature] <Title — what shipped, in plain language>
released <YYYY-MM-DD>   branch <branch>   <sha>

<One or two sentences: what this does and who it is for.>

What changed
- <Concrete change, in terms of behavior not files>
- <...>

Notes
- <Migration applied, config needed, flag to flip, or follow-up left behind>
```

Rules:
- **Plain text only.** No HTML — the body renders as text, tags will show up literally.
  Markdown-style `-` bullets are the house style.
- Write for the person who reads this in six months and was not in the room. "Time page
  All-time total now rounds once, like Reports" beats "fixed rounding bug".
- Behavior over implementation. Name a file only when a reader would need it.
- **Anything with a deploy consequence goes in Notes**: a migration that still needs
  applying, an env var, a feature flag, a manual backfill. This is the part that gets
  lost, and the reason the log exists.
- `releasedOn` defaults to today in US Central, which files the entry in today's doc.
  Use the merge date instead if the work actually landed on an earlier day — that puts it
  in that day's doc, where someone looking up "what shipped Tuesday" will find it.
- Don't pad. A one-line fix gets a one-line entry.

Ask for corrections. Fix and re-show if the user changes anything material.

## 5. Write

`create_release_note` per entry, with `projectId`, `title`, `body`, `kind`, plus
`branch` and `commitSha` from step 1 — that provenance is what lets someone trace an
entry back to the code.

It returns the saved record. Report from that response; do not re-read with
`list_release_notes`. Tell the user which day's doc the entries landed in, on which
project — that day's doc is what they'll open on the Releases tab, and it has a "Copy
doc" button if they want to paste the whole day into Slack or a changelog.

## Fixing mistakes

There is no update or delete tool here on purpose — release documentation should not be
silently rewritten by an agent. Send the user to the project's **Releases** tab to edit
or remove an entry by hand.
