# Runtime Architecture and Workflow Lifecycle

The remote lifecycle below was checked against CLI rc.55, runner 0.4.74, and
Railway environment 0.4.33. Always inspect the deployed runner/plugin versions
and the node image: upgrading the CLI does not update installed plugins.

## Architecture: kernel contracts, plugin-owned behavior

The Animus kernel owns config compilation, the plugin host, scheduling,
lifecycle transitions, runtime contracts, and projections. Plugins supply the
operational roles:

- `config_source`: canonical workflow configuration
- `subject_backend`: tasks and other qualified subjects
- `queue`: durable admission, leases, and dispatch authority
- `workflow_journal`: durable run/event projection
- `workflow_runner`: phase execution and runner-side contracts
- provider/session backends: model/tool execution
- environment provider: remote workspace allocation and execution
- transports, log storage, notifications, and other optional integrations

A daemon-capable install currently needs a provider, a subject backend, a
workflow runner, a queue, and a config source. Check preflight; do not infer
role availability from installed binaries alone. Preflight also fails (exit 2,
with a `reason`) when the queue lacks fenced leases (needs
`animus-queue-default` v0.4.0+) or the runner lacks execution fences (use
v0.4.74). `install-defaults` and `--auto-install` skip installed plugins, so
run the printed `animus plugin install … --force` fix.

Project files under `.animus/` declare configuration, manifests, and locks.
Most mutable local runtime state is scoped outside the repo under
`~/.animus/<repo-scope>/`. The default queue and task backends instead write
`.animus/queue.json`, `.animus/queue.lock`, `.animus/queue-history.jsonl`, and
`.animus/subjects/tasks.db` in the project; keep the queue files out of version
control. On the portal, Postgres and `/data` replace much of
that local storage. Treat all managed state as API/CLI-owned.

## End-to-end lifecycle

```text
external fact / operator request
  -> qualified subject (kind:native-id)
  -> explicit queue admission or actor-bound direct launch
  -> queue lease + workflow/subject/repository generation fence
  -> config and agent/provider resolution
  -> environment/workspace allocation when supported
  -> phase execution -> durable output -> lifecycle verdict
  -> evaluation gate when supported
  -> next phase, bounded rework, manual pause, or terminal state
  -> explicit publication/effect verification
  -> task/business-state reconciliation by its owning system
```

The daemon is queue-driven. A Ready subject is not automatically discovered
and run. Enqueue subjects explicitly. Due schedules and triggers can start
runners directly and share the pool. Queue dispatch uses at most five
concurrent leases, subject to the live and recorded startup pool limits.
Leases are generation-fenced so
stale or colliding repository generations do not enter execution.

One authoritative workflow ID is reserved through dispatch. The execution
fence binds the queue lease, workflow and subject generations, and any
reserved repo base/head. A stale runner must not publish, release, or mutate a
newer generation. Preserve the fence across retries and handoffs.

## Remote execution ownership and recovery

The runner chooses among three paths in order; do not assume every remote run
uses the daemon broker:

| Path | Selection and lifecycle owner |
|---|---|
| Whole-run remote session | For a full run, a selected plugin advertising `environment/exec_session` takes precedence. The node's own Animus executes the phases and streams journal events home. Single-phase diagnostic execution does not take this branch. |
| Daemon broker | Otherwise, when the broker connection variables are present, the runner acquires the daemon's node. The broker owns prepare/teardown; acquire failure does not fall back to another allocation. |
| Runner-owned node | Otherwise, a resolved remote workflow prepares a node under the runner's cleanup policy or reattaches a retained publication binding. Missing plugin, prepare failure, or exec failure does not silently run locally. |

Broker acquisition is single-flight by **workflow run ID**, not subject ID.
Parallel runs for the same subject do not thereby share a lease. The
subject-derived identity is a legacy dispatch fallback. Record the actual run
ID alongside the checkpoint/lease handle and provider service before recovery.

The broker persists Preparing, then a complete Ready handle and checkpoint
binding before exposing the node. Startup can adopt an exact Ready lease
claimed by a matching Running checkpoint, subject to scheduler allocation
checks. Unclaimed complete handles are cleanup candidates; a Preparing record
without a handle cannot prove the provider resource was removed. Restart is
neither unconditional node destruction nor a guarantee that every leak is gone.

Whole-run session retention depends on outcome and publication: cancellation
permits teardown; completion permits it when no publication is required, or
when publication is durable and cleanup is `after_remote_verified`. Paused,
failed, escalated, and exec-error outcomes initially retain the session node.
Separately, CLI reconciliation can tear down confirmed terminal bindings after
a 90-second grace period and retains failed cleanup obligations for retry.
Thus initial retention is not a promise of indefinite preservation.

