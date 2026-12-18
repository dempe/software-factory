# Local skill integration

The factory consumes an existing local Claude Code configuration as its canonical skill source. It does not require Nix, Home Manager, or a particular development environment. Configure a local source directory containing CLAUDE.md, settings.json and skills/<name>/SKILL.md. An existing Home Manager checkout's files/.claude directory is suitable. Do not vendor private instructions into this public repository.

## Runtime contract

Snapshot the selected skill files, general instructions and reviewed settings into the private run directory at initialization; record their hashes. Resolve symlinks when reading, never modify the originals. Supply the snapshot through the engine adapter and explicitly invoke the selected skill with its arguments. Use a fresh session for every phase. Do not blindly inherit interactive permissions, plugins, nested agent commands or unrestricted filesystem access. Keep model and effort configurable; the local Claude settings are defaults, not a security boundary. Exclude credentials and unrelated editor, shell and OS configuration.

## Existing pipeline

| Stage | Skill | Input/output |
|---|---|---|
| Objective | human or evaluator | .agents/plans/<slug>/00-problem.md or resources |
| Scope | dscope | 01-scope.md with FR/NFR, risks and assumptions |
| Plan | dplan | 02-implementation.md with phases, T IDs, dependencies and checkboxes |
| Plan gate | dcheckplan | coverage and dependency verdict; capture transcript |
| Implement | dexecute (adapted) | one task, red/green evidence and candidate changes |
| Task review | dcheckchange (adapted) | task-checks/task-<id>-<n>.md |
| Verify | dcheckimpl | 04-verification.md with per-requirement evidence |
| Archive | dcompleteplan | completed-plans, only after final gates pass |

Use the plan task list as the canonical task backlog within a plan; Markdown issues remain useful for higher-level gaps or follow-up plans, not duplicated task status. Keep the plan directory available in each task checkout, with a private durable copy managed by the orchestrator. Preserve immutable scope and plan text; only the orchestrator updates completion checkboxes after review, validation and local integration. Reconcile interrupted transitions using Git SHAs and recorded intent.

## Required adaptations for unattended execution

- Provide slug, task ID, objective and approved constraints up front. Genuine unresolved objective questions become structured blockers; do not silently guess.
- Scope and plan currently expect collaboration and ask before overwriting. Supply explicit approved inputs and use versioned attempts rather than overwrite prompts. A rejected plan may be revised without changing scope; scope changes require explicit approval.
- The single-task implementation skill currently launches a nested OpenCode reviewer and retries until PASS. Replace that behavior in a factory-specific runtime overlay with an orchestrator-owned review loop and bounded retries. Do not invoke dexecuteplan in the normal factory path, since it bypasses per-task orchestration.
- The task review skill currently examines unstaged changes. Adapt it to inspect the exact candidate commit relative to its recorded base (including newly added files), and bind verdict to both SHAs. The reviewer must not edit code.
- Capture transient plan-check output and normalize verdicts; fail closed on missing or malformed evidence. Persist each verification attempt without interactive overwrite prompts.
- Archive only after all requirements are evidenced and deterministic checks pass. The clear skill is not a pipeline phase.
- Resolve policy conflicts explicitly: the factory controls transitions, commits/integration and retry limits; source skills supply engineering methodology. No nested agent execution or remote push.

## Engineering baseline

Use red/green TDD for testable behavior, atomic working commits, capitalized imperative commit subjects under 60 characters, optional concise rationale bodies wrapped at 72 characters, and no generated attribution. Keep scope/plan documents current-state, substantiate findings with observed evidence, prefer existing libraries and avoid unnecessary scaffolding. Go is the preferred default for the factory CLI; project-specific toolchains remain external. No mandatory Nix or direnv dependency.

The source configuration is private and remains unchanged. This document is an integration design, not an implemented loader or tested agent adapter.

Do not write code comments (including documentation comments and TODOs). Express intent through code and tests; preserve non-obvious rationale in commit messages, documentation or decision records, or omit it. Do not remove existing comments as unrelated cleanup; report conflicts with mandatory directives or notices.
