# /resume-work — Resume work from a previous session

## Instructions

1. Read `.planning/STATE.md` for current position.

2. Check for handoff files:
   - `.continue-here.md` (from /pause-work)
   - `.planning/phases/{N}/PLAN.md` without SUMMARY.md (incomplete phase)

3. Display status:
   ```
   Resuming: Phase {N} — [name]
   Status: [status]
   Last step: {N} of {total}
   Next: [what to do]
   ```

4. If `.continue-here.md` exists, read it for full context.

5. Route to appropriate next action (same logic as /progress).

## Token Budget
- Read STATE.md + one handoff file. Don't load everything.
