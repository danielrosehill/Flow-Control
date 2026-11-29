---
description: Ingest a list of tasks in one shot — break the list down into individual task specs and file each one under planning/tasks/in-queue/<category>/ sequentially.
allowed-tools: Read, Write, Bash, Glob
---

# Ingest Task List

The user provides a list of tasks (in their message, pasted, or via a file path). Break it into individual atomic tasks and file each one as a separate markdown spec.

## What to do

1. **Verify the queue exists.** Check for `planning/tasks/in-queue/` at the repo root. If missing, tell the user to run `flow-control:init-queue` first and stop.

2. **Collect the list.** The source may be:
   - Raw text in the user's message (bulleted, numbered, or prose).
   - A path to a file (`.md`, `.txt`) the user points you at — read it.
   - A transcript passed in from the `voice-task` command.

3. **Break it down.** Segment the input into atomic tasks. Rules:
   - One task = one deliverable. If an item compounds multiple deliverables ("fix login and refactor the nav and update CSS"), split it into multiple tasks.
   - Preserve the user's wording for the title; don't paraphrase aggressively.
   - Ignore meta lines ("here are my tasks:", "thanks", dates, etc.).
   - If the user's list is ambiguous on where a boundary falls, keep items joined rather than splitting arbitrarily — err on the side of the user's line breaks.

4. **For each task, infer:**
   - **Category** — apply the heuristics from the `task-curator` agent: bug-resolution / frontend / backend / css / misc. If unclear, use `misc`.
   - **Priority** — default `medium`. If the user annotated priority (`!!`, `[high]`, "urgent", "nice-to-have"), honour it.
   - **Title** — a short human-readable line (strip leading bullet markers, numbering, priority tags).
   - **Body** — any additional context the user gave about that specific task.

5. **File each task sequentially** using the same filename + frontmatter conventions as `/flow-control:add-task`:
   - `planning/tasks/in-queue/<category>/YYYY-MM-DD-<slug>.md`
   - If multiple tasks collide on the same slug today, append `-2`, `-3`, …
   - Write one file at a time and confirm success before the next — don't batch-fail.

6. **Report** a table/summary of everything filed: title → category → priority → path. Call out anything you routed to `misc` so the user can re-categorise if needed.

## Notes

- Do not invoke the `task-curator` agent automatically — the user may want to review the ingested batch first.
- Do not modify `holding/` or `done/`.
- Never file a task outside `planning/tasks/in-queue/`.
