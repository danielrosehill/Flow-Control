---
description: Voice-ingest tasks — user provides an audio file path, Claude transcribes it via an available transcription MCP, then breaks the transcript into individual tasks and files them.
allowed-tools: Read, Write, Bash, Glob
---

# Voice Task Ingest

The user provides an audio file (path or URL). Transcribe it, then run the same breakdown + filing flow as `/flow-control:ingest-tasks`.

## What to do

1. **Verify the queue exists.** Check for `planning/tasks/in-queue/` at the repo root. If missing, tell the user to run `flow-control:init-queue` first and stop.

2. **Collect the audio input.** The user's message should contain a file path (local) or URL. If not, ask for it.

3. **Transcribe.** Use whichever transcription tool is available, in this order of preference:
   - An MCP transcription tool exposed in the current session (e.g. `gemini-transcription`, `whisper`, `assemblyai` — any tool whose name clearly indicates audio transcription).
   - The `transcription-pipeline:transcribe-gemini-raw` or `transcribe-whisper-local` skill if present.
   - If none is available, tell the user which transcription MCP/skill to enable and stop.

   Pass the audio file path directly. Keep the transcript verbatim — do not summarise at this stage.

4. **Show the transcript** to the user briefly (first 40 lines or so) so they can sanity-check before you start filing tasks. If the transcript is clearly garbled, offer to retry with a different tool rather than filing nonsense.

5. **Break it down and file.** Hand the transcript through the same logic as `/flow-control:ingest-tasks`:
   - Segment into atomic tasks (one deliverable per task).
   - Infer category (`bug-resolution` / `frontend` / `backend` / `css` / `misc`) and priority (default `medium`).
   - Write each task as `planning/tasks/in-queue/<category>/YYYY-MM-DD-<slug>.md` with the standard frontmatter.
   - File sequentially, one at a time.

6. **Voice-typing caveats.** Transcripts may contain homophones, filler, and run-on phrasing. When in doubt:
   - Prefer the plausible technical spelling over the literal transcription.
   - Treat obvious filler ("um", "yeah so", "let me think") as noise — don't turn it into a task.
   - If the user said "and" between two clearly separable deliverables, split.
   - If a line is genuinely ambiguous, file it under `misc/` with the raw phrasing in the body so nothing is lost.

7. **Report** a summary: transcript length, number of tasks filed, a per-task line (title → category → priority → path), and the full transcript saved to `planning/logs/YYYY-MM-DD-voice-task-<slug>.md` so the source is preserved.

## Notes

- Never overwrite an existing transcript log — append a suffix if needed.
- Do not invoke `task-curator` automatically; let the user decide when to prioritise.
- Never file a task outside `planning/tasks/in-queue/`.
