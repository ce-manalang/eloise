# /new-project — Initialize a new project with context gathering

## Instructions

1. **Ask questions** to understand the project:
   - What are you building?
   - Who is it for?
   - What's the tech stack?
   - What's the first milestone goal?
   - Any constraints or must-haves?

2. **Explore existing codebase** (if not greenfield):
   - Glob for project structure, package.json, config files
   - Read key files to understand what exists
   - Note conventions, patterns, dependencies

3. **Create `.planning/` structure:**

   `.planning/PROJECT.md`:
   ```markdown
   # [Project Name]
   ## Vision
   [One paragraph — what and why]
   ## Tech Stack
   [Languages, frameworks, infrastructure]
   ## Constraints
   [Non-negotiables, deadlines, requirements]
   ```

   `.planning/REQUIREMENTS.md`:
   ```markdown
   # Requirements — v1.0
   ## Must Have
   - REQ-01: [requirement]
   - REQ-02: [requirement]
   ## Should Have
   - REQ-XX: [requirement]
   ## Out of Scope
   - [explicitly excluded]
   ```

   `.planning/ROADMAP.md`:
   ```markdown
   # Roadmap — v1.0
   ## Phase 1: [name]
   [Goal and key deliverables]
   ## Phase 2: [name]
   ...
   ```

   `.planning/STATE.md`:
   ```markdown
   # State
   - **milestone:** v1.0
   - **current_phase:** 1
   - **status:** planned
   - **started:** [date]
   ```

   `.planning/config.json`:
   ```json
   { "version": "1.0", "milestone": "v1.0" }
   ```

4. Commit all `.planning/` files.

## Token Budget
- Questions: 5 max. Don't over-interview.
- Exploration: 10 files max.
- Keep PROJECT.md under 200 words, REQUIREMENTS.md under 300 words.
- Maximum 8 phases in roadmap. Each phase description: 1-2 sentences.
