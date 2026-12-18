# Factory development instructions

These are initial baseline rules for developing this factory and a starting point for its eventual shared rules. The user's actual existing skills, coding conventions, commit and PR templates should be incorporated explicitly rather than assumed.

- Follow spec → scope → plan → implement → review. Execute only the assigned phase. Persist relevant decisions, findings, and blockers.
- Prioritize correctness, simplicity, explicit state, reproducibility, and autonomy; do not introduce parallelism, distributed infrastructure, or a database in v1.
- Follow TDD for behavior changes: add a failing test when practical, implement the minimum change, then refactor. Preserve red/green evidence when required; never weaken tests merely to make them pass.
- Write atomic commits with clear imperative messages. Proposed default: Conventional Commits where appropriate, subject to the user's existing standards.
- Describe changes, associated issue, scope, evidence, validation commands/results, risks, and unresolved items in review handoffs or PR descriptions.
- Do not silently expand scope, change approved acceptance criteria, or relax the quality gates that govern your work.
- Review independently against requirements, regressions, design complexity, security and test evidence. Findings must be actionable and anchored to the candidate.
- Favor explicit dependencies and simple, testable code; avoid premature abstraction. Match the target project's existing coding standards and tooling.
- Do not push, merge upstream, or bypass repository restrictions. Preserve secrets and respect approved source/provider data boundaries.
- Report blockers and stop rather than hiding failures or inventing successful test results.

Do not write code comments (including documentation comments and TODOs). Express intent through code and tests; preserve non-obvious rationale in commit messages, documentation or decision records, or omit it. Do not remove existing comments as unrelated cleanup; report conflicts with mandatory directives or notices.
