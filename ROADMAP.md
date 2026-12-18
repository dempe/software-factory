# Roadmap

## Milestone 1 — sequential deterministic skeleton

- Define a versioned issue schema, state transitions, and file repository.
- Build single-process run locking, atomic record writes, validation and durable checkpoints.
- Implement fake agent adapters and a dry-run execution to verify handoffs and failure paths.
- Test restart reconciliation, retries and malformed/blocked issues.

## Milestone 2 — one real issue

- Implement provider adapters for the installed Claude Code / Codex CLIs.
- Import the user's actual phase skills and engineering rules; verify phase isolation and artifact contracts.
- Integrate a task branch, independent review, explicit deterministic checks and local-only fast-forward merge.
- Demonstrate rejection and remediation of a failed candidate and interruption recovery using an authorized test repository.

## Milestone 3 — autonomous project

- Add specification evaluation, issue generation, deterministic issue selection and dependency validation.
- Run several bounded issues sequentially until objective criteria are evidenced or a blocker occurs.
- Produce final report with acceptance matrix, changes, unresolved items and validation history.
- Measure human interventions, elapsed time, attempts, successful criteria, regressions, and usage/cost where available.

## Milestone 4 — reliability

- Improve permissions/isolation, secrets handling, auditability and bounded resource use.
- Exercise recovery at each side-effect boundary and deliberate negative tests.
- Document setup and reusable project configuration.

## Explicitly deferred

Parallel workers, multi-host schedulers, database-backed issue tracking, web dashboards, GitHub Actions/Gitea integrations, and automatic remote submissions. Consider only if actual requirements justify them; the project succeeds without any of these.
