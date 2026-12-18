# Software Factory

A local-first, sequential software development factory that autonomously transforms a product objective into reviewed, validated changes in a Git repository.

The goal is **autonomy, not throughput**. A single worker completing a large project with minimal human intervention is valuable even when every operation is sequential. Parallel execution is deliberately out of scope.

## Design principles

- Reuse an established AI development methodology: **spec → scope → plan → implement → review**.
- Keep the orchestration deterministic and let agents perform reasoning.
- Use Markdown for specifications, issues, skills, review findings, and engineering rules.
- Use Git for source history, isolated task branches, local integration, and rollback.
- Start each phase with a fresh agent invocation; preserve context in durable artifacts.
- Prefer an ordinary local process and filesystem over infrastructure that does not solve a present problem.
- Never require GitHub PR merge permissions to run locally. Upstream changes remain subject to the repository owner's normal approval process.

## Proposed execution loop

```mermaid
flowchart TD
    S[Spec: establish objective and acceptance criteria] --> E[Evaluate integration branch]
    E -->|Remaining work| Q[Select or create next issue]
    Q --> C[Scope]
    C --> P[Plan]
    P --> I[Implement on task branch]
    I --> R[Independent review]
    R -->|Changes requested| I
    R -->|Approved| V[Deterministic validation]
    V -->|Fails| I
    V -->|Passes| M[Integrate locally]
    M --> E
    E -->|All requirements evidenced| F[Completion report]
    C -->|Blocked| H[Human intervention]
    P -->|Blocked| H
    I -->|Retry limit or blocker| H
    R -->|Retry limit or blocker| H
```

## Repository map

- [SPEC.md](SPEC.md) — product requirements, scope, and acceptance criteria for the factory.
- [ARCHITECTURE.md](ARCHITECTURE.md) — orchestration, persistence, Git workflow, and failure recovery.
- [AGENTS.md](AGENTS.md) — proposed shared baseline for agent expectations.
- [docs/issue-template.md](docs/issue-template.md) — Markdown issue record format.
- [ROADMAP.md](ROADMAP.md) — incremental milestones and experiments.

This repository is currently a design and planning foundation, not a runnable implementation. Existing Claude Code and Codex skills should be imported or referenced only after their contents and authorization have been verified.

## Non-goals

Parallel workers, distributed scheduling, a database-backed queue, a hosted Git service, automatic remote pushes or merges, and provider-specific orchestration are not required for v1.
