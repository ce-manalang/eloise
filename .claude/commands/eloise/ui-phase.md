# /ui-phase — Generate UI design contract before implementation

## Instructions

1. Parse phase number. Read PLAN.md and CONTEXT.md for the phase.

2. Read REQUIREMENTS.md for UI-related requirements.

3. **Explore existing UI:**
   - Glob for component files, styles, layouts
   - Read 2-3 existing components to understand patterns (styling approach, component structure)

4. Create `.planning/phases/{N}/UI-SPEC.md`:
   ```markdown
   # UI Spec — Phase {N}: [name]
   ## Components
   - [ComponentName]: [purpose, props, behavior]
   ## Layout
   - [page/screen structure description]
   ## Interactions
   - [user actions and expected responses]
   ## Design Tokens
   - [colors, spacing, typography to use — from existing system]
   ## Accessibility
   - [a11y requirements]
   ```

5. Commit.

## Token Budget
- Read up to 5 existing UI files for pattern reference.
- UI-SPEC.md under 400 words.
