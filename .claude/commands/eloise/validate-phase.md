# /validate-phase — Audit and fill validation gaps for a completed phase

## Instructions

1. Parse phase number. Read PLAN.md and SUMMARY.md.

2. Check what validation exists:
   - Tests covering the phase's features?
   - VERIFICATION.md from /verify-work?
   - Any untested paths?

3. If gaps exist:
   - Identify specific untested behaviors
   - Write targeted tests to fill gaps
   - Run all tests

4. Create/update `.planning/phases/{N}/VALIDATION.md`:
   ```markdown
   # Validation — Phase {N}
   - **test_coverage:** [what's covered]
   - **gaps_filled:** [what was added]
   - **remaining_gaps:** [if any]
   ```

5. Commit.

## Token Budget
- Read only phase-related source and test files.
