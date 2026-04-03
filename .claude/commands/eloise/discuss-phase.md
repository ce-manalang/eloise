# /discuss-phase — Gather context and decisions before planning

Use `--auto` to skip interactive questions.

## Instructions

1. Parse phase number from arguments. Read ROADMAP.md to get phase description.

2. Read prior context:
   - `.planning/PROJECT.md` — vision and constraints
   - `.planning/REQUIREMENTS.md` — what's required
   - Previous phase CONTEXT.md files (if they exist) — past decisions

3. **Scout the codebase** for the phase's domain:
   - Grep/Glob for files related to the phase topic
   - Read key files to understand existing patterns
   - Note reusable code, conventions, and potential conflicts

4. **Identify grey areas** — things the plan would have to guess about:
   - Technical approach choices
   - UI/UX decisions
   - Data model questions
   - Integration points
   - Scope boundaries

5. If `--auto`: make reasonable decisions for each grey area and document them.
   Otherwise: present grey areas one at a time, ask the user to decide.

6. Create `.planning/phases/{N}/CONTEXT.md`:
   ```markdown
   # Context — Phase {N}: [name]
   ## Decisions
   - [decision]: [choice made] — [why]
   ## Codebase Notes
   - [what exists that's relevant]
   ## Constraints
   - [anything that limits the approach]
   ```

7. Commit CONTEXT.md.

## Token Budget
- Scout: read up to 8 files.
- Maximum 5 grey areas to discuss.
- CONTEXT.md under 300 words.
