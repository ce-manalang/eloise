# Eloise

A token-efficient development workflow. Same workflow as GSD. Fraction of the tokens.

## Core Principle

Always read actual code before writing plans, implementations, or docs. Never hallucinate — Grep/Glob/Read first, then act. But only read what you need for the current step.

## Workflow

```
/eloise:new-project → /eloise:discuss-phase → /eloise:plan-phase → /eloise:execute-phase → /eloise:verify-work → /eloise:ship
```

Run `/eloise:help` for the full command reference. Run `/eloise:next` to auto-advance.

## How We Save Tokens

1. **Single-context execution** — no subagent spawning. Everything runs inline.
2. **Lazy loading** — read files on-demand, never bulk-load directories.
3. **Token budgets** — every command has explicit limits on file reads and output size.
4. **File-based state** — decisions persist in `.planning/`, not conversation context.

## State

All state lives in `.planning/` as markdown files. Read on-demand — never preload.

- `.planning/PROJECT.md` — Vision, stack, constraints
- `.planning/REQUIREMENTS.md` — Scoped requirements with IDs
- `.planning/ROADMAP.md` — Phase breakdown with status
- `.planning/STATE.md` — Current position and progress
- `.planning/config.json` — Workflow preferences
- `.planning/phases/{N}/` — Per-phase plans, context, summaries

## Rules

- **No hallucination** — never describe code you haven't read.
- Keep responses concise. No trailing summaries.
- Only read files when needed. Never bulk-load.
- Follow existing project conventions. Don't invent new patterns.
- Commit after each meaningful unit of work.
- Run tests after every change that could break something.
