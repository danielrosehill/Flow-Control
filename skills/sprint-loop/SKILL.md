---
name: sprint-loop
argument-hint: "[release=auto|every|every:N|end]"
description: Work the repo's sprint board autonomously - pull in new items from the repo's import source (e.g. transcribed voice notes), group them into macro sprints and batches before working any of them, then work and ship batch by batch, and stop with a short success wrap-up when nothing is left. Takes an optional release cadence (default auto, the agent judges per project; every = a CI release per sprint; every:N; end). Use for "loop the sprints", "work through the sprints", "keep going until the board is empty", "autonomous sprint mode", "start on them", "release every sprint", or when the repo's CLAUDE.md says sprints run in a loop.
---

# Sprint loop

Runs the board from [../board-setup/references/board.md](../board-setup/references/board.md) without stopping to
ask between sprints. The user may keep adding sprints while it runs; the loop picks them up.

## Release cadence (parameter)

The loop takes one optional parameter, `release`, which sets how often a round cuts a CI release:

| Value | Meaning |
|---|---|
| `auto` (default) | The agent decides from the project, by the judgement rules in step 5. |
| `every` | Every sprint gets its own release: commit, push, wait for CI green, release, then the next sprint. |
| `every:N` | Release after every N sprints shipped (and always before stopping). |
| `end` | One release when the board is empty, nothing in between (unless a fix the user is waiting on lands). |

Resolve it once at the start, first match wins, and say the result in one line ("Release cadence: every (from your
message)"):

1. The user's invocation: an argument (`release=every`, `every`, `every:3`) or plain words ("release every sprint",
   "a CI build per sprint" = `every`; "release at the end" = `end`; "release every 3 sprints" = `every:3`).
2. The repo's standing setting: a `Sprint loop release cadence: <value>` line in `planning/policy.md` (under
   `## Release policy`), the repo's `CLAUDE.md` or `project-management/README.md`.
3. `auto`.

Under `auto`, decide from the project and say why in one line: a repo that ships by CI on tag and that the user tests
on a device (app, release-to-test policy) leans toward frequent releases; a site or library with slow or costly
releases leans toward batches. A cadence the user gave in the invocation is for this run only; write it to the repo's
policy only if they say so ("from now on").

Write the resolved value into the loop prompt below so every wake-up keeps it after a compaction.

## Start it as the harness loop

Where the agent has a native loop (Claude Code: the `loop` skill, the same as the user typing `/loop`), run this skill
*inside* it, so the loop keeps waking up for CI, new sprints and releases instead of relying on one long turn. Invoke the
`loop` skill with no interval (dynamic pacing) and this prompt, adjusted to the repo:

```
Work the sprint board in project-management/ with flow-control:sprint-loop. Each wake-up: ingest new items (the
repo's import step, if any), group todo/ into macro sprints and re-plan batches.md, finish what is in in-progress/,
then the next batch; commit and push each sprint; release
(CI green, release / deploy per CLAUDE.md) per release cadence <auto|every|every:N|end>, and always when the board
is empty, then file the batch in done/. Park questions on the task as (waiting: ...).
While CI or a release is running, arm a monitor for it and wait. Stop the loop, with the one-table wrap-up and a
push notification, when a top-up finds nothing new and only waiting items are left.
```

The board on disk (sprint files, ledger, tags) is the loop's memory: every wake-up, and every one after a context
compaction, rebuilds its state from the files rather than from the conversation. Without a native loop, run the
rounds below in one session.

## Each round

Ingest, group and batch come first, as one organising layer between intake and action: nothing is worked straight
from the intake.

1. **Ingest.** If the repo has an import step (a skill or script named in its `CLAUDE.md` or
   `project-management/README.md`), run it now and pull in *everything* new before doing anything else. The usual
   source is the user's notes store: a voice-notes service that transcribes dictated notes and exposes them over an
   API or MCP (its address and credentials live in the repo's private config or the user's own context, never in
   the sprint files or this skill). Copy each note in with `add-sprint` as its own file in `todo/`, verbatim text
   kept, and add a ledger row per note ID so nothing is pulled twice. Don't group, edit or start anything yet.
