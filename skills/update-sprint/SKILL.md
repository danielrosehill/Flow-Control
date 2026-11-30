---
name: update-sprint
description: Add to or amend an existing sprint on the repo's sprint board: append the user's new words verbatim under a dated Additions heading, add, reword, tick or drop tasks, rename it. Use for "add this to the sprint", "add to S-014", "update the sprint", "also for that sprint ...", "drop that item", "that one's done".
---

# Update a sprint

Format: [../board-setup/references/board.md](../board-setup/references/board.md).

1. **Find the sprint.** By ID, by words from its title or tasks, or "the sprint" = the single file in
   `in-progress/`, else the newest in `todo/`. If two match, name both and pick the likelier; say which.
   A sprint in `done/` is reopened only on the user's word (`move-sprint` back to `in-progress/`);
   otherwise new asks for it become a new sprint (`add-sprint`, `related:` the old ID).
2. **Edit:**
   - New asks: the verbatim text under `## Additions` → `### <today>`, and the distilled
     `- [ ]` lines appended to `## Tasks` (suffix ` (added <date>)`).
   - Corrections ("not that, this"): reword the task; keep the old wording struck through
     (`~~old~~`) only if the change matters for history.
   - Drops: strike the task and add `(dropped <date>: <reason>)`. Never delete task lines.
   - Ticks: only when the user says it's done or a commit shows it; add the SHA.
   - Never touch `## As given (verbatim)`.
3. **Commit:** `Sprints: update <ID> (<what>)`. Push per repo habit.

Report in one or two lines: which sprint, what changed.
