# /add-todo — Capture a task or idea as a todo

## Instructions

1. Parse description from arguments (or ask if not provided).
2. Infer area from context (e.g., file paths mentioned, current phase).
3. Check `.planning/todos/` for duplicates.
4. Create `.planning/todos/{slug}.md`:
   ```markdown
   ---
   status: pending
   area: [inferred area]
   created: [date]
   ---
   # [description]
   [Additional context if provided]
   ```
5. Commit.

## Token Budget
- No file reads unless checking for duplicates.
