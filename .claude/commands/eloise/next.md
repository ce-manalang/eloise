# /next — Advance to the next logical step automatically

## Instructions

1. Read `.planning/STATE.md` and `.planning/ROADMAP.md`.

2. Determine next step based on current state:
   - No project → run /new-project
   - Phase not discussed → run /discuss-phase {N}
   - Phase not planned → run /plan-phase {N}
   - Phase planned, not started → run /execute-phase {N}
   - Phase complete, not verified → run /verify-work {N}
   - Phase verified → run /ship or advance to next phase
   - All phases done → run /complete-milestone
   - Paused → run /resume-work

3. Tell the user what you're doing and proceed.

## Token Budget
- Read only STATE.md and ROADMAP.md. Route immediately.
