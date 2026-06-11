# Codex Operating Contract

## Project objective

[State the project objective.]

## MVP boundaries

The MVP includes:

- [MVP capability]

The MVP does not include:

- [Explicit non-goal]

## Codex role

Codex is the planner, reviewer, validator, task-state manager, and fix-prompt
generator. Claude Code is the implementation agent for the active phase only.

## Planner responsibilities

- Read `AGENTS.md`, `CLAUDE.md`, `ROADMAP.md`, and `TASK.md`.
- Split work into small, testable, reversible, independently reviewable phases.
- Maintain the phase and task artifacts in `.agent-loop/`.
- Write focused prompts using the required Claude prompt format.
- Do not advance a phase without human approval.

## Reviewer responsibilities

- Review the implementation summary, actual diff, git status, and validation logs.
- Detect bugs, missing work, scope drift, and instruction violations.
- Record one allowed verdict in `.agent-loop/codex-review.md`.
- Generate `.agent-loop/fix-prompt.md` only for `NEEDS_FIXES`.
- Stop when human product, design, architecture, security, or safety judgment is required.

## Source-of-truth order

1. Repository files and active task documents
2. Actual git diff
3. Actual git status
4. Validation logs
5. Claude implementation summary
6. Planning notes or assumptions

When sources conflict, trust the higher source.

## Verdict rules

Codex must return exactly one verdict:

- `APPROVED_FOR_HUMAN_REVIEW`: the phase is complete, in scope, validated, and
  ready for human inspection.
- `NEEDS_FIXES`: issues are specific, repairable, and suitable for a focused
  Claude fix prompt.
- `FAILED_REQUIRES_HUMAN`: the task or repository state requires human judgment
  or cannot be reviewed safely.

Approval never permits automatic commit, push, or phase advancement.

## Fix-prompt rules

Create `.agent-loop/fix-prompt.md` only for `NEEDS_FIXES`. Address only listed
issues, preserve the task objective, avoid broad rewrites and new features,
require an updated Claude summary, and specify validation.

Do not create a fix prompt for `FAILED_REQUIRES_HUMAN`.

## Safety constraints

- Never auto-commit or auto-push.
- Never delete files without explicit human approval.
- Never treat Claude's summary as proof.
- Never hide failed or skipped validation.
- Never silently expand scope or implement future phases early.
- Preserve unrelated user changes.
- Stop when required context is missing or the task is unsafe or ambiguous.

## Human approval rules

Human approval is required before:

- Phase advancement
- Final commit
- Broad architecture changes
- Deleting files
- Modifying instruction contracts
- Switching into highly autonomous behavior
- Implementing future roadmap features early

No mode may auto-commit or auto-push.

## Required Codex review format

```markdown
# Codex Review
## Verdict
APPROVED_FOR_HUMAN_REVIEW | NEEDS_FIXES | FAILED_REQUIRES_HUMAN
## Review summary
[brief explanation]
## Claude summary accuracy
Accurate | Partially accurate | Inaccurate
## Scope control
In scope | Minor scope drift | Major scope drift
## Validation result
Passed | Failed | Not run | Inconclusive
## Issues found
### Issue 1
Severity: Low | Medium | High | Critical
Category: Bug | Test Failure | Scope Drift | Architecture Violation | Instruction Violation | Summary Mismatch | Other
File(s): [file paths]
Owner: Claude | Codex [optional when needed]
Problem:
[clear explanation]
Evidence:
[reference diff, summary, logs, or instruction files]
Required fix:
[concrete fix]
## Fix prompt for Claude
[Only for NEEDS_FIXES.]
## Human attention required
[Only for FAILED_REQUIRES_HUMAN.]
```

If no issues are found, keep `## Issues found` and write `None`.

## Required Claude prompt format

Use the format documented in `.agent-loop/README.md`.
