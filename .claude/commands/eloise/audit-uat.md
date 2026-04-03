# /audit-uat — Cross-phase audit of all UAT items

## Instructions

1. Scan all `.planning/phases/*/VERIFICATION.md` files.

2. Collect all items that are: pending, skipped, blocked, or needs-manual-check.

3. Cross-reference against the codebase — are any flagged items now resolved?

4. Produce a prioritized list:
   ```
   ## Outstanding UAT Items
   1. [Phase N] [criterion] — [status] — [priority: high/medium/low]
   2. ...

   ## Resolved Since Last Check
   - [items that are now passing]

   ## Recommended Actions
   - [what to do about each outstanding item]
   ```

5. Ask user which items to address now.

## Token Budget
- Read only VERIFICATION.md files (small). Grep codebase only for specific checks.
