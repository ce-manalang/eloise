# /pause-work — Save context and pause current work

## Instructions

1. Read `.planning/STATE.md` for current phase and step.

2. Commit any uncommitted changes as WIP.

3. Create `.continue-here.md` in project root:
   ```markdown
   # Continue Here
   - **phase:** {N} — [name]
   - **step:** {N} of {total}
   - **branch:** [current git branch]
   - **next_action:** [what to do next]
   - **paused:** [date]

   ## Context
   [Key decisions, blockers, or in-progress notes — what you'd need to know to resume]
   ```

4. Update STATE.md status → `paused`.

5. Commit `.continue-here.md` and STATE.md.

## Token Budget
- Context section: under 200 words. Only save what can't be recovered from code or git.
