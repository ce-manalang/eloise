# /thread — Manage persistent context threads for cross-session work

Subcommands: `list`, `resume [slug]`, or create (default with text)

## Instructions

### /thread [text] (create)
1. Generate slug from text.
2. Create `.planning/threads/{slug}.md`:
   ```markdown
   # Thread: [title]
   - **status:** in_progress
   - **created:** [date]

   ## Context
   [initial context from user]

   ## Updates
   ```
3. Commit.

### /thread list
Show all threads with status and last update date.

### /thread resume [slug]
1. Read the thread file for full context.
2. Set status to `in_progress`.
3. Continue the conversation with that context loaded.

## Token Budget
- Read only the selected thread file. List shows only filenames + first line.
