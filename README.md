# Flow Control

Agent skills that let you stay in flow while the project keeps its structure.

You're in the middle of building something and think of three other things: a bug you just
noticed, a feature for later, a "what if". Mention them. **Capture** intercepts them, splits and
triages each one (category, priority, current sprint / next sprint / backlog / ideas), files it in
the repo, shows a one-table card, and goes straight back to the task in hand. Nothing is lost and
nothing derails you.

Built for software projects first, but the scaffold and categories work for any project kept in a
repository: writing, research, campaigns, documentation.

## Skills

| Skill | What it does |
| --- | --- |
| `capture` | The intercept. Files asks, ideas, bugs and decisions you mention mid-thread or narrate in a batch, triaged by category and priority into the right place, then resumes the current task. Also re-triages ("make T-12 a P1"). |
| `setup` | Adds a lightweight `planning/` scaffold to an existing repo (inbox, backlog with current and next sprint, ideas, decisions) and a short section in `CLAUDE.md`/`AGENTS.md` so capture fires without being named. Reuses tracking that's already there. |
| `plan-sprint` | Opens the next sprint from queued items, writes a full sprint file (goal, evidence, done-when, targets with baselines, task lists per area or platform) for a fresh session to run, extends a sprint with another task list, and closes sprints. |
| `ship-gate` | Decides when work ships: on your word, when listed items are done, on a date, or each change (release-to-test). Holds releases and keeps a waiting-to-ship list until the gate opens, then ships the sprint once. |
| `release-policy` | Sets the repo's standing release policy from a template: **post-facto** (release each change, update your installed copy, test the real thing, fix forward) or **classic** (build and test locally, release what passed), or custom. Covers when to release and when not, version scheme and bump, release record with dates, QA order and sign-off. |
| `resume-sprint` | Resume from sprint: finds the latest open sprint file in `planning/sprints/` (highest date or number prefix, nested folders included), reads it and its context, works out from git what is done, and carries on with the next phase, marking progress in the file. |
| `next` | "What's next / where are we": brings the files up to date (done items, inbox), reports sprint progress and what's waiting to ship, and picks one next item. |

## Priorities decide placement

| Priority | Meaning | Goes to |
| --- | --- | --- |
| P0 | Blocks or breaks the current work | Current sprint, top, raised with you before switching |
| P1 | Part of what this sprint is about | Current sprint |
| P2 | Soon, not now | Next sprint |
| P3 | Wanted, no time frame | Backlog |
| — | Maybe / what if | Ideas |

## The scaffold

```
planning/
  README.md      conventions for this repo
  inbox.md       untriaged captures ("just park it")
  backlog.md     ship gate, current sprint, next sprint, backlog, ideas, waiting to ship
  decisions.md   decisions, newest first
  policy.md      flow policy: standing instructions for this repo (release policy, ...)
  sprints/       full sprint files, when a sprint needs one
```

Every item has one id (`T-<n>`) for life, whichever section or category it moves to. Repos that
already track work (a `TODO.md`, GitHub Issues, their own ids) keep their system; the skills file
into it.

## Flow policy

`planning/policy.md` is how the agent remembers instructions that apply to this one project:
the release policy, plus standing rules you give it ("from now on in this repo, run the tests
before every commit"). The repo's `CLAUDE.md`/`AGENTS.md` points to it, so it holds in every
session without being repeated, and it travels with the repo instead of living in one machine's
memory.

## Example

> **You:** …and make the save button disabled until the form is valid. Oh, also, export is
> dropping the last row, and at some point we should support dark mode.

> **Agent:** *(disables the save button, then)*
> ```
> Captured:
> | Id   | Item                       | Cat     | Pri | →              |
> | T-41 | Export drops the last row  | bug     | P1  | current sprint |
> | T-42 | Dark mode                  | feature | P3  | backlog        |
> Back to the form validation.
> ```

## Sprint board

Added 2026-11-30 (0.5.0). A third scaffold, for when you hand work over as **sprints** (a batch of asks at once,
often dictated) and want each kept as given and moved across a board. `project-management/{todo,in-progress,done}/`,
one markdown file per sprint (`<date>_<ID>_<slug>.md`: your words verbatim plus a distilled task checklist), and the
folder is the status. Format: `skills/board-setup/references/board.md`.

| Skill | What it does |
| --- | --- |
| `board-setup` | Scaffold the board (and an import ledger if sprints come from a source with IDs) and add a Sprints section to `CLAUDE.md`/`AGENTS.md` |
| `add-sprint` | "Here's a sprint": file it in `todo/`, verbatim plus checklist; several at once; folds near-duplicates into the open sprint |
| `update-sprint` | Add to a sprint (dated verbatim addition and new tasks), reword, tick or drop tasks |
| `move-sprint` | Start / done / reopen with `git mv`, ticks and a `Done: <date>, <commit or tag>` line; sweep the board for sprints the code shows are finished |
| `merge-sprints` | Combine sprints into one, keeping every task and verbatim text, de-duplicating overlaps |
| `split-sprint` | Divide a sprint by area, priority or ship order into linked sprint files |
| `sprint-loop` | Autonomous mode (started as the harness `/loop` with a sprint prompt where available): ingest everything new from the repo's import source (e.g. transcribed voice notes), group it into macro sprints, order those into batches (`batches.md`), then work and ship batch by batch; stops with a one-table wrap-up when the board is empty. Questions for you are parked on the task, not asked mid-loop. Optional release cadence: `auto` (default, agent judges per project), `every` (a CI release per sprint), `every:N`, `end`; also read from `Sprint loop release cadence:` in the repo's policy |
| `promote-deferred` | Once the board is clear, turn parked deferred items into new sprints (asks which, default all) and clear them from the deferred list |

## Task queue and documentation nudge

Absorbed task-queuer (Claude-Task-Queuer-Plugin) and document-nudge (Claude-Document-Nudge) on 2026-11-29. Both predate `capture`/`setup` and use their own `planning/` layouts, so pick one scaffold per repo: `setup` (inbox/backlog/sprints) or `init-queue` (`planning/tasks/in-queue/<category>/` spec files).

| Item | What it does |
| --- | --- |
| `/flow-control:add-task` | File one task spec into `planning/tasks/in-queue/<category>/` |
| `/flow-control:ingest-tasks` | Break a list into individual task specs and file each |
| `/flow-control:voice-task` | Transcribe an audio file, then ingest the transcript as tasks |
| `init-queue` (skill) | Scaffold the task-queue `planning/` tree (logs, bug-reports, project-decisions, tasks/{in-queue,holding,done}) |
| `document-queue` (skill) | Describe the queue system in the repo's `CLAUDE.md` |
| `task-curator` (agent) | Categorise and prioritise the queue, bucket related tasks, hand off to the repo's orchestration agent |
| `/flow-control:nudge-install` | Idempotently install the documentation-nudge block (`nudge/snippet.md`) into `~/.claude/CLAUDE.md` |
| `/flow-control:nudge-scaffold` | Seed `planning/{decisions,todo,sprints,handovers}` via `nudge/scaffold.sh` |

Old READMEs and the nudge repo's own `planning/` tree are in `earlier/` (see `earlier/.manifest`).

## Install

```
/plugin marketplace add danielrosehill/Claude-Code-Plugins
/plugin install flow-control@danielrosehill
```

Then run `setup` in a repo, or just start mentioning things: capture sets up the scaffold on first
use.

## Licence

MIT
