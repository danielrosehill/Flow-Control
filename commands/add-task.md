---
description: Log a new task spec into planning/tasks/in-queue/<category>/ — prompts for title, category, priority, and body.
allowed-tools: Read, Write, Bash, Glob
---

# Add Task

File a new task into the repo's task queue.

## What to do

1. **Verify the queue exists.** Check for `planning/tasks/in-queue/` at the repo root. If missing, tell the user to run `flow-control:init-queue` first and stop.

2. **Collect inputs** from the user's message (or ask if missing):
   - **Title** — short human-readable (required)
   - **Category** — one of `bug-resolution`, `frontend`, `backend`, `css`, `misc` (default `misc` if unspecified or ambiguous)
   - **Priority** — `high`, `medium`, or `low` (default `medium`)
   - **Body / description** — free text; capture whatever the user said about the task

3. **Generate the filename**: `YYYY-MM-DD-<slug>.md` where slug is a kebab-case of the title (lowercase, alphanumerics + hyphens, max ~50 chars).

4. **Write the file** to `planning/tasks/in-queue/<category>/<filename>` with this frontmatter:

   ```markdown
   ---
   title: <title>
   category: <category>
   priority: <priority>
   created: <YYYY-MM-DD>
   status: in-queue
   ---

   <body>
   ```

5. **Report** the created path and a one-line summary. Do not modify any other files.

## Notes

- If the target category folder doesn't exist yet, create it.
- If a file with the same slug already exists for today, append a short suffix (e.g. `-2`).
- Never file a task outside `planning/tasks/in-queue/`.
