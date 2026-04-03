# /autonomous — Run all remaining phases automatically

## Instructions

1. Read `.planning/ROADMAP.md` and `.planning/STATE.md`.
2. List all remaining phases (not complete).

3. For each phase, run the full cycle inline:
   a. `/discuss-phase {N} --auto` (auto-decide grey areas)
   b. `/plan-phase {N}`
   c. `/execute-phase {N}`
   d. Brief verification: run tests, check plan completion.
   e. Move to next phase.

4. If a phase fails or hits a blocker:
   - Stop and report what happened.
   - Ask user how to proceed (fix and continue, skip, or abort).

5. After all phases complete:
   - Report summary of what was built.
   - Suggest `/complete-milestone`.

## Token Budget
- This is a long-running command. Stay in single context.
- Between phases, summarize what was done (2-3 lines) to keep context lean.
- If context gets heavy (many phases), focus on current phase only.
