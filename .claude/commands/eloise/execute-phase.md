# /execute-phase — Execute a phase plan step by step

Use `--step N` to start from a specific step.

## Core Rule
Read real code before changing it. Follow existing project conventions.

## Instructions

1. Parse phase number. Read:
   - `.planning/phases/{N}/PLAN.md` — what to do
   - `.planning/phases/{N}/CONTEXT.md` — decisions made (if exists)
   - `.planning/STATE.md` — current progress

2. Pick up from current step (or `--step N`). For each step:
   a. Read the files listed for that step.
   b. Implement the change, following project conventions.
   c. Run relevant tests if they exist.
   d. Mark the step done in PLAN.md (`- [x]`).
   e. Update STATE.md (`current_step`).
   f. **Commit** with a clear message describing what changed and why.

3. One-line status update per step. Move to the next.

4. If blocked or unclear, **stop and ask** — don't guess.

5. When all steps done:
   - Update STATE.md status → `complete`
   - Create `.planning/phases/{N}/SUMMARY.md`:
     ```markdown
     # Summary — Phase {N}: [name]
     - **completed:** [date]
     - **steps:** [N] of [N]
     - **files changed:** [list]
     - **notes:** [anything notable]
     ```
   - Commit SUMMARY.md.

## Token Budget
- Only read files relevant to the current step.
- Don't re-read PLAN.md between steps.
- One-line status per step, not paragraphs.