2. **Group into macro sprints.** Read every unstarted file in `todo/` (the new arrivals and what was already
   queued) and group them by subject: the same screen, module, feature or bug area. Then:
   - duplicates and continuations of one ask: `merge-sprints` into one;
   - separate asks on one area that will land together: `merge-sprints` into one macro sprint, retitled for the
     area ("Notes screen: search, sort and empty state"), every verbatim text kept;
   - a continuation of something in `in-progress/`: `update-sprint` into that sprint, not a new one;
   - a note that covers several unrelated areas: `split-sprint` first, then group the pieces;
   - a macro sprint too big for one round (several days of work, or unrelated platforms): split it back.
   Leave a lone item alone rather than force it into a group. Show the grouping once as a short table
   (`Macro sprint | Absorbed | Area`), not per round.
3. **Batch.** Order the macro sprints into batches, each one a unit of work that ends in a commit-and-push and is a
   natural release point. Order by: fixes for bugs the user hit first, then dependencies (server before the app
   that needs it), then priority, then age. Put macro sprints that touch the same area in the same batch. Write the
   plan to `project-management/batches.md` (`## Batch 1` ... with the sprint IDs in work order, plus one line on
   why); it is regenerated each time new items arrive and is the loop's work order after a compaction. Under
   cadence `every`, each macro sprint is its own batch.
   New items that arrive mid-loop are ingested and grouped the same way, then slotted into batches after the one in
   progress; never reshuffle the batch being worked.
4. **Pick.** Finish anything in `in-progress/` first, then the first sprint of the next batch in `batches.md`. A
   file in `in-progress/` with every box ticked is committed and waiting for the next release: skip it.
5. **Work it.** `move-sprint` start, do the tasks, tick each one as the code lands. A task that needs the user's
   decision (money, deleting data, something public, a genuinely ambiguous ask) is not a reason to stop the loop:
   leave it unticked with `(waiting: <question>)` and carry on with the rest.
6. **Commit.** Commit and push each sprint as it lands, ticking its tasks, and move it on. Unless the cadence is
   `every`, do not stop to wait for CI or cut a release per sprint: small sprints go out together.
7. **Release by cadence.** Cut a release (wait for CI, fix failures, release / deploy the way the repo ships):
   - `every`: after each sprint. Do not batch sprints into one round under this cadence.
   - `every:N`: once N sprints are unreleased.
   - `end`: only when the board is empty, or for a fix the user is waiting on.
   - `auto`: at the end of a batch by default, or earlier when one of these is true, and say which in one line:
     - the unreleased work adds up to a significant round (a new screen or module, several visible changes, a server
       change the app depends on);
     - something the user is actively waiting to try, or a fix for a bug they hit, is in the batch.
     No fixed count.
   Whatever the cadence, always release before stopping if anything is unreleased. Then `move-sprint` done on every sprint in the batch with the release tag.
8. **Loop.** Back to 1. Mention the sprint you just finished in one line; no full report per round.

## Stop

Stop when a round finds nothing new to ingest, nothing in `todo/` and nothing workable in `in-progress/` (only waiting items), after one
last top-up. If deferred items exist, end the wrap-up by offering `promote-deferred` (don't promote unasked). Also stop on a blocker that stops all work (CI broken in a way you cannot fix, credentials missing,
the user says stop) and say what it is.

## Wrap-up (once, at the end)

```
Sprint loop done: <n> sprints shipped in <releases> (release cadence: <value>).
| Sprint | Title | Shipped in |
Waiting on you: <ID>: <question>   (one line each, or "nothing")
Board: todo 0 · in progress <n> · done <n>
```

Keep it to that. The per-sprint detail lives in the sprint files.
