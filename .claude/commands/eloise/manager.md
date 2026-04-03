# /manager — Interactive command center for managing phases

## Instructions

1. Read ROADMAP.md and STATE.md.

2. Display dashboard:
   ```
   v{X.Y} Dashboard
   ─────────────────
   Phase 1: [name]     ✅ complete
   Phase 2: [name]     ✅ complete
   Phase 3: [name]     🔨 in progress (step 3/7)
   Phase 4: [name]     📋 planned
   Phase 5: [name]     ⬜ not started
   ```

3. Recommend next action based on current state.

4. Ask user what to do:
   - Work on recommended action
   - Pick a different phase
   - Run /stats
   - Exit

5. Execute chosen action inline.

## Token Budget
- Read only ROADMAP.md and STATE.md for dashboard.
- Load phase details only when user picks a specific phase.
