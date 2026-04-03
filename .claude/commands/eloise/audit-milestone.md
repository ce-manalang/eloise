# /audit-milestone — Audit milestone completion before archiving

## Instructions

1. Read `.planning/ROADMAP.md` and `.planning/REQUIREMENTS.md`.

2. For each completed phase, read its SUMMARY.md and VERIFICATION.md (if exists).

3. Check:
   - **Requirements coverage** — is every REQ-XX addressed by at least one phase?
   - **Phase completion** — does every phase have a SUMMARY.md?
   - **Integration** — do phases connect properly? (check imports, API contracts between features)
   - **Tech debt** — any deferred items from VERIFICATION.md files?

4. Create `.planning/MILESTONE-AUDIT.md`:
   ```markdown
   # Milestone Audit — v{X.Y}
   ## Requirements Coverage
   - REQ-XX: covered by Phase N / NOT COVERED
   ## Phase Status
   - Phase N: complete / incomplete
   ## Integration Gaps
   - [any cross-phase issues]
   ## Tech Debt
   - [deferred items]
   ## Verdict
   [Ready to archive / Needs work: ...]
   ```

5. Commit.

## Token Budget
- Read SUMMARY.md files (small). Skip reading source code unless integration check needs it.
