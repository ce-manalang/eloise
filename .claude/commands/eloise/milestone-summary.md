# /milestone-summary — Generate comprehensive milestone summary

## Instructions

1. Resolve milestone version (from args or STATE.md).

2. Read available artifacts:
   - ROADMAP.md, REQUIREMENTS.md, SUMMARY.md files, CONTEXT.md files
   - MILESTONE-AUDIT.md (if exists)

3. Generate `.planning/reports/MILESTONE-SUMMARY-v{version}.md`:
   ```markdown
   # Milestone Summary — v{version}
   ## Overview
   [What was built and why]
   ## Phases Completed
   - Phase N: [name] — [summary]
   ## Key Decisions
   - [decision]: [rationale]
   ## Requirements Status
   - REQ-XX: [covered/not covered]
   ## Tech Debt
   - [deferred items]
   ## Getting Started
   [How to work with what was built]
   ```

4. Commit.

## Token Budget
- Read SUMMARY.md and CONTEXT.md files (small). Keep summary under 500 words.