For an authorized cancellation, use the workflow's owner-aware operation and
verify cleanup. Runtime handle teardown can run the environment's flush hook;
Railway direct node teardown/reap bypasses that hook. Neither raw deletion nor
the inventory `orphan` flag establishes publication safety. Follow the
[node lifecycle and cleanup procedure](../../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
for journal/handle/service correlation, adoption, publication recovery, and
owner-aware reap previews. The
[Portal remote-node reference](../../animus-portal-operations/references/remote-nodes.md)
covers its narrower operating surfaces.

Source anchors: [runner path selection](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_execute.rs#L486),
[broker acquisition](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-daemon-runtime/src/dispatch/environment_broker.rs#L422),
[startup adoption](https://github.com/launchapp-dev/animus-cli/blob/v0.7.0-rc.55/crates/orchestrator-daemon-runtime/src/dispatch/environment_broker.rs#L753),
[session teardown policy](https://github.com/launchapp-dev/animus-workflow-runner-default/blob/v0.4.74/src/workflow_session.rs#L722).

## Launch idempotency

Queue and direct-launch idempotency protect dispatch, not downstream effects.

- Reusing a queue key with the same effective request returns the original
  receipt; changing request content conflicts.
- Actor-bound detached workflow keys require authenticated `user_id` and
  `tenant_id`, are limited to 128 characters in `[A-Za-z0-9._:-]`, and bind
  workflow, input, variables, and actor. A pending reservation may be
  reclaimed after its lease; every outer portal reservation must recover too.
- The portal's public MCP `queue_enqueue` and `run_workflow` wrappers may omit
  fields exposed by the core CLI. Inspect the live tool schema before assuming
  an idempotency key or arbitrary input is accepted.
- A downstream write, message, deployment, or payment needs its own stable
  idempotency key and outcome ledger.

## Phase and lifecycle semantics

- `skip_if` is evaluated before dispatch and can bypass consecutive phases.
  Its expression language is deliberately small (`==` and `!=` over supported
  scalar subject fields); the default backends expose only kind and ID.
- `advance` continues. `rework` follows the configured target and consumes the
  phase-definition retry budget. `fail` terminates.
- An emitted `skip` is terminal: a reason containing `already_done` completes
  the run; otherwise it cancels it. Use `skip_if` to omit one phase and keep
  going.
- Runner/transport exceptions are infrastructure failures, not semantic
  rework. Do not spend an agent loop on missing credentials, provider auth,
  absent tools, or a broken environment.
- Full-pipeline execution persists phase output before advancement and uses
  completion markers for crash replay. `workflow execute --phase` is a
  diagnostic single-phase surface; it does not perform the full lifecycle or
  normal terminal projection.
- Successful workflow completion deliberately does not mark a task Done.
  The subject/business backend owns that transition after its required proof.

## Capability matrix

`animus --version` identifies the kernel, not all execution behavior.

| Capability | rc.55 schema/kernel | Runner 0.4.5 (installs made before CLI rc.53) | Runner 0.4.74 (default since CLI rc.53, and the audited Portal) |
|---|---|---|---|
| agent/command/manual phases and lifecycle routing | yes | yes | yes |
| command JSON `phase_decision` | yes | yes | yes |
| phase `evals` execution | parsed; `validate` still warns it is not executed | not executed | enforced for command and `llm_judge` checks |
| workflow `permission_mode` transport | modeled | verify provider/runner path | honored by the current portal path; not an authorization boundary |
| workflow environment routing | modeled | not consumed | used with a compatible environment plugin |
| `workspace`/`workspaces` | modeled | not consumed | not consumed |
| explicit publication contract | validated | not enforced | runner- or phase-owned receipt enforcement |

Environment and publication also need a config source that carries those fields;
the default local one does not (see the
[local YAML limit](top-level-and-routing.md#local-yaml-limit)). Inspect the active
plugin versions and run a canary instead of identifying capability from the
kernel version.

## State and observability

Workflow truth is the journal/state projection plus phase decisions. Detailed
transcripts and artifact files are useful but may be absent, pruned, local to
another instance, or stored remotely. Do not make transcript availability the
only completion test.

Use these categories when diagnosing a terminal run:

1. **Business branch:** the inputs legitimately produce approve/reject/no-op.
2. **Deterministic gate:** a command exits successfully but emits a `fail` or
   `rework` decision. Process success is not workflow success.
3. **Infrastructure:** provider auth, capacity, environment, runner, plugin,
   or transport failed. Escalate/repair; do not semantic-loop.
4. **Ambiguous side effect:** the request may have reached an external system
   but no durable receipt was observed. Reconcile before any replay.
5. **Stale generation:** the fence no longer owns the repo/subject generation.
   Stop and let the current owner proceed.

For every production workflow, retain enough correlation to connect subject,
queue receipt, run ID, phase attempts, external idempotency keys, and final
verification receipts.
