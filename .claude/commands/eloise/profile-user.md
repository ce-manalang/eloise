# /profile-user — Generate developer behavioral profile

## Instructions

1. Ask user for consent to analyze their coding patterns.

2. Gather data:
   - `git log --author` for commit patterns (frequency, timing, message style)
   - Grep for coding patterns (error handling style, naming conventions, test patterns)
   - Read a few recent files for style preferences

3. Create `.planning/USER-PROFILE.md`:
   ```markdown
   # Developer Profile
   ## Coding Style
   - [observations]
   ## Patterns
   - [common approaches]
   ## Preferences
   - [naming, structure, error handling]
   ## Recommendations
   - [suggestions for CLAUDE.md based on findings]
   ```

4. Offer to add recommendations to CLAUDE.md.

## Token Budget
- Read up to 5 recent files. Use git/grep for patterns.
