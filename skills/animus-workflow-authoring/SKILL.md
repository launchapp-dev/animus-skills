---
name: animus-workflow-authoring
description: Design, write, review, or repair Animus workflow configuration for local CLI projects or the hosted Portal, including agents, phases, routing, retries, evaluations, environments, publication, schedules, and triggers. Use when authoring the executable state machine; use animus-workflow-patterns to choose a production pattern and animus-portal-operations for hosted mutation mechanics.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Animus Workflow Authoring

Author against the effective deployment, not the schema alone. Animus is a
kernel plus independently versioned plugins; a field can parse in the CLI
while a plugin drops or ignores it. The baseline here is CLI rc.55, which
installs runner 0.4.74 and config source `animus-config-yaml` 0.1.0 by default,
plus Railway environment 0.4.33 for remote nodes.
Recheck the target deployment and node image; the parent runtime version
does not establish the runtime inside a remote node.

## Start here

1. Identify the config authority and runtime versions.
   - Local/default YAML: `.animus/workflows.yaml` plus lexical
     `.animus/workflows/*.yaml|yml` overlays, served at runtime by a
     `config_source` plugin.
   - Portal: Postgres is canonical after first boot. Read `team_config_get`;
     do not treat image YAML as the live team.
   - Inspect kernel, workflow-runner, provider, environment, queue, and config
     source health before relying on optional behavior.
   - For remote work, identify whether execution uses a whole-run remote
     session, a daemon broker lease, or a runner-owned node. Preserve placement
     and publication fields through the chosen authoring surface.
2. Model one bounded unit of work: one qualified subject, one queue lease or
   idempotent direct launch, one workflow state machine, and one independently
   verifiable terminal outcome.
3. Give every phase a single responsibility. Use command phases for
   deterministic checks/transforms, agent phases for judgment or generative
   work, and manual phases for real human authority.
4. Make permissions explicit. An agent phase with a custom ID and no
   `capabilities` block is write-capable and commits its changes, so give every
   read-only one `writes_files: false`. `writes_files: true` permits edits;
   `mutates_state: true` alone explicitly does not. Add
   `requires_commit: true` only when a commit is part of the phase contract.
5. Route structured decisions deliberately. Bound every cycle on the rework
   **target** with `phases.<target>.retry.max_attempts`; `1` permits one
   re-entry (at most two executions of that target). Do not rely on rich-step
   `max_rework_attempts` or transition `guard`, which currently parse but do
   not control lifecycle execution.
6. Separate workflow success from external success. A completed run does not
   mark its task Done, prove a push/PR/deploy, or make an ambiguous external
   side effect safe to retry.
7. Validate, inspect the compiled/effective config, reload, run a canary, and
   inspect decisions/events before enabling triggers.

## Minimal agent workflow

Use provider/model values advertised by the deployment; these are examples.

```yaml
tools_allowlist: [git, npm]   # required, even with no command phases

agents:
  implementer:
    tool: codex
    model: gpt-5.6-sol

phases:
  sample-implementation:
    mode: agent
    agent: implementer
    directive: Implement the requested change and report the verification run.
    capabilities:
      writes_files: true
      requires_commit: true

workflows:
  - id: sample-delivery
    name: Sample delivery
    phases: [sample-implementation]
```

`tools_allowlist` must be non-empty and contain every command-phase `program`.
Without it `config compile` still passes, but `config validate` reports
`valid: false` and the runner fails its phases.

Phase IDs share a global definition map. Namespace physical IDs by workflow
or domain (`billing-implement`, `billing-test`) instead of reusing generic
names across independently managed portal workflows. Exact legacy names such
as `implementation` receive compatibility defaults; never depend on those
defaults for authorization.

Some names are reserved for coding: a workflow ref of `coding` or `coding-*`,
or any phase ID starting with `code-` (including `code-review`), makes the
runner require `git_repo` and `git_ref` on the subject. Without them the run
fails before its first phase.

## Choose the relevant reference

- Read [references/runtime-and-lifecycle.md](references/runtime-and-lifecycle.md)
  for the kernel/plugin architecture, dispatch lifecycle, fences, state,
  version-dependent behavior, and failure taxonomy.
- Read [references/agents-and-phases.md](references/agents-and-phases.md) for
  agent runtime selection, phase modes, capabilities, decisions, skills,
  permission modes, retries, and enforced evaluations.
- Read [references/top-level-and-routing.md](references/top-level-and-routing.md)
  for overlays, workflows, subworkflows, `skip_if`, routing, budgets,
  environments/workspaces, and the explicit publication contract.
- Read
  [references/automation-and-integrations.md](references/automation-and-integrations.md)
  for queue idempotency, actors, schedules, triggers, MCP, tool policy, and
  external-effect design.
- Read [references/optimal-patterns.md](references/optimal-patterns.md) for
  recommended coding, event, approval, quality-gate, and reconciliation
  patterns.
- When operating the hosted service, also read
  [animus-portal-operations](../animus-portal-operations/SKILL.md); its Team
  authoring surfaces do not round-trip every kernel field. For remote
  authoring and run-to-node inspection, read its
  [remote-node reference](../animus-portal-operations/references/remote-nodes.md).

## Validation and rollout

For a local CLI source:

```bash
animus --json workflow config validate | jq -e '.data.valid == true' || exit 1
animus workflow config compile
animus --json workflow config get      # confirm no field was dropped
animus workflow definitions list
animus workflow phases list
animus plugin status
animus daemon preflight
```

The default local config source silently drops some fields, including
`environment` and `publication`; see the
[local YAML limit](references/top-level-and-routing.md#local-yaml-limit).

For a candidate canonical `WorkflowConfig` JSON or YAML document, the CLI also
supports `animus --json workflow config validate --file candidate.json` (use
`--file -` for stdin). This path does not load or mutate live configuration. It
accepts only the canonical shape (`phase_definitions`, `agent_profiles`), not
authored `agents:`/`phases:` YAML, and does not check `tools_allowlist` or
`publication`. Require `data.valid` to be `true` here too. Then inspect the
compiled/effective source: candidate validation alone does not prove placement
support or node readiness.

Use `animus workflow prompt render` where the installed CLI exposes it. A
successful parse proves shape, not runner enforcement. Treat warnings as
evidence to investigate, not as a definitive capability report: the CLI
validator and the independently released runner can disagree. Runner
0.4.74 runs phase evals on advancing outcomes despite the rc.55 warning.
Use `daemon.phase_routing.per_phase.<phase>` for model routing and verify
that the loaded mapping contains each intended phase.

Before a Portal write, check the
[placement round-trip limits](references/top-level-and-routing.md#portal-placement-authoring).
Neither targeted workflow updates nor full Studio saves preserve every
advanced field. After an authorized publication/reload, re-read
`team_config_get` and compare the complete affected source/effective state.
A metadata-only change, such as a display-name rename, can be verified without
launching a workflow. When execution behavior changes and rollout/testing is
within the user's request, verify readiness and run a bounded canary; inspect
its journaled decisions, node/runtime identity, publication/effect receipt, and
cleanup outcome. Otherwise report execution as unverified. Use the
[node lifecycle procedure](../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
when adoption, cancellation, or retained publication work is involved.
Do not enable an autonomous trigger until the canary proves the exact deployed
path.
