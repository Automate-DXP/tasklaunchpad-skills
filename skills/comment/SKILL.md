---
name: comment
description: Post a comment on a Task LaunchPad task or work request and @mention the people who need to see it, so they get a notification. Use when the user says "comment on", "leave a note on", "reply on", "loop in", "ask <person> about", "tag <person>", "@mention", "flag this to", or "follow up with the team on".
---

# Comment

Leave a comment on a task or a work request, and notify the people who need to read it.
**Draft first, post only after approval** — a comment is visible to the whole team and
cannot be edited or deleted from here.

## 1. Know who you can mention

`get_creation_requirements` gives you the actor and the roster. **The roster spelling is
the mention.** A mention only fires when the body contains `@` followed by a person's
exact full display name — `@Jane Doe`, not `@Jane`, not `@jdoe`, not `@Jane D.`. Anything
else posts as ordinary text and notifies nobody.

Two people can share a first name, which is exactly why the full name is required. If the
user says "ask Ryan", and the roster has more than one Ryan, **ask which one** rather than
picking.

If the person isn't on the roster (a client contact, someone deactivated), say so — you
cannot mention them from here.

## 2. Resolve the thread

Exactly one of:

- a task → `list_tasks` with `search`
- a work request → `list_work_requests` with `search`

If the search returns more than one plausible match, show them and ask. Never invent an id.

Then `list_comments` on it. Always read before writing:

- Someone may have already asked or answered this — you'd be adding noise.
- You can match the thread's tone and see who is already involved.
- It tells you whether the question you're about to ask has context you're missing.

`list_comments` returns most-recent first, plain text, with any `@names` still in the body.

## 3. Draft

Show the exact body you intend to post, plus who it will notify:

```
Task: Wire up the export button  (Acme Portal)
Notifies: Jane Doe

@Jane Doe the CSV export is landing on staging today — can you spot-check the
column order before we ship it Thursday?
```

Rules:
- **Plain text.** No HTML, no markdown headers. Line breaks are fine.
- Put the `@Full Name` where it reads naturally, usually at the front for a direct ask.
- Say the thing. A comment is one to four sentences: what happened or what you need, and
  from whom by when. If it needs more than that it wants a task, not a comment.
- Only mention people who need to act or decide. Mentioning five people to be safe trains
  everyone to ignore mentions.
- Don't mention the task's assignee just to inform them — the app already notifies the
  assignee on every new comment. Mention them only when the ask is specifically theirs.
- Never invent status you haven't verified. If you're reporting on work, read the task
  first.

Ask for corrections. Re-show if anything material changes.

## 4. Post

`add_comment` with the `taskId` **or** the `workRequestId` (exactly one) and the `body`.
You do not pass mention ids — the server resolves the `@names` in the text against the
roster, so the comment and the notification can never disagree.

The response tells you what actually happened. **Read both lists back:**

- `mentioned` — who was notified.
- `unresolvedMentions` — `@names` that matched nobody. The comment posted, but those
  people were **not** notified. Tell the user, and offer to post a corrected follow-up
  with the roster spelling. Do not claim someone was looped in when this list names them.

Report from the response; don't re-read the thread.

## Not this skill

- **Assigning work** → that's `create_task` or `update_task`. A comment asking someone to
  do something is not an assignment, and won't show up on their plate.
- **QA notes** → the QA thread on a task is a separate, reviewer-only conversation that
  lives in the app's QA flow. `add_comment` writes to the main thread only.
- **Client-facing updates** → use `project-brief`. Task comments are internal.
