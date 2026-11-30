---
name: sprint-loop
description: Work the repo's sprint board autonomously - finish the current sprint, ship it, check for new sprints (pulling from the repo's own import source if it has one), start the next, and stop with a short success wrap-up when nothing is left. Use for "loop the sprints", "work through the sprints", "keep going until the board is empty", "autonomous sprint mode", "start on them", or when the repo's CLAUDE.md says sprints run in a loop.
---

# Sprint loop

Runs the board from [../board-setup/references/board.md](../board-setup/references/board.md) without stopping to
ask between sprints. The user may keep adding sprints while it runs; the loop picks them up.

## Start it as the harness loop

Where the agent has a native loop (Claude Code: the `loop` skill, the same as the user typing `/loop`), run this skill
*inside* it, so the loop keeps waking up for CI, new sprints and releases instead of relying on one long turn. Invoke the
`loop` skill with no interval (dynamic pacing) and this prompt, adjusted to the repo:

```
Work the sprint board in project-management/ with flow-control:sprint-loop. Each wake-up: top up new sprints (the
repo's import step, if any), finish what is in in-progress/, then the oldest todo/; commit and push each sprint; release
(CI green, release / deploy per CLAUDE.md) only when the batch is worth it or the board is empty, then file the
batch in done/. Park questions on the task as (waiting: ...).
While CI or a release is running, arm a monitor for it and wait. Stop the loop, with the one-table wrap-up and a
push notification, when a top-up finds nothing new and only waiting items are left.
```

The board on disk (sprint files, ledger, tags) is the loop's memory: every wake-up, and every one after a context
compaction, rebuilds its state from the files rather than from the conversation. Without a native loop, run the
rounds below in one session.

## Each round

1. **Top up.** If the repo has an import step for sprints (a skill or script named in its `CLAUDE.md` or
   `project-management/README.md`, e.g. pulling dictated notes), run it now. File what arrives with `add-sprint`,
   folding continuations into open sprints (`update-sprint` / `merge-sprints`).
2. **Pick.** Finish anything in `in-progress/` first, then the oldest file in `todo/`. A file in `in-progress/` with every
   box ticked is committed and waiting for the next release: skip it. Batch several small sprints
   that touch the same area into one round when it saves a release; say which.
3. **Work it.** `move-sprint` start, do the tasks, tick each one as the code lands. A task that needs the user's
   decision (money, deleting data, something public, a genuinely ambiguous ask) is not a reason to stop the loop:
   leave it unticked with `(waiting: <question>)` and carry on with the rest.
4. **Commit, don't release yet.** Commit and push each sprint as it lands, ticking its tasks, and move it on. Do not
   stop to wait for CI or cut a release per sprint: small sprints go out together.
5. **Release by judgement.** Cut a release (wait for CI, fix failures, release / deploy the way the repo ships) when one
   of these is true, and say which in one line:
   - the board is empty (or only waiting items are left): always release before stopping;
   - the unreleased work adds up to a significant round (a new screen or module, several visible changes, a server
     change the app depends on);
   - something the user is actively waiting to try, or a fix for a bug they hit, is in the batch.
   No fixed count. Then `move-sprint` done on every sprint in the batch with the release tag.
6. **Loop.** Back to 1. Mention the sprint you just finished in one line; no full report per round.

## Stop

Stop when a round finds nothing in `todo/` and nothing workable in `in-progress/` (only waiting items), after one
last top-up. If deferred items exist, end the wrap-up by offering `promote-deferred` (don't promote unasked). Also stop on a blocker that stops all work (CI broken in a way you cannot fix, credentials missing,
the user says stop) and say what it is.

## Wrap-up (once, at the end)

```
Sprint loop done: <n> sprints shipped in <releases>.
| Sprint | Title | Shipped in |
Waiting on you: <ID>: <question>   (one line each, or "nothing")
Board: todo 0 · in progress <n> · done <n>
```

Keep it to that. The per-sprint detail lives in the sprint files.
