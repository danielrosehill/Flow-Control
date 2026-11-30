---
name: merge-sprints
description: Combine two or more sprints on the repo's sprint board into one, keeping every task and every verbatim text, de-duplicating overlapping tasks, and closing the merged-away files with a Merged into line. Use for "combine these sprints", "merge S-12 and S-14", "fold that sprint into this one", "these are the same sprint".
---

# Merge sprints

Format: [../board-setup/references/board.md](../board-setup/references/board.md).

1. **Pick the survivor:** the one the user named, else the one in `in-progress/`, else the oldest. It
   keeps its ID, filename and verbatim section; retitle it only if the old title no longer fits.
2. **Fold the others in.** For each other sprint, oldest first:
   - its verbatim text → survivor's `## Additions` → `### Merged from <ID> (<its date>)`, exactly as it was;
   - its tasks → survivor's `## Tasks` under a `### From <ID>` sub-list, keeping ticks and SHAs.
     Where a task duplicates one already there, keep one line and append `(also <ID>)`; when the two
     differ in detail, keep the more specific and note the other in brackets. Never drop a task silently.
   - add its ID to the survivor's `merged_from:`.
3. **Close the others:** closing line `Merged into: <survivor ID>, <date>`, then `git mv` to `done/`.
   Leave their bodies as they were.
4. **Status:** if any merged part was in `in-progress/`, the survivor goes there too.
5. **Commit** in one go: `Sprints: merge <IDs> into <ID>`. Push per repo habit.

Report: survivor ID and title, task count before and after, duplicates folded.
