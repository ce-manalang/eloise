# /forensics — Post-mortem for failed workflows

## Instructions

1. Gather evidence:
   - `git log --oneline -20` for recent history
   - `git status` for uncommitted changes
   - Read STATE.md for last known state
   - Check for incomplete phases (PLAN.md without SUMMARY.md)
   - Check for `.continue-here.md` (abandoned pauses)

2. Identify what went wrong:
   - Stuck loops? (same step attempted multiple times in git log)
   - Missing artifacts? (plan exists but no execution)
   - Crashed mid-execution? (uncommitted changes)

3. Create `.planning/forensics/report-{date}.md` with findings.

4. Recommend recovery actions.

## Token Budget
- Use git commands and Glob. Minimal file reads.
