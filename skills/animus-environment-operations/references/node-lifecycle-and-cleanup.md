# Node lifecycle and cleanup

Source baseline: CLI **v0.7.0-rc.55**, runner **v0.4.74**, Railway **v0.4.33**.
This reference applies to node operations already within the user's requested
scope. It does not introduce a separate approval requirement. For hosted tool
access, use [Portal remote nodes](../../animus-portal-operations/references/remote-nodes.md).

## Establish ownership and mode

Correlate the workflow ID and journal status with its phase checkpoint environment
binding, broker record when present, and provider service ID/name. Distinguish
whole-session, brokered, and runner-owned execution; the absence of a broker lease
does not prove there is no remote node.

Railway v0.4.33 `list`/`get` descriptors return `run_id: null` and `image: null`.
Their `orphan` flag is a dead-deployment-state predicate, not a journal ownership
join. An old or healthy node can be retained for a paused run or publication;
inventory alone does not establish whether it is disposable. Inspect the image
through provider/runtime evidence when the descriptor cannot supply it. The
plugin's fallback image is rc.2 unless `ANIMUS_ENV_RAILWAY_IMAGE` overrides it, so
the parent CLI version does not establish the node's version. Sources:
[descriptors](https://github.com/launchapp-dev/animus-environment-railway/blob/v0.4.33/src/environment.ts#L2613),
[image fallback](https://github.com/launchapp-dev/animus-environment-railway/blob/v0.4.33/src/environment.ts#L534).

## Cancellation, handle teardown, and raw deletion

For an abandoned workflow, use the supported workflow cancellation path. CLI
cancellation releases retained environment handles across all phase bindings
before projecting Cancel; repeated handles are grouped, and failed teardown
leaves the binding available for retry. Follow the command's actual confirmation
contract; an already authorized cancellation does not need another conversational
approval. Sources: [cancel operation](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-cli/src/services/operations/ops_workflow/mod.rs#L715),
[retained binding cleanup](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-cli/src/services/runtime/runtime_daemon/daemon_reconciliation.rs#L342).

Runtime `environment/teardown` receives the complete handle. Railway attempts a
configured cleanup command while connected, bounded to 120 seconds, then releases
relay authority and deletes the service. Cleanup is best-effort, not proof that
work was published. By contrast, CLI `environment teardown ID` calls
`environment/teardown_node`, and reap also deletes provider services directly:
neither runs that handle cleanup hook nor cancels the workflow. Use raw deletion
for a verified leftover or an explicitly requested infrastructure teardown, and
report any corresponding run that still needs lifecycle reconciliation. Sources:
[handle teardown](https://github.com/launchapp-dev/animus-environment-railway/blob/v0.4.33/src/environment.ts#L2351),
[direct teardown and reap](https://github.com/launchapp-dev/animus-environment-railway/blob/v0.4.33/src/environment.ts#L2479).

## Reap semantics and scope

CLI default reap reads the project's active journal workflows (Pending, Running,
Paused) and passes `live_run_ids`. A read failure passes no liveness set and
falls back to dead-only behavior; a successful empty list means no live journal
owners. Dry-run reads the same set as a real sweep. `--all` deliberately omits
that journal set. Source: [CLI reap implementation](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-cli/src/services/operations/ops_environment.rs#L54).

Railway's owner-aware sweep:

- Protects names derived from live journal IDs and known relay registrations.
  A matched live owner's node is kept even when its deployment is FAILED/CRASHED.
- Removes other dead or non-live nodes, including healthy/unknown state, after
  `max(older_than_secs, 300)` seconds. A missing creation timestamp is treated as
  old enough, so it does not provide the five-minute protection.
- With no journal set, defaults to dead-only. `--all --force` also permits
  healthy nodes absent from the process's relay registrations; a fresh CLI plugin
  process may not know another process's live nodes.
- In a dry-run, `deleted` contains **would-delete IDs**, not completed deletions.

Source: [Railway reap](https://github.com/launchapp-dev/animus-environment-railway/blob/v0.4.33/src/environment.ts#L2521).

Before applying a sweep, inspect its dry-run candidates against the owning runs,
retained publication work, and provider scope. Default reap assumes that the
journal set describes the nodes in that scope; do not supply an unrelated local
project's journal to a shared remote provider. Use `--all --force` only when the
requested cleanup and independent ownership evidence justify bypassing the
journal protection; it is not the routine way to clear healthy leftovers.

There is a mode-specific mapping limitation to check: runner v0.4.74 whole-session
prepare does not put the workflow ID into `spec.metadata.animus_run_id`, so Railway
can name that node from a random handle. Journal IDs alone do not match those
names. Relay registrations can protect them, and the plugin restores registrations
at startup, but that restoration starts asynchronously. Treat a dry-run that
includes a known active session node as a mapping/recovery issue; do not apply the
sweep simply because it used the default flags. This is a source-backed boundary,
not evidence that a particular deployment has deleted live work. Sources:
[session spec](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_session.rs#L1503),
[service naming](https://github.com/launchapp-dev/animus-environment-railway/blob/v0.4.33/src/environment.ts#L2025),
[startup restoration](https://github.com/launchapp-dev/animus-environment-railway/blob/v0.4.33/src/index.ts#L311).

## Broker recovery

The daemon broker shares one environment per workflow run. Its durable record is
`~/.animus/<repo-scope>/workflow-environments/<run_id>.json`; non-scoped temporary
fallbacks do not offer the same restart durability. It records Preparing before
provisioning, then the complete Ready handle, scheduler allocation, and Running
phase checkpoint before exposing a prepared node. Per-run acquisition is
single-flight; it does not make all concurrent runs for a subject share a node.
Source: [broker acquisition](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-daemon-runtime/src/dispatch/environment_broker.rs#L422).

At startup, the broker **adopts** an exact Ready lease still claimed by a matching
Running checkpoint and surviving scheduler allocation. It tears down unclaimed
complete handles and retains failed cleanup records for retry. A crash before a
complete handle is recorded can still leave a provider object needing inventory
and provider cleanup; restarting is not a universal leak-removal command. Source:
[startup reconciliation](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-daemon-runtime/src/dispatch/environment_broker.rs#L753).

Owner-driven broker teardown occurs on terminal states. A separate steady-state
sweep joins broker records and checkpoint bindings, confirms terminal journal
status, waits a 90-second grace, and tears down retained handles. Journal lookup
or teardown errors keep the obligation retryable. A Running or Paused run is not
a terminal cleanup candidate. Source: [terminal sweep](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-cli/src/services/runtime/runtime_daemon/daemon_reconciliation.rs#L1384).

## Whole-session and publication retention

Whole-session mode keeps a phase checkpoint binding rather than necessarily using
a broker record. The runner attempts to reuse a live persisted handle before
preparing another node. It writes a binding before `exec_session`, but this helper
logs persistence failure and proceeds; missing durable state is a recovery gap to
investigate, not proof the node never started. Railway also supports reattachment
using sealed handle/relay credentials. Sources:
[session reuse and binding](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_session.rs#L1106),
[persistence helper](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_session.rs#L1469).

Runner v0.4.74 immediately tears down a session on Cancelled, or Completed when
its publication cleanup policy allows it. Paused, Failed, Escalated, and exec
errors initially retain the node. Publication-required runs preserve work until
verified publication or explicit cancellation; inspect the receipt and retained
binding before interpreting that retention as a leak. The CLI's terminal sweep
can subsequently clean terminal retained handles, so this is not a promise of
indefinite retention. Sources: [session cleanup policy](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_session.rs#L722),
[runner-owned publication guard](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_execute.rs#L570).

## Diagnose stalls without inventing liveness

Use `runner-exit`, `env-broker`, and `reconcile-decision` logs with the workflow ID,
checkpoint handle, and provider state. The reconciler probes with `true`, retries
three times, and distinguishes Alive, Dead, and Unknown; timeout or unresolved
plugin can mean Unknown and preserve work. Do not turn a transient relay error
into evidence the node is gone. Source: [liveness probes](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-cli/src/services/runtime/runtime_daemon/daemon_reconciliation.rs#L425).

When a run has neither a live local runner nor a persisted binding, check actual
provider/relay state before redispatch. Current routing intent can still make the
orphan sweeps skip such a run; it does not prove a live delegate exists. Dispatch
routing is captured at daemon boot while reconciliation reloads configuration,
so a routing edit is also relevant evidence. Preserve the distinction between a
verified dead node, unknown liveness, and missing ownership records. Source:
[reconciliation guards](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-cli/src/services/runtime/runtime_daemon/daemon_reconciliation.rs#L842).
