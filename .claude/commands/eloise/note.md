# /note — Zero-friction idea capture

Subcommands: (default: append), `list`, `promote`

## Instructions

### /note [text] (append)
1. Save timestamped note to `.planning/notes/{date}-{slug}.md`.
2. Commit.

### /note list
1. List all notes from `.planning/notes/` with dates.

### /note promote [slug]
1. Convert note to a structured todo via /add-todo.
2. Move note to `.planning/notes/promoted/`.

## Token Budget
- No file reads for append. Read only filenames for list.
