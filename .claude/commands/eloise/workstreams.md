# /workstreams — Manage parallel workstreams

Subcommands: `list`, `create`, `switch`, `status`, `complete`

## Instructions

### /workstreams list
Show all branches with active `.planning/` work.

### /workstreams create [name]
1. Create a new git branch from current.
2. Note the workstream in `.planning/workstreams.md`.

### /workstreams switch [name]
1. Commit current work as WIP.
2. Checkout the target branch.
3. Read STATE.md from that branch.

### /workstreams status
Show progress on each workstream (phase/step from each branch's STATE.md).

### /workstreams complete [name]
1. Merge workstream branch into main development branch.
2. Remove from workstreams.md.

## Token Budget
- Use git commands. Read only STATE.md per branch when checking status.
