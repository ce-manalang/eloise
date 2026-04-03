# /ship — Create PR and prepare for merge

## Instructions

1. Read `.planning/STATE.md` — confirm phase is complete or verified.

2. **Pre-ship checks:**
   - [ ] All tests pass
   - [ ] No uncommitted changes
   - [ ] No debug statements in changed files (console.log, debugger, etc.)
   - [ ] Environment variables documented if new ones added
   - [ ] VERIFICATION.md exists and shows pass (if /verify-work was run)

3. If any checks fail, fix or flag to user.

4. **Create PR:**
   - Push current branch
   - Generate PR title from phase name
   - Generate PR body from PLAN.md goal + SUMMARY.md
   - Create PR via `gh pr create`

5. Update STATE.md status → `shipped`.

6. Tell the user the PR URL.

## Token Budget
- Only check files changed in this phase.
- PR body: under 200 words.
