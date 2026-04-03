# /settings — Configure workflow preferences

## Instructions

1. Read `.planning/config.json` (create with defaults if missing).

2. Present current settings and ask what to change:
   - **skip_research:** true/false (skip codebase research in /plan-phase)
   - **skip_discuss:** true/false (skip /discuss-phase, go straight to plan)
   - **auto_commit:** true/false (commit after each step automatically)
   - **max_steps:** number (max steps per plan, default 10)
   - **max_files:** number (max files to read during exploration, default 15)

3. Update config.json with new values.

4. Confirm changes.

## Token Budget
- Read only config.json.
