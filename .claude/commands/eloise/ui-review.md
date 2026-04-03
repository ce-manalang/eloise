# /ui-review — Visual audit of implemented frontend code

## Instructions

1. Parse phase number. Read PLAN.md and UI-SPEC.md (if exists).

2. Read the implemented UI components/pages.

3. Audit across 6 pillars:
   - **Layout** — spacing, alignment, responsive behavior
   - **Typography** — hierarchy, readability, consistency
   - **Color** — contrast, palette consistency, dark mode
   - **Interaction** — hover states, transitions, feedback
   - **Accessibility** — semantic HTML, ARIA, keyboard nav, focus management
   - **Performance** — bundle size concerns, lazy loading, image optimization

4. Grade each pillar (1-4) and provide specific file:line references for issues.

5. Write `.planning/phases/{N}/UI-REVIEW.md` with findings.

6. Commit.

## Token Budget
- Read only the UI files built in this phase.
