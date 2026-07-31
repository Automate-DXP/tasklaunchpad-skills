# Task LaunchPad skills

Agent skills for the [Task LaunchPad](https://automatedxp.com) MCP server — the
workflows people actually run against their projects, tasks, and time, packaged so an
AI agent can run them properly.

These are prompts, not code. Each skill tells the agent which MCP tools to call, in what
order, and what judgment to apply between the calls. Nothing here executes on your
machine or ours.

The one exception is `release-notes`, which asks your agent to run read-only git
commands (`git log`, `git diff --stat`, `git merge-base`) in the repo you point it at, so
it can describe what actually shipped. It never writes to your repository.

| Skill | Who | Writes? | What it does |
|---|---|---|---|
| `timesheet` | everyone | yes, after approval | Reconstruct a day or week from notes, calendar, or commits and log it |
| `my-day` | everyone | no | Morning triage: overdue, blocked, in QA, due today — ranked |
| `scope-to-tasks` | everyone | yes, after approval | Spec, work request, or meeting notes → fully-formed tasks |
| `comment` | everyone | yes, after approval | Comment on a task or work request, @mentioning whoever needs to see it |
| `project-brief` | everyone | no | Client-ready status update for one project |
| `release-notes` | everyone | yes, after approval | Read a finished git branch → entries in that day's release doc, linked to the GitHub PR when there is one |
| `portfolio-review` | manager | no | Weekly cross-project health: hours, overdue work, load |
| `billing-check` | manager | only on explicit approval | Audit a billing period before you invoice |
| `chase-overdue` | manager | yes, after approval | This week's overdue tasks → one comment per task asking the assignee for an update |
| `chase-missing-time` | manager | yes, after approval | A project's tasks with no logged time → one comment per task asking for it |

## Before you install

**Connect the Task LaunchPad MCP server first.** These skills call its tools and do
nothing without it. Settings → MCP in the app gives you the exact commands for your
client, including the sign-in step.

Your existing permissions apply to every call. A skill cannot see or change anything
your account couldn't already — the manager-only skills simply refuse for everyone
else.

## Install

**Claude Code**

```
/plugin marketplace add https://github.com/Automate-DXP/tasklaunchpad-skills
/plugin install tasklaunchpad
```

**Codex**

```
codex plugin marketplace add https://github.com/Automate-DXP/tasklaunchpad-skills
codex plugin add tasklaunchpad
```

**Cursor, VS Code, or anything else that reads `~/.claude/skills`**

```
git clone https://github.com/Automate-DXP/tasklaunchpad-skills.git
mkdir -p ~/.claude/skills
cp -r tasklaunchpad-skills/skills/* ~/.claude/skills/
```

## Using them

You don't invoke a skill by name. Ask for the thing you want and the agent loads the
matching skill itself:

> log my time for this week — here are my notes
>
> what's on my plate today?
>
> break this spec into tasks on the Acme redesign
>
> write a status update for Acme I can send the client
>
> document what shipped on this branch
>
> ask @Jane about the blocked payment task
>
> chase everything overdue this week

Every skill that writes drafts a table and waits for your approval first. The read-only
ones never call a write tool at all.

## Conventions every skill follows

- `get_creation_requirements` first — it returns the actor, the team roster, the task
  types, and today's date in the org time zone. Relative dates resolve against that,
  never UTC.
- Resolve people and records by id. Display names are not unique.
- Draft before writing.
- Deletes need explicit confirmation, every time.

## Contributing a skill

A skill earns its place only if it needs a multi-call recipe, real business judgment, or
output formatting a model would otherwise botch. A skill that wraps one tool call is
worse than no skill — the MCP server's own tool descriptions already cover that.

Keep them grounded in the live tool surface. If a tool's parameters change, the skill
that uses it changes with them.

## License

MIT
