---
name: split-sprint
description: Divide one sprint on the repo's sprint board into two or more, by area, priority or what ships first, moving tasks to new sprint files that point back to the original and quote the relevant part of its verbatim text. Use for "split this sprint", "divide the sprint", "break S-14 up", "move the Hugging Face bits into their own sprint", "this sprint is too big".
---

# Split a sprint

Format: [../board-setup/references/board.md](../board-setup/references/board.md).

1. **Decide the cut.** Use the user's (by area, platform, priority, "the X bits"). With none given,
   propose one in a line (e.g. by area, or "ship now / later") and go ahead with it.
2. **Original keeps the first part:** same ID and file; remove the moved tasks from `## Tasks` and put
   one line in their place per new sprint: `- Moved to <new ID>: <n> tasks (<date>)`. Its verbatim
   section stays whole.
3. **Each new part:** a new file with the next free ID, in the same folder as the original (or `todo/`
   when the original is in progress and the part isn't started), `split_from: <original ID>`,
   `related:` the siblings. `## As given (verbatim)` holds only the sentences of the original that the
   moved tasks come from, quoted exactly, headed `From <original ID> (<date>):`. Tasks keep their ticks
   and SHAs.
4. If the original ends up with no tasks, close it: `Split into: <IDs>, <date>`, `git mv` to `done/`.
5. **Commit** in one go: `Sprints: split <ID> into <IDs>`. Push per repo habit.

Report as a table: ID, title, task count, folder.
