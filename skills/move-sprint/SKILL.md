---
name: move-sprint
description: Move sprints across the repo's sprint board (todo, in-progress, done) with git mv, tick what shipped and add the closing Done line with date and commit or release; also sweep the board and file away sprints whose work is already done. Use for "start that sprint", "mark it done", "move finished sprints to done", "tidy the board", "close out the sprints", "what's on the board", or after shipping a release that covers board items.
---

# Move sprints across the board

Format and closing lines: [../board-setup/references/board.md](../board-setup/references/board.md).

## Start
`git mv todo/<file> in-progress/`. Starting work on a sprint without being told to also counts: move it
when you begin, not after.

## Done
1. Tick each task the work covered; note the commit SHA per task where they differ.
2. Add the closing line: `Done: <date>, <commit or release tag>`. If boxes are still open, either leave
   the file in `in-progress/` (work continues) or, if the user dropped them, strike them with a reason.
   A sprint with open, undropped boxes never goes to `done/`.
3. `git mv in-progress/<file> done/` (or straight from `todo/`).
4. Commit with the code it relates to when possible; otherwise `Sprints: <IDs> to done (<tag>)`.

## Sweep ("move finished sprints to done", "tidy the board")
For each file in `todo/` and `in-progress/`: check each open task against `git log` and the code itself.
Tick only what a commit or the code shows (note the SHA); "looks done" is reported, not ticked. Move
fully done files to `done/`, move partly done `todo/` files to `in-progress/`. One commit for the sweep.

## Back
`done/` → `in-progress/` only on the user's word; remove the closing line and add
`Reopened: <date>, <reason>`.

Report: the board as counts per folder, plus a table of what moved (ID, title, from → to, evidence).
