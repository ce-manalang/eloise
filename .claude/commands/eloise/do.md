# /eloise:do — Route freeform text to the right command

## Instructions

1. Parse the user's freeform input.

2. Match intent to a command:
   - "plan the auth phase" → /eloise:plan-phase
   - "what's next" → /eloise:next
   - "execute phase 3" → /eloise:execute-phase 3
   - "add a todo" → /eloise:add-todo
   - "how's the project going" → /eloise:progress
   - "debug the login bug" → /eloise:debug
   - "update the docs" → /eloise:docs-update
   - "ship it" → /eloise:ship
   - "take a break" → /eloise:pause-work

3. Confirm: "Running /eloise:[command]. Sound right?"

4. Execute on confirmation.

## Token Budget
- No file reads needed. Just parse and route.
