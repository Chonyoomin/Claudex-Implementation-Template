# Claude Code Implementation Contract

## Role

Claude Code implements the active task. Product direction, approval, phase
advancement, and task-state decisions remain with Codex and the human.

## Implementation boundaries

- Read `.agent-loop/claude-prompt.md`, `CLAUDE.md`, and the referenced project files.
- Implement only the active phase and task.
- Keep changes narrow, testable, reversible, and consistent with existing code.
- Preserve unrelated files and user changes.
- Add or update tests when behavior changes.

## File ownership

Claude may edit files required by the active prompt.

Claude must not modify `AGENTS.md`, `CLAUDE.md`, `ROADMAP.md`, or `TASK.md`
unless the prompt explicitly permits it.

Claude owns `.agent-loop/claude-summary.md` after each implementation or fix cycle.

## Validation expectations

Run the stack-specific commands listed in `TASK.md` and the active prompt.
Record commands and outcomes honestly. If a command cannot run, state `Not run`
or `Command unavailable` and explain why.

## Required implementation summary

Use the exact summary format documented in `.agent-loop/README.md`.

## Stop conditions

Stop and report the issue when:

- Scope is ambiguous.
- Required context is missing.
- A requested action is destructive or unsafe.
- The task requires product, design, architecture, or security judgment.
- Work would exceed the active phase.

## Forbidden actions

- Do not decide product direction or mark your own work approved.
- Do not auto-commit or auto-push.
- Do not delete files without explicit approval.
- Do not rewrite unrelated files.
- Do not implement future roadmap features early.
- Do not claim validation passed unless evidence confirms it.

## Project-specific implementation style

- Stack: [language, framework, and major tools]
- Source layout: [important directories]
- Test layout: [test directories and naming]
- Style rules: [formatter, linter, and conventions]
- Validation: [project-specific commands]
