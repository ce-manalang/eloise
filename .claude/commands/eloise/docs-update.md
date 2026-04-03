# /docs-update — Generate or update docs from real code

Use `--force` to regenerate all docs. Use `--verify-only` to check accuracy.

## Core Rule
Explore first, write second, verify third. Every claim must come from code you've read.

## Instructions

### Phase 1: Explore
1. Read package.json/go.mod for project type and dependencies.
2. Glob for directory structure (src/, lib/, api/, routes/, components/).
3. Read entry points, route definitions, config files.
4. Note: setup steps, key features, API endpoints, config options, env vars.

### Phase 2: Determine Scope
5. Check which docs exist and what needs updating:
   - **README.md** — always
   - **CHANGELOG.md** — if recent changes
   - **API docs** — if API endpoints exist
   - **ARCHITECTURE.md** — if project is complex enough
   - **GETTING-STARTED.md** — if setup is non-trivial

6. For existing docs: read them, update only changed/missing sections.
   For new docs: write from what you explored.

### Phase 3: Write
7. For each doc, write content based only on what you found in Phase 1.
   If unsure about something, skip it or mark `<!-- TODO: verify -->`.

### Phase 4: Verify
8. Self-check every claim:
   - File paths → Glob to confirm existence
   - Commands (npm start, etc.) → check package.json scripts
   - API endpoints → Grep route definitions
   - Env vars → Grep for actual usage
   - Dependencies → check manifest files

9. Fix any claim that doesn't match reality. Remove unverifiable claims.

10. Commit all doc changes.

## Token Budget
- Explore: up to 15 files.
- Write: README under 300 lines. Other docs under 150 lines each.
- Verify: Glob/Grep are cheap — verify all claims.
- Total: under 8K tokens.
