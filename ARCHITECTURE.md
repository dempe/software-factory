# Architecture

## Components

A single foreground orchestrator owns scheduling and transitions. It invokes one agent at a time as a subprocess using provider adapters. Agents produce artifacts and proposed changes, not orchestration decisions. No agent can assign itself additional work, approve its own implementation, merge, modify the approved specification, or silently advance the pipeline.

- **Orchestrator:** explicit state machine, input validation, bounded retries, timeouts, and recovery.
- **Markdown issue repository:** structured frontmatter plus narrative requirements; list, read, validate, and persist operations.
- **Skill registry:** one canonical set of existing skills, installed or referenced through provider adapters.
- **Agent adapters:** invoke Claude Code or Codex non-interactively with a pinned phase/model configuration; normalize outputs, exit status, usage when available, timeout, and transcript reference.
- **Git adapter:** record base/candidate SHAs, create task branches, inspect diffs, and perform local-only integration.
- **Validation runner:** execute explicitly configured commands against the exact candidate, independently of the agent's claimed results.
- **Evaluator:** compare the current integrated commit against objective and acceptance criteria, propose new work or completion with evidence.

## Storage

Keep the factory and its controlling policy separate from the target repository. Runtime data can reside in a dedicated local run directory, outside the agent's writable target checkout.

```
software-factory/
  skills/                  # imported canonical phase skills
  rules/                   # reviewed engineering standards
  templates/
  factory.yaml             # proposed declarative configuration
  src/                     # future orchestrator and adapters
  runs/                    # runtime artifacts; ignored by default
    run-001/
      SPEC.md              # immutable approved objective snapshot
      issues/
        0001-bootstrap.md  # stable filename; status in frontmatter
        0002-feature.md
      artifacts/
        0001/
          scope.md
          plan.md
          review-01.json
          validation-01.json
      events.jsonl         # append-only transition/recovery evidence
      state.json           # small orchestrator checkpoint
      report.md
target-repo/
  # local development checkout
  # separate per-task worktree when needed
```

The Markdown issue is the authoritative task definition and state record; the checkpoint records the current action intent and commit identifiers for reconciliation. Filenames stay stable so links survive state changes. No database, queue service or directory-move issue claiming is required: only the orchestrator mutates status and there are no competing workers. Use a single exclusive run lock to prevent accidentally starting two instances. Write records via temporary files and atomic replacement; serialize transitions and use intent records before side effects. Atomic replacement is not a multi-file transaction, so recovery must reconcile records and Git rather than assume their updates were simultaneous.

## State transitions

| Current | Event | Next |
|---|---|---|
| pending | dependencies complete; selected | scoping |
| scoping | valid scope | planning |
| planning | valid plan | implementing |
| implementing | candidate committed | reviewing |
| reviewing | changes requested | implementing |
| reviewing | approval anchored to candidate SHA | validating |
| validating | checks fail | implementing |
| validating | checks pass for reviewed SHA | integrating |
| integrating | expected candidate integrated | completed |
| any active phase | unrecoverable blocker or retry limit | blocked |

A global specification phase establishes and freezes the product objective. Per-issue scope and plan are required; a per-issue spec skill may refine details within the product objective. Evaluation follows integration; if criteria remain unmet, select existing eligible work or propose new issues. If dependencies are unsatisfiable, stop as blocked. Only the orchestrator transitions state.

## Git lifecycle

1. Start from an explicitly authorized clean local repository and record the base SHA. Create a dedicated integration branch (e.g. factory/integration).
2. For one issue, create a task branch based on the current integration SHA. A separate worktree is useful even without parallelism because it keeps the integration checkout clean.
3. Implement and commit using the approved plan and engineering rules. Preserve evidence of red/green TDD when required.
4. Review the exact candidate diff against the issue and approved specification in a fresh invocation, preferably a different engine; request corrected candidates if needed.
5. Run configured build, test, lint/typecheck and security checks as applicable in a clean candidate checkout. Fail closed on missing outputs or nonzero required checks.
6. Verify the integration ref is still at the expected base and that the reviewed SHA matches the validated SHA. A changed base/candidate invalidates approval. Fast-forward integration to the candidate only on success; avoid forced ref updates.
7. Record the integrated SHA, mark the issue completed and re-evaluate the objective. Retain task history and failure evidence.
8. Never push or open a PR automatically in v1. The integration diff can be submitted separately through authorized review.

## Provider initialization

The factory supplies the selected phase's SKILL.md and supporting resources plus general engineering rules and project-local guidance. Use provider-native discovery where appropriate (e.g. Claude Code project instructions/skills and Codex repository instructions/skills), or pass the phase's explicit instructions via the adapter. The existing user skills have not been imported into this repository; avoid incompatible assumptions about their exact contents or syntax.

Each phase runs with a fresh session and a scoped working directory. Define normalized structured results such as success, changes_requested, blocked or failed, with artifact paths and evidence. Check the CLI's installed-version documentation and machine-readable output format before implementing its adapter. Treat prompts and repository content as untrusted; avoid handing agents credentials for upstream merges, restrict unnecessary network and filesystem permissions, and store secrets in authorized credential facilities rather than in Markdown.

## Reliability and termination

- Set explicit limits on per-phase runtime, review/validation attempts, total issues, and per-run model/tool budget where measurable. Stop with a report rather than endlessly generate work.
- Persist intent before starting a side effect and completion after validating it. On restart reconcile the local branches and candidate SHAs, rerun safe read-only checks, and require intervention for ambiguous state.
- Require review verdicts to conform to a schema and reference the candidate SHA; approval is necessary but not proof of correctness.
- Evaluate acceptance criteria independently against actual repository state and tests. Record remaining gaps and why each proposed issue addresses them.
- Detect repeated findings, duplicate issue proposals and dependency cycles; blocked is a valid terminal outcome.
- Provide a human pause/stop/resume mechanism and preserve evidence of every attempted action.

## Security boundaries

Git worktrees and Markdown conventions are not security sandboxes. For an initial trusted-code proof of concept, isolate the factory control files from the target checkout and run with least privilege. For untrusted code or unattended execution, use an appropriately isolated process/container and restrict network, filesystem and credential access. Tests can also execute arbitrary code; apply the same boundary to validation. Ensure repository and AI-provider authorization, especially for employer or government work. Local orchestration does not necessarily mean local inference.
