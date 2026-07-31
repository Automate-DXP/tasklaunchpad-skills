---
name: release-notes
description: Read everything that happened on the current git branch and add it to the day's release doc on a Task LaunchPad project, preserving the originating GitHub pull request when available. Use when the user says "document this release", "write release notes", "I just finished this feature", "log what shipped", "add this to the release doc", or asks what shipped on a project.
---

# Release Notes

Turn a finished branch into release documentation on the project's **Releases** tab.
Run it when the work is done — right before or right after the PR lands. **Draft first,
write only after approval.**

Entries are **short and non-technical** — a title and a couple of sentences, written for
the whole team rather than for engineers. Only features and fixes get logged.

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
gh pr view --json url --jq .url                 # GitHub PR URL, when one exists
```

If the branch **is** the default branch, or `$BASE..HEAD` is empty, say so and ask what
range to document rather than inventing one. If the user names a PR instead, `gh pr view
<n> --json title,body,commits,files,url` is an acceptable substitute.

Read the commit bodies and the changed file list, not just the subject lines — the
subjects say what was touched, the bodies and the diffstat say what actually changed.
Read the actual diff for anything you can't explain from the commit messages.

Keep the exact `url` returned by `gh pr view` as `githubPrUrl`. If the branch has no
GitHub PR, `gh` is unavailable, or the remote is not github.com, leave `githubPrUrl`
unset. Never construct a PR URL from a branch name, commit, or guessed repository.

## 2. Resolve the project

Start from the repo, not the name. Get this repo's origin with

```
gh repo view --json url --jq .url               # e.g. https://github.com/owner/repo
```

then call `list_projects` and look for a project whose `githubRepo` matches that URL
(ignore a trailing `.git` or `/`). A match is the project — say which repo it matched and
carry on without asking.

No match, or no `githubRepo` set anywhere? Fall back to `list_projects` with `search`. If
the repo maps cleanly to one project, propose it and let the user confirm. If the name is
ambiguous or there is no obvious match, **ask** — never pick for them, and never invent
an id. Worth mentioning once that setting **Project settings → GitHub repo** makes this
automatic next time.

Then `list_release_notes` with that `projectId` and `releasedFrom` set to a week ago.
Three reasons: you see what is already in today's doc so you append rather than repeat,
you can match the house style, and you can tell whether this branch was already
documented (same `branch` value → you are about to duplicate it; ask before adding
another).

## 3. Split the work into entries

**Two kinds only: `feature` (something new you can do) and `fix` (something broken now
works).** The audience is the whole team, most of whom don't read code.

- One entry per thing a teammate would actually notice. Not one per commit, not one per
  branch.
- A branch that builds one feature → **one** `feature` entry.
- Bugs fixed along the way → a separate `fix` entry each, so "when did we fix X" is
  findable on its own line.
- **Skip everything else.** Refactors, dependency bumps, regenerated types, migration
  file renames, test-only changes, internal cleanup. Nobody on the team reads those and
  they bury the entries that matter. Do not file `chore` entries.
- Bugs caught in review *before* the work shipped are not fixes — they never reached
  anyone. Fold the behavior they settled into the feature entry instead.
- If the entire branch is internal-only, say so and write nothing. Ask before filing
  anything at all.

## 4. Draft

Show the entries before writing. An entry is **a title and a short description. That's
it.**

```
[feature] Prev/next paging on the QA review screen
released <YYYY-MM-DD>
GitHub PR: <url, only when gh pr view returned one>

Reviewers can move straight to the next task from the review screen instead of
going back to the list every time.
```

Rules — you are writing for a teammate who doesn't code:
- **Title**: plain language, under ~60 characters, names the thing that changed. "Task
  reminders now follow your schedule", not "refactor reminder cron gate".
- **Description**: 1–3 sentences, ~50 words max. What you can now do, or what stopped
  being broken. Then stop.
- **No jargon, no internals.** No file paths, table or column names, SQL, commit SHAs,
  function names, or RLS/migration/API talk. If a sentence only makes sense to whoever
  wrote the code, cut it.
- Lead with the person, not the system: "You can now…", "Reviewers can now…", "The Time
  page total no longer…".
- **Plain text only.** No HTML — the body renders as text, so tags show up literally. At
  this length bullets are usually unnecessary; use them only for 2–3 genuinely separate
  points.
- If the change **isn't usable yet** (a setting still has to be turned on, a flag
  flipped), add one plain sentence saying so. That is the only operational detail worth a
  reader's time — leave out every other deploy detail.
- `releasedOn` defaults to today in US Central. Use the merge date instead if the work
  actually landed on an earlier day, so someone looking up "what shipped Tuesday" finds
  it there.
- Keep the GitHub PR URL in draft metadata, not in the title or description.
- Don't pad. Plenty of good entries are one sentence.

Bad → good:
- "Fixed rounding bug in timeRollups aggregation" → "The All-time total on the Time page
  now matches Reports."
- "Add release_notes table + RLS + 2 MCP tools" → "Every project now has a Releases tab
  showing what shipped each day."

Ask for corrections. Fix and re-show if the user changes anything material.

## 5. Write

`create_release_note` per entry, with `projectId`, `title`, `body`, `kind`, plus
`branch` and `commitSha` from step 1. When `gh pr view` returned a URL, also pass it as
`githubPrUrl`. These are separate fields, not body text — they keep the entry traceable
without putting technical metadata in front of a reader.

It returns the saved record. Report from that response; do not re-read with
`list_release_notes`. Tell the user which day's doc the entries landed in, on which
project — that day's doc is what they'll open on the Releases tab, and it has a "Copy
doc" button if they want to paste the whole day into Slack or a changelog.

## Fixing mistakes

`update_release_note` changes only the GitHub PR link. Use it when the user explicitly
asks to attach, replace, or clear that provenance on an existing entry. Do not silently
rewrite release documentation; send the user to the project's **Releases** tab to edit
the title, description, kind, date, or to remove an entry.

## Backfilling GitHub PR links

When the user explicitly asks to add links to existing releases:

1. Page through `list_release_notes` for the selected project.
2. Resolve each exact `commitSha` through GitHub's commit-to-pull-request lookup. Fall
   back to the stored `branch` only when the commit has no associated PR.
3. Show any ambiguous or unmatched entries instead of guessing. A matching title alone
   is not enough.
4. Call `update_release_note` once per confirmed entry with its `id` and exact
   `githubPrUrl`. Report from each saved response; do not create replacement entries.
