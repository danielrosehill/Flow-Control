---
name: board-setup
description: Set up a folder-as-status sprint board in a repo (project-management/ with todo, in-progress and done, one markdown file per sprint, optional import ledger) and wire the sprint skills into CLAUDE.md/AGENTS.md. Use for "set up the sprint board", "set up task management here", "add the todo/in-progress/done folders", "keep track of my sprints in this repo", or when add-sprint finds no board.
---

# Set up the sprint board

A lighter alternative to `setup`'s `planning/` scaffold, for when the user hands over work as **sprints**
(a batch of asks given at once, often dictated) and wants each one kept as given and moved across a
board. Format: [references/board.md](references/board.md).

1. **Look first.** If the repo already has a board (`project-management/`, `planning/sprints/`,
   `tasks/{in-queue,done}`, a `TODO.md`), say so and stop unless the user wants this one as well.
   Don't build a parallel system and don't move existing files without a yes.
2. **Create** `project-management/{todo,in-progress,done}/` with a `.gitkeep` in each, and
   `project-management/README.md`: one paragraph on what the board is and where sprints come from
   (chat, voice notes, issues), the layout block and the closing-line list from the reference, and any
   local rule the user gives (different folder name, ID scheme, headings).
3. **Ledger** only if sprints will be imported from a source with IDs: create `ledger.tsv` with the header.
4. **Wire it in.** Add to `CLAUDE.md` (or `AGENTS.md`, whichever the repo uses; create `CLAUDE.md` if
   neither) a short section:
   ```markdown
   ## Sprints
   Sprints live in `project-management/` (folder = status; format in its README). When I give a
   sprint, file it with add-sprint; move files with `git mv` as work starts and ships.
   ```
5. **Commit** the scaffold on its own ("Sprint board: scaffold"). Push if the repo's habit is to push.

Report: the tree created and the CLAUDE.md lines added. Nothing else.
