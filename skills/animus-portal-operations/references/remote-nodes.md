# Portal remote-node operations

Use this procedure for remote execution readiness, stuck runs, retained nodes,
or authorized residual cleanup. The evidence baseline is 2026-09-23: CLI
v0.7.0-rc.52, runner v0.4.74, Railway environment plugin v0.4.33, HTTP v0.2.3,
GraphQL v0.1.3, and Portal source `4e20584abb5143bf9ac0af58b6105f9de708f7ea`.
Verify the deployment rather than treating these versions as current facts.

## Establish the target and available controls

1. Read live tool schemas. Use advertised `daemon_status`, `daemon_health`,
   `plugin_list`/`plugin_info`, `team_config_get`, workflow and event reads.
   Check `/readyz` and active manifest state when accessible; `/healthz` alone
   does not establish execution readiness. Record application source revision
   if supplied; a null revision leaves source parity unverified.
2. Record kernel, runner and environment-plugin versions separately, the exact
   provider project/environment, relevant routing/workspace configuration, and
   provider credential/capacity readiness. Keep credentials out of the record.
   A healthy parent daemon is not proof that a remote image can execute.
3. Discover node tools. The audited public Portal MCP has no dedicated node
   list/get/reap/teardown tools; do not invent flat `environment_*` names.
   Dotted `animus.environment.*` is a trusted management surface and is excluded
   from actor-bound workflow MCP. Use authorized host/admin CLI access to the
   same Portal runtime/project when the Portal has no suitable wrapper.
   Ordinary laptop CLI access is not that target.
4. If management access is unavailable, continue journal/config/readiness
   diagnosis and report the exact access or observation still needed. Do not
   provision a replacement run or delete resources merely to test a hypothesis.

HTTP v0.2.3 has generic `POST /api/v1/plugin/call` behind a different proxy
authorization path from the application bearer API. It is not a typed node
control API and does not automatically supply journal ownership for reap.
Do not present raw plugin RPC as an equivalent cleanup procedure.

With the target context established, the rc.52 CLI read/preview shapes are:

```bash
animus environment list --environment animus-environment-railway --project-root "$PORTAL_PROJECT_ROOT" --json
animus environment get "$NODE_ID" --environment animus-environment-railway --project-root "$PORTAL_PROJECT_ROOT" --json
animus environment reap --dry-run --environment animus-environment-railway --project-root "$PORTAL_PROJECT_ROOT" --json
```

Resolve the project root and node ID from evidence. Verify `--help` against a
different runtime. An unmatched environment alias can fall back to the sole
installed plugin; a selector string alone does not prove a distinct target.

## Correlate before recovery or cleanup

Keep these observations together; use supported reads in the available
management context rather than guessing database columns or patching rows.

| Evidence | What it establishes |
|---|---|
| Journal run ID, status, current phase, generation/fence | Which workflow still owns execution; subject ID alone is insufficient |
| Checkpoint, broker lease or whole-run session binding | Recorded environment/handle and recovery claim; Preparing/Ready can survive a process restart |
| Provider service ID/name, deployment state, timestamps | Actual resource and age; failed deployment does not prove no live owner |
| Relay/session registration | Additional live ownership, especially for whole-run sessions whose names may not encode the journal run ID |
| Publication decision, receipt and recovery ref/commit/tree | Whether output has been preserved and an external effect needs reconciliation |
| Manifest image pin, daemon-effective selection, actual service image/runtime | Intended versus launched node identity; parent version is insufficient |

Normal Portal run detail lacks node/lease/provider identity. Obtain missing
correlation from trusted checkpoint/lease and provider reads. Railway v0.4.33
list/get reports `run_id:null` and `image:null`; do not fill them by assumption.
Its `orphan` flag is a deployment-state predicate. Neither that flag nor a
missing local runner PID alone establishes that deletion is appropriate.

Use these observation contracts only in the matching authorized context:

- **Portal MCP:** advertised `workflow_get`, `workflow_list`, and `run_events`
  provide run/progress evidence. They are not complete node inventory or
  phase-session binding readers.
