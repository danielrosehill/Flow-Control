# Sprint board format

The conventions every `*-sprint(s)` board skill reads and writes. A repo's own
`project-management/README.md` overrides anything here (folder name, headings, ID scheme); read it first.

## Layout

```
project-management/          (or the folder the repo's README names)
  README.md                  what this board is, where sprints come from, any local rules
  todo/                      queued sprints
  in-progress/               being worked
  done/                      shipped, merged away or dropped (the Done: line says which)
  ledger.tsv                 optional: only when sprints are imported from an external source with IDs
  batches.md                 optional: sprint-loop's work order (macro sprints grouped into batches), regenerated
```

**The folder is the status.** Moving a file is the status change, always with `git mv` so history follows.
There is no status field to keep in sync.

## One file per sprint

Filename: `<YYYY-MM-DD>_<ID>_<slug>.md`

- date: when the sprint was given (or recorded, for imports), so `ls` sorts oldest first
- ID: the source's ID if there is one (voice note ULID, issue number, ticket key); otherwise the next
  free `S-NNN` across all three folders (`S-001`, `S-002`, ...). An ID is never reused, even after a merge.
- slug: 3-8 lowercase words, hyphenated, cut at 60 characters

```markdown
---
id: S-014
created: 2026-11-30
title: "Pagination keeps its place; Hugging Face auto-sync"
source: chat                     # chat | voice note | issue | <URL>
related: [S-012]                 # optional: parts, follow-ups
merged_from: []                  # set by merge-sprints
split_from:                      # set by split-sprint
---

# Pagination keeps its place; Hugging Face auto-sync

## Tasks

- [ ] One concrete, checkable change per line
- [ ] Interpretations of unclear wording are marked "(interpretation)" and kept, not silently dropped

## As given (verbatim)

The user's words exactly as provided. Never edited after capture; later additions go under
`## Additions` with a date.

## Additions

### 2026-12-01
- verbatim text of the addition
```

Boards created before these skills may use other headings (e.g. `Instructions (distilled)` /
`Transcript`). Keep a board's existing headings; don't migrate files.

## Closing lines

The last line of a file in `done/` says why it is there, one of:

- `Done: 2026-11-30, <commit short SHA or release tag>` (open boxes left = say what was dropped and why)
- `Merged into: <ID>, 2026-11-30`
- `Split into: <ID>, <ID>, 2026-11-30` (only when the original kept no tasks)
- `Dropped: 2026-11-30, <reason>`

## Ledger (imports only)

`ledger.tsv`, tab-separated, header `id	created	pulled_on	disposition	detail`, disposition `imported` or
`skipped`. One row per external ID ever seen; rows are never deleted. It answers "have we pulled this
before?", nothing else.
