# Issue format (proposed)

Each issue is a Markdown file with YAML frontmatter. Stable IDs are assigned by the orchestrator; statuses are authoritative in frontmatter, not directory names. Agents supply proposed content only. The orchestrator validates and writes transitions.

```markdown
---
id: "0001"
title: "Example bounded change"
status: pending
priority: 100
depends_on: []
attempts: 0
base_sha: null
candidate_sha: null
integrated_sha: null
---

## Objective

Describe the gap in the current integrated repository and why it matters.

## Acceptance criteria

- [ ] Specific, independently verifiable outcome.

## Constraints

List explicit boundaries, non-goals and required project rules.

## Evidence

Paths or references to approved specification, relevant files,
tests or observations that justify the issue.

## Scope and plan

Link to persisted phase artifacts.

## Review and validation

Link to candidate-specific verdicts, checks, and retry history.

## Outcome

Record the integrated SHA and criterion evidence, or a concrete blocker.
```

Proposed statuses: pending, scoping, planning, implementing, reviewing, validating, integrating, completed, blocked. Dependencies must refer to existing IDs and form an acyclic graph. Lower priority numbers sort first; ties break by issue ID. No duplicate ready work or simultaneous claims. A completed issue must have confirmed integration evidence.
