# /health — Diagnose planning directory health

Use `--repair` to fix issues automatically.

## Instructions

1. Check `.planning/` directory integrity:
   - STATE.md exists and has valid fields?
   - ROADMAP.md exists?
   - REQUIREMENTS.md exists?
   - Phase directories match ROADMAP.md entries?
   - Any orphaned plans (phase dir exists but not in roadmap)?
   - config.json valid?

2. Report findings:
   ```
   Health Check:
   [ok] STATE.md — valid
   [!!] Phase 3 directory missing
   [ok] ROADMAP.md — 5 phases listed
   ...
   ```

3. If `--repair`: fix identified issues (create missing dirs, update references).

## Token Budget
- Use Glob to check existence. Read only files that need validation.
