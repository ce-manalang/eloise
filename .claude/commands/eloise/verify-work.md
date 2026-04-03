# /verify-work — Validate implementation through UAT

## Instructions

1. Parse phase number. Read:
   - `.planning/phases/{N}/PLAN.md` — what was planned
   - `.planning/phases/{N}/SUMMARY.md` — what was built
   - Verification criteria from the plan

2. **Run automated checks:**
   - Run the test suite. All tests must pass.
   - Check that all plan steps are marked `[x]`.
   - Verify listed requirements are addressed.

3. **Conversational UAT** — present tests one at a time:
   - For each verification criterion, describe what to check.
   - Read the relevant code to verify it yourself.
   - Report: pass, fail, or needs-manual-check.

4. If issues found:
   - Describe the issue clearly.
   - Suggest a fix.
   - Ask user: fix now or defer?
   - If fix now: make the fix, commit, re-verify.

5. Create/update `.planning/phases/{N}/VERIFICATION.md`:
   ```markdown
   # Verification — Phase {N}
   - **date:** [date]
   - **status:** pass | fail | partial

   ## Results
   - [criterion]: pass/fail — [notes]

   ## Issues Found
   - [issue]: [status — fixed/deferred]
   ```

6. Commit.

## Token Budget
- Only read files mentioned in plan and verification criteria.
- Keep verification to the criteria listed — don't scope-creep.
