# /plan-phase — Create detailed phase plan

Use `--skip-research` to skip codebase exploration.

## Instructions

1. Parse phase number. Read:
   - `.planning/ROADMAP.md` — phase goal
   - `.planning/phases/{N}/CONTEXT.md` — decisions (if exists, from /discuss-phase)
   - `.planning/REQUIREMENTS.md` — relevant requirements

2. **Research the codebase** (unless `--skip-research`):
   - Grep/Glob for files related to the phase
   - Read key files to understand patterns, dependencies, conventions
   - Note what exists vs. what needs creating

3. Create `.planning/phases/{N}/PLAN.md`:
   ```markdown
   # Plan — Phase {N}: [name]

   ## Goal
   [One sentence]

   ## Requirements Covered
   - REQ-XX: [how it's addressed]

   ## Codebase Context
   [What exists, what patterns to follow. 3-5 bullets.]

   ## Steps
   - [ ] Step 1: [description] — [files]
   - [ ] Step 2: [description] — [files]
   ...

   ## Tests
   - [ ] [What to test]

   ## Verification Criteria
   - [How to know this phase is done correctly]
   ```

4. **Self-check the plan:**
   - Does every step reference real files (or clearly mark new files)?
   - Do the steps cover all listed requirements?
   - Are steps in dependency order?
   - Is anything missing that would block execution?
   If issues found, fix them before saving.

5. Update STATE.md: status → `planned`, current_phase → N.

6. Commit.

## Token Budget
- Research: up to 12 files.
- Plan: under 500 words. Maximum 10 steps.
- No code snippets in the plan.
