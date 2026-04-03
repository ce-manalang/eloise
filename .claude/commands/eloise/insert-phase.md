# /insert-phase — Insert urgent work between existing phases

Usage: `/insert-phase {after-phase-number} {description}`

## Instructions

1. Parse arguments: phase number to insert after + description.
2. Read `.planning/ROADMAP.md`.
3. Calculate decimal phase number (e.g., 3.1 if inserting after phase 3).
4. Generate slug from description.
5. Create `.planning/phases/{N.1}-{slug}/` directory.
6. Insert into ROADMAP.md in correct position.
7. Commit.

## Token Budget
- Read only ROADMAP.md.
