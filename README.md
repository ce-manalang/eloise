# Eloise

A token-efficient development workflow for [Claude Code](https://docs.anthropic.com/en/docs/build-with-claude/claude-code).

Same workflow as [Get Shit Done](https://github.com/gsd-build/get-shit-done). Fraction of the tokens.

## The Problem

AI-assisted development tools burn through your token limit fast. A single GSD phase can consume 120K–170K tokens by spawning multiple agents, each with a fresh 200K context window that re-reads your entire project from scratch.

If you've ever stared at "rate limit reached, please wait" mid-feature — Eloise is for you.

## How Eloise Saves Tokens

| Technique | What it means |
|---|---|
| **Single-context execution** | Everything runs in your current conversation. No subagent spawning. |
| **Lazy loading** | Files are read on-demand. Never bulk-loads directories. |
| **Token budgets** | Every command has explicit limits on file reads and output size. |
| **File-based state** | Decisions persist in `.planning/` markdown files, not in conversation memory. |

### Token comparison

| | GSD | Eloise |
|---|---|---|
| Per-phase cost | ~120K–170K tokens | ~3K–8K tokens |
| Agents spawned | 1–5 per command | 0 |
| Total file size | ~14 MB | ~220 KB |
| Commands | 59 | 52 |
| Agent definitions | 21 | 3 |

## Quick Start

### Install

Copy into any project:

```bash
cp -r path/to/eloise/.claude your-project/.claude
cp path/to/eloise/CLAUDE.md your-project/CLAUDE.md
```

### Use

Open Claude Code in your project and start with:

```
/eloise:new-project
```

Then follow the workflow:

```
/eloise:new-project → /eloise:discuss-phase → /eloise:plan-phase → /eloise:execute-phase → /eloise:verify-work → /eloise:ship
```

Or just type `/eloise:next` and it'll figure out what to do.

## Commands

### Core Workflow

| Command | Description |
|---|---|
| `/eloise:new-project` | Initialize project with context gathering |
| `/eloise:new-milestone` | Start a new milestone cycle |
| `/eloise:discuss-phase N` | Gather decisions before planning |
| `/eloise:plan-phase N` | Create detailed phase plan |
| `/eloise:execute-phase N` | Execute plan step by step |
| `/eloise:verify-work N` | Validate via UAT |
| `/eloise:ship` | Create PR and ship |

### Quick Actions

| Command | Description |
|---|---|
| `/eloise:fast [task]` | Execute trivial task inline |
| `/eloise:quick [task]` | Quick plan + execute |
| `/eloise:do [text]` | Route freeform text to right command |
| `/eloise:next` | Auto-advance to next step |

### Navigation

| Command | Description |
|---|---|
| `/eloise:progress` | Check status and next action |
| `/eloise:resume-work` | Resume from previous session |
| `/eloise:pause-work` | Save context and pause |
| `/eloise:manager` | Interactive phase dashboard |

### Phase Management

| Command | Description |
|---|---|
| `/eloise:add-phase [desc]` | Add phase to roadmap |
| `/eloise:insert-phase N [desc]` | Insert urgent work |
| `/eloise:remove-phase N` | Remove future phase |
| `/eloise:list-phase-assumptions N` | Surface assumptions |
| `/eloise:research-phase N` | Deep research before planning |
| `/eloise:autonomous` | Run all phases automatically |

### Documentation & Testing

| Command | Description |
|---|---|
| `/eloise:docs-update` | Generate/update docs from real code |
| `/eloise:add-tests N` | Generate tests for phase |
| `/eloise:validate-phase N` | Fill validation gaps |
| `/eloise:secure-phase N` | Security review |

### Quality

| Command | Description |
|---|---|
| `/eloise:audit-milestone` | Audit before archiving |
| `/eloise:audit-uat` | Cross-phase UAT audit |
| `/eloise:complete-milestone` | Archive and tag |
| `/eloise:plan-milestone-gaps` | Create phases for audit gaps |
| `/eloise:milestone-summary` | Generate milestone report |

### Organization

| Command | Description |
|---|---|
| `/eloise:add-todo [desc]` | Capture a task |
| `/eloise:check-todos` | List and manage todos |
| `/eloise:add-backlog [desc]` | Park an idea |
| `/eloise:review-backlog` | Promote or remove backlog items |
| `/eloise:note [text]` | Quick idea capture |
| `/eloise:plant-seed [idea]` | Future idea with trigger |

### Utilities

| Command | Description |
|---|---|
| `/eloise:debug [issue]` | Systematic debugging |
| `/eloise:health` | Check .planning/ integrity |
| `/eloise:cleanup` | Archive old phases |
| `/eloise:settings` | Configure preferences |
| `/eloise:stats` | Project statistics |
| `/eloise:session-report` | Session summary |
| `/eloise:forensics` | Post-mortem for failures |
| `/eloise:map-codebase` | Analyze and document codebase |

### Advanced

| Command | Description |
|---|---|
| `/eloise:workstreams` | Manage parallel work |
| `/eloise:thread` | Persistent context threads |
| `/eloise:review N` | Cross-AI peer review |
| `/eloise:ui-phase N` | UI design contract |
| `/eloise:ui-review N` | Visual audit |
| `/eloise:pr-branch` | Clean branch for PR |
| `/eloise:profile-user` | Developer profile |

## How It Works

Eloise uses Claude Code's built-in extensibility — agents, commands, and CLAUDE.md — to create a structured development workflow. All state is stored as markdown files in `.planning/`.

### vs. GSD

GSD spawns fresh 200K-token agents for planning, execution, verification, and documentation. Each agent re-reads your project context from scratch. This ensures quality but burns tokens fast.

Eloise runs everything **inline** in your current conversation. Same workflow steps, same file-based state, same verification — but without the token multiplication of agent spawning.

**The trade-off:** In very long sessions with many phases, context can degrade. If that happens, `/eloise:pause-work` and start a fresh session with `/eloise:resume-work`.

### Project structure

When you run `/eloise:new-project`, it creates:

```
your-project/
├── .planning/
│   ├── PROJECT.md          # Vision, stack, constraints
│   ├── REQUIREMENTS.md     # Scoped requirements with IDs
│   ├── ROADMAP.md          # Phase breakdown
│   ├── STATE.md            # Current progress
│   ├── config.json         # Preferences
│   └── phases/
│       ├── 1-auth/
│       │   ├── CONTEXT.md  # Decisions from /discuss-phase
│       │   ├── PLAN.md     # Steps from /plan-phase
│       │   ├── SUMMARY.md  # Results from /execute-phase
│       │   └── VERIFICATION.md  # From /verify-work
│       └── 2-api/
│           └── ...
```

## Migrating from GSD

Eloise uses the same `.planning/` structure as GSD. Your existing project state, plans, requirements, and roadmaps work as-is — no data migration needed.

### Steps

1. **Finish any in-progress GSD phase first** (or `/gsd:pause-work`).

2. **Remove GSD's command and agent files:**
   ```bash
   rm -rf your-project/.claude/commands/gsd
   rm -rf your-project/.claude/agents/gsd-*
   ```

3. **Copy Eloise in:**
   ```bash
   cp -r path/to/eloise/.claude/commands/eloise your-project/.claude/commands/
   cp -r path/to/eloise/.claude/agents/* your-project/.claude/agents/
   cp path/to/eloise/CLAUDE.md your-project/CLAUDE.md
   ```

4. **Done.** Your `.planning/` directory is untouched. Run `/eloise:progress` to pick up where you left off.

### What stays the same

- `.planning/` directory — identical structure, fully compatible
- Workflow stages — discuss → plan → execute → verify → ship
- File-based state — STATE.md, ROADMAP.md, REQUIREMENTS.md, all the same
- Git workflow — atomic commits per step, branch management

### What changes

| Before (GSD) | After (Eloise) |
|---|---|
| `/gsd:plan-phase 3` | `/eloise:plan-phase 3` |
| Spawns 1–5 agents per command | Everything runs inline |
| ~120K–170K tokens per phase | ~3K–8K tokens per phase |
| 21 agent definitions loaded | 3 lightweight agents |
| Node.js runtime required | No runtime — just markdown files |

### Command mapping

Every GSD command has an Eloise equivalent with the same name:

```
/gsd:new-project      → /eloise:new-project
/gsd:discuss-phase    → /eloise:discuss-phase
/gsd:plan-phase       → /eloise:plan-phase
/gsd:execute-phase    → /eloise:execute-phase
/gsd:verify-work      → /eloise:verify-work
/gsd:ship             → /eloise:ship
/gsd:quick            → /eloise:quick
/gsd:pause-work       → /eloise:pause-work
/gsd:resume-work      → /eloise:resume-work
/gsd:debug            → /eloise:debug
/gsd:docs-update      → /eloise:docs-update
...
```

The only GSD commands not ported are GSD-internal ones: `update`, `reapply-patches`, `join-discord`, `set-profile`, and workspace management (`new-workspace`, `list-workspaces`, `remove-workspace`).

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/build-with-claude/claude-code) CLI

## License

MIT
