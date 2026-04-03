# /check-todos — List pending todos

Use `--area [area]` to filter by area.

## Instructions

1. Read all files in `.planning/todos/`.
2. Display pending todos:
   ```
   Pending:
     1. [description] — [area] — [created date]
     2. ...
   ```
3. If `--area` provided, filter by that area.
4. Ask user what to do:
   - **Work on it** → route to /quick or /fast
   - **Add to phase** → add as step to current phase plan
   - **Defer** → leave as pending
   - **Done** → mark status as complete

## Token Budget
- Read only frontmatter (first 5 lines) of each todo file for listing.
