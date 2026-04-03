# /new-milestone — Start a new milestone cycle

## Instructions

1. Read `.planning/PROJECT.md` and `.planning/ROADMAP.md` to understand current state.

2. Ask the user:
   - What's the goal for this milestone?
   - Any new requirements or changes?

3. Archive current milestone:
   - Move ROADMAP.md → `.planning/milestones/v{old}-ROADMAP.md`
   - Move REQUIREMENTS.md → `.planning/milestones/v{old}-REQUIREMENTS.md`

4. Create new REQUIREMENTS.md and ROADMAP.md for the new version.
   - Continue phase numbering from where the previous milestone left off.

5. Update PROJECT.md with new milestone goals.

6. Update STATE.md:
   - Bump milestone version
   - Reset current_phase and status

7. Commit all changes.

## Token Budget
- Read only PROJECT.md, ROADMAP.md, and STATE.md.
- Keep new REQUIREMENTS.md under 300 words.
