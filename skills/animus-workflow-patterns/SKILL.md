---
name: animus-workflow-patterns
description: Choose and assess safe Animus workflow patterns for coding delivery, deterministic quality gates, bounded rework, event automation, approvals, publication, and external effects. Use when deciding the workflow's shape or production readiness; use animus-workflow-authoring for exact YAML fields and Portal tooling.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Animus Workflow Patterns

There is no single production scaffold. Select the smallest state machine that
matches the subject, authority boundary, side effects, and deployed runner.

Read
[the pattern catalog](../animus-workflow-authoring/references/optimal-patterns.md)
for detailed coding, event, approval, research, and recovery patterns. Read
[runtime and lifecycle](../animus-workflow-authoring/references/runtime-and-lifecycle.md)
before relying on evals, environments, publication, or crash recovery.

## Core invariants

1. One run represents one bounded fact or unit of work. A later human/external
   event normally starts an idempotent continuation run.
2. Autonomous work enters through the queue; Ready subjects do not launch
   themselves.
3. Phase IDs are globally keyed and should be namespaced by workflow/domain.
4. Deterministic facts belong in command phases. Judgment and generation
   belong in agent phases. Human authority belongs in manual/application
   approval.
5. Repository edits require `writes_files: true`. `mutates_state: true` alone
   tells the agent not to edit repository files. An agent phase with a custom ID
   and no `capabilities` block is write-capable and commits its changes, so give
   read-only phases `writes_files: false`.
6. Bound semantic loops on the rework target with
   `phases.<target>.retry.max_attempts`; `1` permits one re-entry. Do not depend on
   rich-step `max_rework_attempts` or transition `guard`, which the lifecycle does
   not consume, and never route `advance` backward: that jump is not counted.
7. Dispatch idempotency, phase crash idempotency, and downstream-effect
   idempotency are three different contracts.
8. Workflow success, task completion, publication, merge, deployment, and
   delivery are separate facts. Persist and verify the fact that matters.
9. Remote execution has an owner: whole-run session, daemon broker, or runner.
   Correlate the workflow run ID with the durable handle and provider service;
   a subject ID, missing local process, or inventory orphan flag is insufficient.

## Default design sequence

```text
preflight -> produce -> deterministic verify -> judgment/approval if needed
          -> exact-output/head gate -> effect/publication
          -> independent verification -> reconcile
```

Omit stages that add no value. Dependency install is conditional and
lockfile-safe, not universal. Prefer focused tests before expensive broad
checks. A reviewer reworks only actionable product defects; auth, capacity,
missing tools, and broken environments go to an operator.

For coding on the current portal, prefer explicit runner-owned publication with
exact-head remote verification. The default local YAML config source silently
drops `publication` and `environment`, so on a local project confirm them with
`animus --json workflow config get`; if absent, implement separate
least-privilege publish and verify phases. Never force-push or merge through
failing, pending, or stale-head checks unless an explicit human policy
authorizes that exact action.

Coding subjects need `git_repo` and `git_ref`: the runner fails a run before its
first phase without them when the workflow ref is `coding`/`coding-*` or any phase
ID starts with `code-`.

## Decision loop

This fragment assumes `billing-test` and `billing-exact-head-gate` are defined as
command phases.

```yaml
phases:
  billing-implement:
    mode: agent
    agent: implementer
    capabilities:
      writes_files: true
      requires_commit: true
    retry:
      max_attempts: 1

  billing-review:
    mode: agent
    agent: reviewer
    capabilities:
      writes_files: false

workflows:
  - id: billing-delivery
    phases:
      - billing-implement
      - billing-test
      - billing-review:
          on_verdict:
            rework:
              target: billing-implement
      - billing-exact-head-gate
```

The review phase must produce a structured decision. Routing back re-executes
the implementation, test, and review phases; the target implementation's
`max_attempts: 1` permits exactly one such remediation. The final gate must
require the current clean head/tree to match the recorded tested and reviewed
head before publication. An eval layer can add
command/LLM checks on current runners, but its in-memory rework count resets
after runner restart; keep the lifecycle bound.

## External effects

Before a write, verify current authorization and preconditions. Send a stable
downstream idempotency key, record the request correlation, and query the
external system for an independent receipt. If the outcome is unknown, stop
and reconcile; never blindly replay.

Treat approval, provider acceptance, execution, and delivery as separate
states. Prompts and tool filtering are not authorization; enforce actor,
tenant, resource, and operation scope at the server/API boundary.

## Production readiness checklist

- Effective config was re-read after write/reload.
- Active runner/plugin/provider versions support every relied-on field.
- Provider auth/capacity, tools, skills, MCP servers, secrets, and environment
  pass preflight.
- Every write-capable phase has explicit least privilege.
- Every cycle has a real durable bound and terminal escape.
- Dispatch and external effects have independent stable keys.
- Publication/effects retain recovery state until remote verification.
- The remote execution owner and exact node image/runtime are known; placement
  survives the authoring surface and a phase override is not assumed to replace
  an already acquired broker node.
- One canary has exercised the exact subject, provider, environment, and
  terminal-effect path, including observed cleanup or intentional retention.
- Monitoring uses journal state/decisions/receipts, not transcript presence.

For hosted authoring limitations, read
[Portal remote-node operations](../animus-portal-operations/references/remote-nodes.md).
For recovery and residual cleanup, use the
[node lifecycle procedure](../animus-environment-operations/references/node-lifecycle-and-cleanup.md):
restart may adopt a recorded lease, and direct infrastructure deletion is not
workflow cancellation or publication verification.
