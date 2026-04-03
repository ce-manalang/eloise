# /progress — Check project progress and route to next action

## Instructions

1. Read `.planning/STATE.md` and `.planning/ROADMAP.md`.

2. Display:
   ```
   Milestone: v{X.Y}
   Phase {N}/{total}: [name] — [status]
   Step: {N}/{total}
   ```

3. Summarize recent work (read latest SUMMARY.md files if they exist).

4. Suggest next action:
   - Phase not discussed → "Run /discuss-phase {N}"
   - Phase not planned → "Run /plan-phase {N}"
   - Phase planned → "Run /execute-phase {N}"
   - Phase complete → "Run /verify-work {N}"
   - Phase verified → "Run /ship or move to next phase"

## Token Budget
- Read only STATE.md and ROADMAP.md. Only read SUMMARY.md files if they exist.
