# /research-phase — Research how to implement a phase

Usually called automatically by /plan-phase. Run standalone when you need deeper research.

## Instructions

1. Parse phase number. Read ROADMAP.md for phase description.

2. Read `.planning/REQUIREMENTS.md` for relevant requirements.

3. **Explore the codebase:**
   - Glob for directory structure and relevant files
   - Grep for patterns related to the phase (existing implementations, utilities, similar features)
   - Read key files (up to 15)

4. **Research external concerns** (if needed):
   - Check package.json/go.mod for existing dependencies that might help
   - Note any library APIs you'd need

5. Create `.planning/phases/{N}/RESEARCH.md`:
   ```markdown
   # Research — Phase {N}: [name]
   ## Existing Code
   - [what exists that's relevant]
   ## Patterns to Follow
   - [conventions found in codebase]
   ## Technical Approach
   - [recommended approach and why]
   ## Risks
   - [potential issues]
   ```

6. Commit.

## Token Budget
- Maximum 15 file reads.
- RESEARCH.md under 400 words.
