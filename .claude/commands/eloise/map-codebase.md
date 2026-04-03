# /map-codebase — Analyze codebase and produce structured documentation

## Instructions

GSD spawns 4 parallel agents for this. We do it sequentially in one pass — cheaper, same output.

1. **Tech Stack** — Read package.json/go.mod, config files, CI configs:
   - Languages, frameworks, build tools, test tools, deployment

2. **Architecture** — Glob directory structure, read entry points:
   - Component diagram, data flow, key abstractions

3. **Quality** — Check test coverage, linting, CI:
   - Test patterns, coverage gaps, code quality tools

4. **Concerns** — Scan for tech debt, security issues, performance:
   - Hardcoded values, TODO comments, missing error handling

5. Write findings to `.planning/codebase/`:
   - `TECH-STACK.md`
   - `ARCHITECTURE.md`
   - `QUALITY.md`
   - `CONCERNS.md`

6. Commit all files.

## Token Budget
- Read up to 20 files total across all 4 areas.
- Keep each doc under 200 words.
- Use Grep for patterns (TODOs, hardcoded strings) instead of reading every file.
