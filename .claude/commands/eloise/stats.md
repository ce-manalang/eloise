# /stats — Display project statistics

## Instructions

1. Gather stats from `.planning/`:
   - **Phases:** total, completed, in-progress, planned
   - **Requirements:** total, covered, uncovered
   - **Timeline:** project start date, current milestone duration

2. Gather git stats:
   - Total commits in current milestone
   - Files changed
   - Lines added/removed

3. Display:
   ```
   Project: [name] — v{X.Y}
   Phases:  3/5 complete
   Reqs:    8/10 covered
   Commits: 24 | +1,203 / -456 lines
   Started: [date] ([duration] ago)
   ```

## Token Budget
- Read STATE.md, ROADMAP.md, REQUIREMENTS.md. Use `git log --stat` for git metrics.
