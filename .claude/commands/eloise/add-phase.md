# /add-phase — Add phase to end of current milestone

## Instructions

1. Read `.planning/ROADMAP.md` to find the last phase number.
2. Parse description from arguments.
3. Calculate next sequential phase number.
4. Generate slug from description (lowercase, hyphens).
5. Create `.planning/phases/{N}-{slug}/` directory.
6. Add phase to ROADMAP.md.
7. Commit.

## Token Budget
- Read only ROADMAP.md.
