---
name: animus-environment-operations
description: Operate Animus remote execution environments and ephemeral nodes, including routing, run leases, inspection, recovery, cleanup, and multi-repository configuration. Use for node lifecycle or environment routing work; use animus-project-history-git for ordinary local worktree inspection.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Execution environments

Audited against CLI **v0.7.0-rc.55**, workflow-runner **v0.4.74**, and Railway
environment plugin **v0.4.33**. Check the installed runtime and node image when
operating another deployment; these are source baselines, not a claim about its
live versions. This surface needs CLI 0.7+ (local and Portal).

For hosted access and Portal-specific limitations, read
[Portal remote nodes](../animus-portal-operations/references/remote-nodes.md).
For acquisition failures, crash recovery, cancellation, or cleanup, read
[node lifecycle and cleanup](references/node-lifecycle-and-cleanup.md).

## Choose the execution path

Identify which path owns the node before reasoning about its leases or teardown:

- **Whole-workflow session:** a full run selects a plugin advertising
  `environment/exec_session`; the remote node runs its own Animus and journals
  home. This branch precedes broker acquisition. A single-phase run skips it.
- **Daemon broker:** the runner receives all four `ANIMUS_ENVIRONMENT_BROKER_*`
  variables, acquires a shared node, and leaves its lifecycle to the daemon.
  Single-flight acquisition keys on the **workflow run ID**, with a subject ID
  fallback only for legacy callers.
- **Runner-owned node:** a remote run without those paths prepares its own node
  and controls cleanup, including retention required by publication.

See the [runner's path selection](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_execute.rs#L486)
and [broker registration](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-daemon-runtime/src/dispatch/process_manager.rs#L723).

## Routing and repository configuration

The pure resolver's precedence is: phase `environment:` → first matching
`environment_routing.rules` entry → workflow `environment:` → routing default →
local. Rule kind/harness predicates are ANDed; an unset predicate is a wildcard.
`local` and `worktree` mean host execution.

```yaml
workspaces:
  platform:
    repos:
      - url: https://github.com/acme/api
        name: api
        git_ref: main
        primary: true
      - url: https://github.com/acme/web
        name: web

environment_routing:
  default: local
  rules:
    - match: { kind: animus.task }   # exact match; custom kinds use the bare name
      environment: animus-environment-railway

workflows:
  - id: platform-delivery
    environment: animus-environment-railway
    workspace: platform
    phases: [checkout, implementation, test]
```

The default local config source (`animus-config-yaml` v0.1.0) silently drops
`environment`, `workspace`, `workspaces`, `environment_routing`, and
`publication`, while `config validate` still passes. Confirm them with
`animus --json workflow config get`; a missing field has no effect.
`ANIMUS_ENVIRONMENT_EXEC` does not depend on them.

These are configuration fields, not a guarantee of automatic checkout. Runner
v0.4.74 prepares bare nodes on the audited workflow paths; use checkout command
phases to clone the required repos and select their working directories. The
subject's `custom.git_repo` also supplies the target repository for token scoping
and workflow templates. `workspace`/`workspaces` declarations are parsed but
nothing consumes them.

Every workflow run resolves one environment at workflow scope, without a phase or
harness, so a phase `environment:` pin and harness-only rules have no effect on
it. Once bound, a broker
run rejects a different environment ID. Routing-rule `spec` handling also varies
by path; inspect the actual prepare spec before relying on a resource/image
override. Sources: [resolver](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-config/src/workflow_config/environment_routing.rs#L27),
[bare-node preparation](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/phase_environment.rs#L360).

`ANIMUS_ENVIRONMENT_EXEC` unset **uses configured routing**; falsy values force
local execution; another value selects an environment ID. Separately,
`ANIMUS_ENVIRONMENT_DELEGATE` opts into workspace materialization delegation.
Do not hand-set daemon broker connection variables. A resolved remote environment
with a missing plugin or failed prepare/exec fails the run; it does not silently
fall back to the host. Without a remote route, ordinary local behavior remains.

## Node management surface

Use an explicit project root for CLI operations:

```bash
animus --project-root /path/to/project environment list
animus --project-root /path/to/project environment get NODE_ID
animus --project-root /path/to/project environment reap --dry-run
animus --project-root /path/to/project environment reap --older-than-secs 3600 --dry-run
```

All verbs accept `--environment PLUGIN`. Selection uses an exact plugin name,
then falls back to the sole installed environment plugin even for an unrecognized
explicit ID; multiple unmatched candidates fail. Inspect the returned
`environment` field rather than assuming an alias identifies a separate substrate.

CLI MCP names are `animus.environment.{list,get,teardown,reap}`. They are on the
default MCP server (no `--management` needed). Node operations lack actor/tenant
partitioning, so an actor-bound `--actor-json` server omits them. Do not infer
equivalent Portal tools from these names; use live Portal discovery and its
documented management path. Source: [CLI MCP
contract](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/docs/reference/mcp-tools.md#L230).

Default reap consults journal ownership and can remove healthy leftovers, not
just dead nodes. `--all --force` bypasses that journal protection. Read the cleanup
reference before applying either a reap or `environment teardown NODE_ID`;
workflow cancellation and raw node deletion have different effects on retained
work and cleanup hooks.

Related skills: animus-workflow-authoring for YAML, animus-observability for run
evidence, animus-troubleshooting for cross-component failures, and
animus-configuration for runtime state and configuration sources.
