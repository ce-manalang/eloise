# /secure-phase — Verify security for a completed phase

## Instructions

1. Parse phase number. Read PLAN.md for what was built.

2. **Identify attack surface** from the phase:
   - User input handling (forms, API params, file uploads)
   - Authentication/authorization changes
   - Data storage (SQL queries, file writes, secrets)
   - External API calls
   - File system access

3. **Check mitigations** by reading actual code:
   - Input validation/sanitization present?
   - SQL parameterized queries (not string concat)?
   - Auth checks on protected routes?
   - Secrets in env vars (not hardcoded)?
   - CORS/CSP headers configured?

4. Create/update `.planning/phases/{N}/SECURITY.md`:
   ```markdown
   # Security Review — Phase {N}
   ## Attack Surface
   - [area]: [risk level]
   ## Mitigations
   - [area]: [status — present/missing/partial]
   ## Action Items
   - [what needs fixing]
   ```

5. If critical issues found, fix them and commit.

## Token Budget
- Read only files related to the phase's attack surface. Use Grep to find patterns.
