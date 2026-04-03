# /add-tests — Generate tests for a completed phase

## Instructions

1. Parse phase number. Read:
   - `.planning/phases/{N}/PLAN.md` — what was built
   - `.planning/phases/{N}/SUMMARY.md` — what changed

2. **Explore test setup:**
   - Check test framework (package.json scripts, existing test files)
   - Read 1-2 existing tests to learn conventions (naming, patterns, assertions)

3. **Classify what needs tests:**
   - New functions/endpoints → unit tests
   - User flows → integration tests
   - UI components → component tests (if applicable)
   - Skip: trivial getters, config files, types

4. Present test plan to user for approval before writing.

5. Write tests following the project's conventions exactly.

6. Run all tests. Fix any failures.

7. Commit test files.

## Token Budget
- Read up to 5 source files + 2 existing test files.
- Write tests that are concise — no verbose descriptions.
