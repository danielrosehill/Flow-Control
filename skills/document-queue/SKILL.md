---
name: document-queue
description: Inject a section describing the flow-control task-queue system, its folder structure, and conventions into the repo's CLAUDE.md so future agents find and use it. Use after init-queue, or when the user asks to register/document the task queue in CLAUDE.md.
---

# Document the Task Queue in CLAUDE.md

Add or refresh a `## Task Queue` section in the repo's `CLAUDE.md` so any Claude Code agent opened in this repo immediately knows the queue exists, where tasks live, and how to use them.

## Steps

1. **Locate `CLAUDE.md`** at the repo root. If it doesn't exist, create a minimal one (project name as H1, one-line description placeholder, then the queue section).

2. **Verify `planning/` exists.** If it doesn't, tell the user to run `init-queue` first and stop.

3. **Insert or replace the `## Task Queue` section** with the block below. If a section with that heading already exists, replace its body; don't duplicate.

4. **Use relative paths** (e.g. `planning/tasks/in-queue/`), never absolute.

## Section template

```markdown
## Task Queue

This repo uses the **flow-control** plugin (task queue). Planning artefacts live under `planning/`:

- `planning/logs/` — session/work logs
- `planning/bug-reports/` — standalone bug reports
- `planning/project-decisions/` — architectural and product decisions
- `planning/tasks/in-queue/<category>/` — tasks ready to be picked up
- `planning/tasks/holding/<category>/` — deferred or blocked tasks
- `planning/tasks/done/<category>/` — completed tasks (archive)

Categories: `bug-resolution`, `frontend`, `backend`, `css`, `misc`.

### Conventions

- New tasks are markdown files named `YYYY-MM-DD-<slug>.md` with frontmatter: `title`, `category`, `priority` (`high|medium|low`), `created`, `status`.
- Move a task between `in-queue/`, `holding/`, and `done/` by relocating the file — don't rewrite its path into the frontmatter.
- Bucketed/merged tasks written by the curator live under `planning/tasks/in-queue/<category>/` and reference their source tasks in a `merged_from:` frontmatter list.

### Plugin commands

- `/flow-control:add-task` — file a new task
- `flow-control:init-queue` — (re)scaffold `planning/`
- `flow-control:task-curator` — categorise + prioritise the backlog and hand off to the repo's orchestration agent
```

5. **Report** that the section was added/refreshed and show the user the final block.
