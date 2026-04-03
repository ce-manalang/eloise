# /eloise:help — Show all available commands

## Instructions

Display this command reference:

```
Eloise — Command Reference
═══════════════════════════

CORE WORKFLOW
  /eloise:new-project          Initialize project with context gathering
  /eloise:new-milestone        Start a new milestone cycle
  /eloise:discuss-phase N      Gather decisions before planning
  /eloise:plan-phase N         Create detailed phase plan
  /eloise:execute-phase N      Execute plan step by step
  /eloise:verify-work N        Validate via UAT
  /eloise:ship                 Create PR and ship

QUICK ACTIONS
  /eloise:fast [task]          Execute trivial task inline
  /eloise:quick [task]         Quick plan + execute
  /eloise:do [text]            Route freeform text to right command
  /eloise:next                 Auto-advance to next step

NAVIGATION
  /eloise:progress             Check status and next action
  /eloise:resume-work          Resume from previous session
  /eloise:pause-work           Save context and pause
  /eloise:manager              Interactive phase dashboard

PHASE MANAGEMENT
  /eloise:add-phase [desc]     Add phase to roadmap
  /eloise:insert-phase N [desc] Insert urgent work
  /eloise:remove-phase N       Remove future phase
  /eloise:list-phase-assumptions N  Surface assumptions
  /eloise:research-phase N     Deep research before planning
  /eloise:autonomous           Run all phases automatically

DOCUMENTATION & TESTING
  /eloise:docs-update          Generate/update docs from code
  /eloise:add-tests N          Generate tests for phase
  /eloise:verify-work N        UAT validation
  /eloise:validate-phase N     Fill validation gaps
  /eloise:secure-phase N       Security review

QUALITY
  /eloise:audit-milestone      Audit before archiving
  /eloise:audit-uat            Cross-phase UAT audit
  /eloise:complete-milestone   Archive and tag
  /eloise:plan-milestone-gaps  Create phases for audit gaps
  /eloise:milestone-summary    Generate milestone report

ORGANIZATION
  /eloise:add-todo [desc]      Capture a task
  /eloise:check-todos          List and manage todos
  /eloise:add-backlog [desc]   Park an idea
  /eloise:review-backlog       Promote or remove backlog items
  /eloise:note [text]          Quick idea capture
  /eloise:plant-seed [idea]    Future idea with trigger

UTILITIES
  /eloise:debug [issue]        Systematic debugging
  /eloise:health               Check .planning/ integrity
  /eloise:cleanup              Archive old phases
  /eloise:settings             Configure preferences
  /eloise:stats                Project statistics
  /eloise:session-report       Session summary
  /eloise:forensics            Post-mortem for failures
  /eloise:map-codebase         Analyze and document codebase

ADVANCED
  /eloise:workstreams          Manage parallel work
  /eloise:thread               Persistent context threads
  /eloise:review N             Cross-AI peer review
  /eloise:ui-phase N           UI design contract
  /eloise:ui-review N          Visual audit
  /eloise:pr-branch            Clean branch for PR
  /eloise:profile-user         Developer profile
```
