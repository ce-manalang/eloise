# /remove-phase — Remove a future phase from roadmap

## Instructions

1. Parse phase number from arguments.
2. Read `.planning/ROADMAP.md` and `.planning/STATE.md`.
3. Verify the phase is **future and unstarted** — refuse to remove completed or in-progress phases.
4. Remove the phase directory.
5. Remove from ROADMAP.md.
6. Renumber subsequent phases if needed.
7. Commit.

## Token Budget
- Read only ROADMAP.md and STATE.md.
