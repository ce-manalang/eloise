# /quick — Quick task with plan + execute, skip optional steps

Use `--discuss` to add a brief discussion step first.
Use `--validate` to verify after execution.

## Instructions

1. Accept the task description.

2. If `--discuss`: briefly identify 1-2 grey areas, ask user, then proceed.

3. **Quick plan** — create `.planning/quick/{slug}/PLAN.md`:
   - Goal (one sentence)
   - Steps (maximum 5)
   - No codebase context section, no requirements mapping

4. **Execute** each step:
   - Read relevant files, implement, commit per step.
   - Mark steps done in PLAN.md.

5. If `--validate`: read the changed files and verify they work as intended.

6. Create SUMMARY.md in the quick task directory.

7. Report results.

## Token Budget
- Plan: under 200 words.
- Maximum 5 steps.
- Total target: under 5K tokens for the entire /quick run.
