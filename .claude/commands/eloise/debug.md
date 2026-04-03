# /debug — Systematic debugging with persistent state

## Instructions

1. Gather symptoms from user:
   - Expected behavior
   - Actual behavior
   - Error messages
   - Steps to reproduce

2. **Investigate** — read relevant code, run the failing scenario.

3. **Hypothesize** — form a theory about root cause.

4. **Test hypothesis** — add logging, check state, trace the flow.

5. **Fix** — apply the fix, run tests.

6. If the fix works, commit with a message explaining the root cause and fix.

7. If context gets long and you need to continue later, save state to `.planning/debug/{slug}.md`:
   ```markdown
   # Debug: [issue]
   - **status:** investigating | fixed
   - **symptoms:** [what's wrong]
   - **investigated:** [what you've checked]
   - **hypothesis:** [current theory]
   - **next_step:** [what to try next]
   ```

## Token Budget
- Read only files in the suspected call chain.
- Use Grep to trace function calls rather than reading entire files.
