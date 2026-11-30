---
name: promote-deferred
description: When the sprint board is clear, turn parked deferred items (project-management/deferred.md, "deferred" or "later" notes inside sprint files) into new sprints in todo/, one per item or grouped by area, and remove them from the deferred list. Use for "promote the deferred sprints", "what's deferred", "the board is empty, what next", "break out the deferred ones", or at the end of sprint-loop.
---

# Promote deferred items

Format: [../board-setup/references/board.md](../board-setup/references/board.md).

1. **Collect.** Read `project-management/deferred.md` (or the repo's deferred / later / parking-lot file) and any
   task in `done/` or `in-progress/` marked deferred. Each item keeps the sprint ID it came from.
2. **Show, then ask once.** List them as a numbered table (item, from, rough size) and ask which to promote, with
   "all" as the default. This is the one question; skip it if the user already said which ("promote all").
3. **Promote.** Each chosen item becomes a sprint file in `todo/` via `add-sprint`: the deferred line verbatim under
   `## As given (verbatim)` (prefixed "From deferred.md, originally <ID>:"), `related: [<origin ID>]`, tasks distilled
   from it. Group items that touch the same area into one sprint when they would ship together.
4. **Clean up.** Delete the promoted lines from the deferred file (the sprint file now holds them). Items not chosen stay.
5. **Commit** together: `Sprints: promote <n> deferred items`. Push per repo habit.

Report: the new sprint IDs and titles, and how many items are still deferred.
