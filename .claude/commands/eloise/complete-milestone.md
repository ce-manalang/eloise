# /complete-milestone — Archive completed milestone

## Instructions

1. Check prerequisites:
   - All phases have SUMMARY.md?
   - MILESTONE-AUDIT.md exists? (suggest /audit-milestone if not)

2. Gather stats:
   - Phases completed, git commit range, LOC changes
   - Extract accomplishments from SUMMARY.md files

3. Archive:
   - ROADMAP.md → `.planning/milestones/v{version}-ROADMAP.md`
   - REQUIREMENTS.md → `.planning/milestones/v{version}-REQUIREMENTS.md`

4. Update PROJECT.md with milestone summary.

5. Tag: `git tag v{version}`.

6. Commit all changes.

## Token Budget
- Read SUMMARY.md files (small). Use `git log --stat` for metrics.
