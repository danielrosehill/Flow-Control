---
name: add-sprint
description: File a sprint the user hands over ("here's a sprint", "add this to the queue", a dictated batch of changes) into the repo's sprint board as one todo file with the words kept verbatim and a checklist of concrete tasks distilled from them. Handles several sprints in one message. Use for "here's a sprint", "new sprint", "add to the queue", "queue this up", "capture this sprint", "log these for later".
---

# Add a sprint

Format and naming: [../board-setup/references/board.md](../board-setup/references/board.md). If the repo
has no board, run `board-setup` first (say so in one line, don't ask).

1. **Decide how many sprints.** One message is one sprint unless the user says otherwise ("two sprints:")
   or it plainly covers unrelated areas *and* the user asked for separate ones. When unsure, one file;
   `split-sprint` exists. A message that breaks off or says "part 2"/"continuing" belongs with the next
   message: wait, then file once.
2. **Check it isn't already there.** Grep `todo/` and `in-progress/` titles and tasks. If the new sprint
   mostly repeats or extends an open one, add to that one instead (`update-sprint`) and say which.
3. **Write** `todo/<today>_<ID>_<slug>.md`:
   - `## As given (verbatim)`: the user's text exactly, including fillers. Never tidy it.
   - `## Tasks`: one `- [ ]` per concrete change, in the user's order, each checkable on its own.
     Mark guesses "(interpretation)". Questions the user asked go in as `- [ ] Answer: ...`.
     Things the user said were already fine or fixed go in ticked, with "(confirmed by user)".
   - `related:` any open sprint it touches.
4. **Ledger:** only for imports with external IDs; append `imported` rows.
5. **Commit** the new file(s) together: `Sprints: add <ID> <title>`. Push per repo habit.

Report as a table: ID, title, task count, file. Then go back to whatever was in progress. Don't start
the sprint unless asked.
