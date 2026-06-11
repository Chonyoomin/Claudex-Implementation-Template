# Agent Loop Artifacts

This directory is the shared communication layer between Codex, Claude Code,
and the human reviewer.

## Artifact responsibilities

- `phase-plan.md`: Codex's small, reviewable phase plan.
- `current-task.md`: snapshot of the active task.
- `current-phase.md`: active phase and approval state.
- `claude-prompt.md`: active implementation prompt written by Codex.
- `claude-summary.md`: implementation report written by Claude.
- `git-diff.patch`: captured implementation diff.
- `git-status.log`: captured repository status.
- `test-output.log`: test command output or explicit skip reason.
- `lint-output.log`: lint output or explicit skip reason.
- `typecheck-output.log`: typecheck output or explicit skip reason.
- `build-output.log`: build output or explicit skip reason.
- `codex-review.md`: evidence-based Codex review and verdict.
- `fix-prompt.md`: focused repair prompt, only for `NEEDS_FIXES`.
- `loop-state.json`: machine-readable loop state.

## Claude prompt format

```markdown
# Claude Code Task
## Phase
[phase name]
## Objective
[clear objective]
## Context
[relevant context from TASK.md, ROADMAP.md, AGENTS.md, CLAUDE.md, and repo state]
## Required work
- [specific required item]
## Files likely involved
- [path or area]
## Constraints
- Follow `CLAUDE.md`.
- Stay within the current task scope.
- Do not modify `AGENTS.md` unless explicitly instructed.
- Do not modify `CLAUDE.md` unless explicitly instructed.
- Do not rewrite unrelated files.
- Do not delete files unless explicitly instructed.
- Prefer small, testable, reversible changes.
- Do not implement future roadmap features early.
## Validation expected
- [expected command]
- [write "Not applicable" for documentation-only phases]
## Required output
After implementation, write `.agent-loop/claude-summary.md` using the required
Claude Implementation Summary format.
```

## Claude implementation summary format

```markdown
# Claude Implementation Summary
## Phase
[phase name]
## Task
[task name]
## Files changed
- [file path]: [short explanation]
## What was implemented
- [specific change]
## What was not implemented
- [known excluded item]
## Tests added or changed
- [test file or behavior added/changed]
- [write "None" if no tests were added or changed]
## Validation run
- [command run]
- [write "Not run" if validation was not run]
## Assumptions
- [assumption made]
- [write "None" if no assumptions were made]
## Risk areas
- [potential issue or untested area]
- [write "None identified" only if genuinely true]
```