- **Host management CLI:** `animus workflow checkpoints list --id "$RUN_ID"`
  and `animus workflow checkpoints get --id "$RUN_ID" --checkpoint "$INDEX"`
  inspect saved workflow checkpoints; use the established project root and
  JSON output. Management MCP has `animus.workflow.checkpoints.list` with
  `id` and pagination fields; do not invent a corresponding MCP get tool.
- **Host state reads:** phase-session environment bindings are separate from
  those workflow checkpoints. In the resolved scoped state root, the audited
  path is `runs/<sanitized-run-id>/phases/<sanitized-phase-id>.session.json`;
  broker leases use `workflow-environments/<run_id>.json`. Resolve the actual
  scope and filenames instead of guessing them from a subject ID. Read only
  non-secret IDs/status/timestamps needed for correlation; opaque handle
  metadata can contain relay credentials. Do not print entire files or edit
  them as an observation step. See the [session path contract](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.52/crates/animus-runtime-shared/src/phase_session.rs#L88).
- **Provider access:** obtain service/deployment state and image through the
  authorized Railway service read surface. Inspect its current schema; Portal
  MCP does not supply those provider observations in the audited catalogue.

If constrained to Portal MCP only, report precisely which host binding or
provider observation is missing. Do not silently expand access to satisfy it.

Execution may use a daemon-broker lease or a runner-owned whole-run session;
their recovery and retention rules differ. The broker is keyed by workflow
run ID and can adopt a matching recorded Ready lease after restart. Do not
restart with an assumption that every existing node will be destroyed.
Read [node lifecycle and cleanup](../../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
for the mode-specific rules before destructive work.

## Recover and verify the outcome

- For credential, capacity, relay or image readiness failures, diagnose/fix
  that dependency within the requested scope, then reconcile journal and
  recorded resource ownership. Do not convert infrastructure repair into an
  agent rework verdict or enqueue a duplicate generation.
- When the user intends to stop a live workflow, prefer supported workflow
  cancellation. Re-read its journal and provider resource afterward: a
  successful wrapper response is not proof of completed teardown. Retained
  resources can reflect publication/flush or cleanup obligations.
- For authorized residual cleanup, inspect the default journal-aware reap
  dry-run and correlate its candidates. Default rc.52 reap can include healthy
  terminal/unowned nodes after the Railway grace period; `--all --force`
  removes the journal live-run set and is not a safer extension. A failed
  journal read is not evidence of zero live runs.
- Direct teardown/reap deletes provider services and can bypass runtime
  handle flush. Resolve any live claim or ambiguous publication first. Do not
  use the generic Portal SQL repair procedure for leases, checkpoints,
  execution fences or publication receipts.
- After a bounded mutation, re-read run state and the exact provider service,
  and confirm whether cleanup completed or remains pending. Stop widening the
  cleanup scope when ownership, publication, or resource identity is uncertain;
  report the remaining evidence needed instead.

## Image and skill deployment checks

The audited Portal source's `runtime_export_node_image` can retain a previous
manifest's image during hot activation by misclassifying an already-exported
value as an operator override. This was reproduced against source, not proven
on the live deployment. Compare active `node_image.reference`, actual daemon
selection and provider service image before assigning this cause. The release
smoke checks parent artifacts, not execution inside the node image. A stale
Dockerfile default is not proof of the immutable image's installed versions.

When execution verification is in scope, use a bounded canary against the
exact image and check journal progress, publication behavior as applicable,
cancellation/termination, and resource cleanup. Read-only diagnosis does not
require launching one.

The Portal seeds operations skills at a pinned git revision. Use advertised
`skill_list`/`skill_info` to verify both `animus-portal-operations` and
`animus-environment-operations` and their origins. The audit found a July seed
that lacked both despite newer source copies. Repository edits alone are not
live: advance the seed via the authorized release process, then verify the
installed names/revisions after activation. Avoid bulk skill updates as an
unrelated diagnostic step.

For placement edits, read
[Portal authoring limits](../../animus-workflow-authoring/references/portal-runtime-and-authoring.md).
Targeted workflow MCP replacement can erase execution metadata, and full Studio
serialization can lose routing/workspaces and phase placement; neither is a
general remote-configuration editor.
