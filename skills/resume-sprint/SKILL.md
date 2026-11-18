---
name: resume-sprint
description: Pick up the latest sprint saved in the repo and carry on with it in a fresh session. Finds the newest open sprint file under planning/sprints/ (by date or number prefix), reads it and what it points to, works out from git and the code what is already done, marks progress in the file, and starts on the next undone phase or task. Use for "resume from sprint", "resume the sprint", "pick up the latest sprint", "continue the sprint", "start the sprint I just planned", or at the start of a session opened to run a sprint.
---

# Resume from sprint

A sprint file written by `plan-sprint` (or by hand) is meant to be run cold by a new session. This
skill finds the right one, rebuilds the state, and gets going. It works in any repo that keeps
sprint files in a `planning/sprints/` folder, with or without the rest of the `setup` scaffold.

## 1. Find the sprint

1. If the user named a sprint (slug, date, words from its title), use that one and skip the rest.
2. List candidate files: `git ls-files '*planning/sprints/*.md'` plus untracked ones
   (`git ls-files --others --exclude-standard '*planning/sprints/*.md'`). This catches nested
   folders in a monorepo (`app/planning/sprints/`). Skip `README.md` and anything under an
   `archive/` or `done/` folder.
3. Read each file's frontmatter `status` (or a `Status:` line near the top). Open = anything except
   `done`, `closed`, `abandoned`, `superseded`.
4. Of the open ones, take the **latest**: the highest filename prefix (`2026-11-18-...` dates
   sort as text; numeric prefixes such as `S-07-...` or `12-...` compare as numbers). With no
   prefix, use frontmatter `created`, then the file's first commit date.
5. Say which one in one line. Mention, without asking, any other open sprint that is still
   `in-progress` ("Also open: 2026-11-06-dataset-consolidation (in progress)"). If no sprint is
   open, say so and offer `plan-sprint`.

## 2. Rebuild the state

1. Read the sprint file in full, then the repo's agent instructions (`CLAUDE.md`/`AGENTS.md`,
   nested ones for the folders the sprint touches) and every file the sprint lists as context or
   "read first". Its decisions and scope are settled; don't reopen them.
2. Work out what is done: `git log --since=<created> --oneline` against the phases/tasks, plus the
   code itself for each "done when" line. Mark a task done only when a commit or the code shows it
   (note the commit); "probably done" is reported as "looks done, confirm?".
3. If the sprint has a handover or log section (from a previous session), its last entry is the
   resume point and wins over your own reading.

## 3. Report, briefly

```
Sprint: dataset-graph (2026-11-18, planned), goal: one dataset graph every consumer reads.
Done: none. Next: phase 1, schema and extraction.
```

One next step, chosen in the sprint's own order (phases in sequence; within a phase: blockers,
then bugs, then the listed order). If something the sprint needs is missing (a decision marked
open, a credential, a spend approval the repo's rules require), say that instead and stop there.

## 4. Go

- Set the frontmatter `status` from `planned` to `in-progress` when work starts.
- Work the phase. Follow the repo's own rules for testing, spending, releasing and pushing; the
  sprint file never overrides them.
- As each task or phase finishes, mark it in the sprint file (done, date, commit) in the same
  commit as the work, so the next session can resume from the file alone.
- Findings the sprint asked for (lists of disagreements, measurements, baselines) go into the
  sprint file where it asks for them.
- When every "done when" line holds, set `status: done`, add a closing line (date, what shipped,
  what was deferred and where it went), and say so. Leftovers go to the backlog or the next
  sprint via `capture`, not into a silent TODO.
- Stopping mid-sprint (context running out, the user leaving): add a dated **Handover** entry to
  the sprint file: state, the exact next step, traps found. Commit it.
