# /review — Cross-AI peer review of phase plans

Use `--gemini`, `--codex`, `--all` to select reviewers.

## Instructions

1. Parse phase number. Read `.planning/phases/{N}/PLAN.md`.

2. Build review prompt summarizing the plan.

3. Detect available external CLIs:
   - `gemini` (Gemini CLI)
   - `codex` (OpenAI Codex CLI)
   - Other AI CLIs on PATH

4. Send plan to each selected reviewer via their CLI.

5. Collect responses.

6. Write `.planning/phases/{N}/REVIEWS.md`:
   ```markdown
   # Reviews — Phase {N}
   ## [Reviewer Name]
   [feedback]
   ## [Reviewer Name]
   [feedback]
   ```

7. Summarize key takeaways.

## Token Budget
- Only read PLAN.md. External CLI calls are outside our token budget.
