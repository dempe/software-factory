# Software Factory — specification draft

## Problem

AI-assisted software development still requires a human to repeatedly select work, invoke the correct skill, carry context between phases, inspect the result, request corrections, and repeat. The factory should automate these handoffs, not merely run an implementation agent repeatedly.

## Objective

Given a bounded product objective, an authorized local Git repository, an existing set of phase skills, explicit engineering rules, and a validation command, the factory should iteratively deliver a locally integrated implementation with auditable evidence and minimal intervention.

## Functional requirements

1. Accept a product objective and either a human-authored specification or an agent-generated specification that can be reviewed before execution.
2. Maintain a human-readable backlog of Markdown issues with YAML frontmatter, dependencies, acceptance criteria, and durable outcomes.
3. Evaluate the current integrated source and specification to identify gaps; create bounded issues only when evidence supports them. Avoid duplicate work.
4. Select one eligible issue at a time, in deterministic priority order; complete or block it before selecting the next. No worker parallelism.
5. Execute the existing spec, scope, plan, implement, and review skills as distinct, fresh agent invocations. Support a configurable Claude Code or Codex adapter for each phase.
6. Pass only the necessary task context, project guidance, skill and previously persisted artifacts to each invocation.
7. Create a local task branch from the recorded integration commit. Require a review of the exact candidate commit and a configured deterministic quality gate before integrating.
8. On review rejection or validation failure, retain concrete findings and retry the implementation within configured limits. A new candidate invalidates prior review approval.
9. Record decisions, artifacts, Git commit SHAs, review verdicts, validation results, retries, and completion evidence.
10. Resume after an interrupted run without dropping commits, duplicating completed work, or assuming an incomplete action succeeded.
11. Stop cleanly when the objective is demonstrably complete, a configured resource or retry limit is reached, a blocker requires human input, or available evidence is inconsistent.
12. Leave an inspectable local integration branch and final report. Any upstream submission or merge is a separate authorized human action.

## Acceptance criteria

- A synthetic or authorized small project can progress from a supplied objective to a locally integrated, tested implementation across at least three sequential issues.
- At most one agent subprocess is active per factory execution; a second factory invocation against the same run is rejected.
- Markdown issues and phase artifacts are understandable and editable without a database or proprietary UI. The orchestrator rejects malformed metadata and dependency cycles.
- A failed test or rejected review cannot cause a merge; a changed commit cannot reuse earlier approval.
- An injected interruption after candidate commit creation and after local integration can be reconciled on resume.
- Each invocation loads the assigned skill and rules, records its outputs and exits on time limit.
- The system reaches completion only when each acceptance criterion has evidence, required validation passes, and no relevant unresolved issue remains. An empty backlog alone is insufficient.
- A human can inspect the run, resolve a blocker explicitly, resume, or stop it without requiring remote GitHub write access.
- The factory does not push to remote repositories by default.

## Constraints

Use only authorized source and provider access. Run first against synthetic/personal code. Keep secrets out of prompts, logs and Git. Do not let agents alter factory rules, the controlling validation policy, or the approved product objective. Treat agent output as untrusted input. Strict TDD chronology requires additional evidence; passing tests and coverage alone do not prove that tests were written first.

## Open decisions

- Implementation language and packaging (Go, Python and TypeScript are candidates).
- Exact CLI contract, JSON schemas, supported skill installation paths and provider-specific permissions.
- Which project commands and evidence constitute a sufficient acceptance gate.
- Policy for automatic specification approval versus initial human approval.
- Resource limits, default model selections, and cost measurement.
