# Animus Troubleshooting Runbook

Start with:

```bash
animus doctor
animus daemon preflight
animus daemon observe --since 15m
animus status --failures 5
animus --json workflow config validate | jq -e '.data.valid == true'   # check the payload even on CLI exit 0
```

`animus daemon observe` is the observability front-door: bare it prints a
data-source matrix plus a recent merged tail; `--since <dur>` merges daemon
events + logs chronologically; `--follow` tails the live stream;
`--source <logs|events|stream|workflow>` routes to one surface.

## Typed Exit Codes in Scripts

Common failure codes include `2` invalid input, `3` not found, `4`
conflict, `5` unavailable (daemon down / missing plugin / network), `1`
internal. `animus daemon preflight` exits `2` when a required role is missing
or unsuitable and `1` on transient discovery failure. `animus doctor` exits `5`
while any check still fails. In rc.55, config validation can exit 0 with
`data.valid: false`. Check the JSON result before proceeding.

## Daemon Won't Start

### Missing required plugins (preflight)

The daemon refuses to start when any required role is unsatisfied:
at least one provider, `at_least_one_subject_backend` (any installed
`subject_backend` plugin — specific kinds are not hard-coded),
`config_source` (required since v0.6.0 — the kernel no longer parses
workflow YAML in the runtime load path), `workflow_runner`, and `queue`.
The error prints the exact `animus plugin install ...` fix per role, plus
one composed fix when several roles are missing.

Run `animus daemon preflight`. For an authorized repair of missing plugins,
review the manifest publishers, paths and pins before `animus install`.
Without a manifest, use `animus plugin install-defaults`. Rerun preflight
after the repair and check that all five roles pass.

For web UI support: `animus plugin install-defaults --include-transports`.
To auto-remediate on a dev machine: `animus daemon start --auto-install`.
In rc.55 interactive manifest installs can trust new plugin publishers without
asking. Keep preflight enabled. If discovery fails, dispatch can select an
unchecked project-local runner, even if the global runner worked at startup.

If a role is reported with a `reason`, the plugin is installed but unsuitable:
the 0.7 daemon needs a queue with fenced leases and a runner with execution
fences. `install-defaults` and `--auto-install` skip installed plugins, so
reinstall explicitly (CLI 0.6.x must stay on queue v0.3.3):

```bash
animus plugin install launchapp-dev/animus-queue-default@v0.4.0 --force
animus plugin install launchapp-dev/animus-workflow-runner-default@v0.4.74 --force
```

If plugins exist only in `<project>/.animus/plugins/` (where `animus install
--locked` puts them), daemon discovery skips them. Verify the directory
contents before starting with
`ANIMUS_PLUGIN_PATH="$PWD/.animus/plugins" animus daemon start`.

Preflight may also emit a non-fatal WARNING when the installed
`workflow_runner` plugin is older than the skill-payload floor (v0.4.2) —
such a runner silently ignores phase `skills:`. Fix with
`animus plugin update --name animus-workflow-runner-default --yes`.

If preflight reports missing plugins that are installed, check per-project
plugin scoping — `flavor-only` or `allowlist` modes in
`.animus/plugin-scope.yaml` can exclude them from discovery, and a stale
`active_flavor:` selection falls back to the default flavor's plugin set:

```bash
animus plugin scope show
animus flavor current
```

A broken `flavors/default.toml` under `flavor-only` scope fails closed:
every role reports missing and the fix message says to repair or delete the
manifest, not to install plugins.

### Stale PID file

A leftover `daemon.pid` pointing at a dead process can block daemon start.
`animus doctor` detects it; `animus doctor --fix` removes the stale pid file
(and a dead control socket).

### Daemon already running

`animus daemon start` reports the running pid instead of failing. It ignores
the flags you passed and clears `daemon pause`, so dispatch resumes. To pick up
flags, new plugin binaries or transport settings:

```bash
animus daemon restart        # graceful stop, then detached start
```

### Daemon crashes immediately

```bash
tail -n 100 ~/.animus/<repo-scope>/daemon/daemon.log   # raw stdout/stderr: panics, startup errors
animus daemon observe --since 15m
animus daemon logs --limit 50
animus logs tail --level error --since 1h
```

Common causes:

- Missing, unsigned, or unhealthy plugins.
- Invalid workflow YAML.
- Disk full from worktrees, runs, or artifacts.
- Lock contention.

## Workflows Fail Immediately

### Claude Code environment variables

When the daemon is started from inside Claude Code, embedded-session env vars
may prevent nested `claude` runs on older builds.

```bash
env -u CLAUDECODE -u CLAUDE_CODE_SESSION_ACCESS_TOKEN animus daemon start
```

Current Animus strips the known guard vars at provider spawn points.

### Pool exhaustion or slow ramp-up

Dispatch is event-driven (sub-second pickup after subject/queue mutations),
but three limits bound it: `pool_size` caps concurrent runners (upper-bounded by
`ANIMUS_WORKFLOW_CONCURRENCY_MAX`, default 10), queued work is capped at
`min(pool_size, 5)` (5 is a fixed kernel limit in 0.7), and
`max_tasks_per_tick` (default 2) caps new dispatches per pass. (Since runner v0.4.36 these caps
are config-driven on portal deployments — check `animus daemon config`
rather than assuming the defaults.)

```bash
animus daemon config --pool-size 5 --max-tasks-per-tick 3
animus daemon health
```

`max_tasks_per_tick` and a lower `pool_size` apply on the next tick. The
queue can grow again up to the recorded startup pool size. To exceed that
value restart with the intended pool size and any required runner timeout.
The five concurrent queue leases remain a separate limit.

### Provider plugin problems

There is no agent-runner sidecar anymore (deleted in v0.5.3) — provider plugins
run the CLIs end to end.

```bash
animus plugin status                 # per-plugin pid, state, restarts, supervisor cooldown
animus plugin ping --name animus-provider-claude
animus daemon health                 # status line, then healthy: true|false
```

A plugin disabled by the restart supervisor (3 restarts in 60s → 5-minute
cooldown) reports `Unhealthy` with a `disabled by supervisor` detail and
flips the health verdict to `healthy: false`. In `animus plugin status`,
`provider_plugins_healthy` only means that at least one provider binary is
installed; read each provider's state and last error, and ping it. A missing
provider plugin is a hard error naming the install command — there is no
in-tree fallback.

## Workflows Fail During Implementation

### No changes were detected

The agent may have lacked enough instructions. Update the task subject with a
clearer title, labels, status, or plugin-specific body field if the backend
supports it:

```bash
animus subject get --kind task --id TASK-XXX
animus subject update --kind task --id TASK-XXX --labels backend,needs-detail
```

If the current subject backend does not expose body updates through the generic
CLI, update the source system directly or create a replacement task subject with
a clearer `--body`.

### Missing required output field

If a phase reports an output-contract error such as a missing commit message,
inspect the rendered prompt and phase output:

```bash
animus workflow get --id WF-XXX
animus workflow prompt render --workflow-id WF-XXX --phase implementation
animus output phase-outputs --workflow-id WF-XXX
```

This is usually a workflow prompt or phase contract issue.
`output phase-outputs` also renders a Skills section (requested vs applied vs
missing), so a typo'd skill name is visible instead of a silent no-op.

## Crashed or Stuck Phase Sessions

**Restart recovery changed in v0.6.27 (journal resume):** when a durable
`workflow_journal` backend is installed (e.g. the portal's
`animus-postgres`), the daemon's boot reconcile **RESUMES** in-flight runs
from the journal after a restart or redeploy instead of cancelling them.
Don't diagnose "runs vanished after restart" with old assumptions — check
`animus workflow list` first; the runs are likely continuing. Kill-switch:
`ANIMUS_DAEMON_DISABLE_JOURNAL_RESUME=1` (restores cancel-on-boot). With
only the in-tree SQLite journal, a run is recovered if its current phase
recorded a provider session or kept its environment; the others are cancelled.
A recovered run can be left `paused`: continue it with
`animus workflow resume --id <WF-ID>`, adding `--force` if its phase is
`blocked`.

`animus doctor` detects both:

- Zombie sessions: phase session JSON stuck in `running` for over 6 hours
  after a daemon or provider crash. `animus doctor --fix` closes them out
  (status normalized to `failed`).
- Recent crashes: phase sessions `blocked` within the last 24 hours. After
  reviewing run output, recover with
  `animus workflow resume --id <WF-ID> --force`. In rc.55 the hint that doctor
  prints omits `--id` and fails.

## Workflow Paused, Task "Stuck"

Lifecycle controls annotate the bound task so stalls are explainable:

- `workflow pause` sets the task's `blocked_reason` to
  `paused by workflow <id>`; a budget breach enriches it, e.g.
  `paused by workflow wf-... — budget exceeded ($7.50 > $5.00 max_cost_usd)`.
- An agent waiting on a human answer parks in the interactions inbox:
  `animus agent interactions list`, then `answer <ID> --text ...` /
  `--allow` / `--deny`. Suspend-mode answers auto-resume the workflow.
- `workflow resume` clears the pause annotation (never a genuine failure
  reason). `workflow cancel` syncs the task to `cancelled`.
- `animus subject status ... --status ready` prints an
  `unstuck: cleared ...` line naming any paused/blocked flags it cleared.

### Budget breaches

```bash
animus daemon health             # budget_enforcement: {enabled, last_sweep_at} + 24h breaches
animus status                    # Budget section: active breaches + worst offender
animus cost decisions --since 24h
```

Check actual spend before resuming. Advancing can leave the old workflow
breach visible and suppress another pause. Retrying the phase that logged
it can replace the checkpoint and let the same cap pause the run again.
Earlier attempts may appear as separate workflows in fleet totals. Cost
reports can also duplicate breach records. Use the
[cost runbook](../../animus-cost-operations/SKILL.md) to reconcile usage,
verify any approved budget change and resume with `animus workflow resume --id <WF-ID>`.

`ANIMUS_DAEMON_DISABLE_BUDGET_ENFORCEMENT=1` (daemon restart) disables the
sweep entirely, including the fleet daily cap's dispatch pause.

## Queue Issues

### Stale assigned entries

Entries stuck as `assigned` with no running workflow can happen after a
daemon crash.

```bash
animus queue list
animus queue drop TASK-XXX            # positional ids; --all --yes for everything
```

### Queue not filling

1. Check the runtime is not paused: `animus daemon health` (`runtime: paused`
   means someone ran `animus daemon pause` — fix with `animus daemon resume`;
   the JSON/wire field for this is named `runtime_paused`).
2. Check the fleet daily cap: in `animus daemon health`, `dispatch: PAUSED`
   (JSON `dispatch_paused`) means the cap is latched. Raise it with
   `animus daemon config --max-daily-usd <N>` or wait for the 24h window.
3. Check ready task subjects: `animus subject list --kind task --status ready`.
   A `ready` subject is *eligible to enqueue*, not auto-run — it will not
   dispatch until it is enqueued.
4. Enqueue one manually: `animus queue enqueue --subject-id task:TASK-XXX` —
   enqueued entries dispatch as slots free. Enqueue refuses a task (exit 2)
   unless its status is `ready` or `in-progress`; set it with
   `animus subject status` first. CLI 0.7 removed `--task-id` and
   `--requirement-id`; use `--subject-id` with a qualified id.
5. Count running workflows: queued work never exceeds `min(pool_size, 5)` at once.
6. Inspect recent workflows: `animus workflow list --limit 5`.
7. Follow scheduler activity: `animus daemon stream --cat schedule --pretty`.

## Subject State Issues

### Tasks stuck as blocked

```bash
animus subject list --kind task --status blocked
animus subject get --kind task --id TASK-XXX     # read blocked_reason first
animus subject status --kind task --id TASK-XXX --status ready
```

### Tasks stuck as in_progress

The reconciler resets an in-progress task to `ready` only if it has no workflow
records, is not human-assigned, and has been stale longer than
`--stale-threshold-hours` (default 24). If all its workflows ended without
success it becomes `blocked`, or `cancelled` when the latest was cancelled. To
act sooner:

```bash
animus subject status --kind task --id TASK-XXX --status ready
```

Then verify queue and workflow state before re-enqueueing.

## Schedules or Triggers Not Firing

- Schedules fire on precise cron deadlines, with a 10-minute catch-up horizon
  for occurrences missed while the daemon was busy; longer gaps (daemon
  stopped, `active_hours` closed) are skipped, not replayed.
- Check `animus trigger list`, the daemon health plugin rows (a trigger
  plugin disabled by the supervisor stops dispatching), and
  `animus daemon stream --cat schedule --pretty`.
- `ANIMUS_DAEMON_DISABLE_TRIGGERS=1` in the daemon's environment disables all
  trigger plugins — check for a leftover kill-switch.
- Test a webhook trigger manually with `animus trigger fire`.

## Log and Output Surfaces

```bash
animus daemon observe                       # data-source matrix + merged tail
animus daemon observe --since 2h --workflow wf-abc123
animus daemon stream --cat phase --level warn --pretty
animus daemon events --limit 50             # one-shot by default; --follow streams
animus events tail --workflow-id wf-abc123  # lifecycle events; ends on completed/failed only
animus output monitor --run-id <id>         # snapshot of one run's persisted output
animus output read --run-id <id>            # finished run (formerly `output run`)
animus output decisions --run-id <id>       # per-run LLM decision log
```

Note: `animus daemon events` stopped streaming by default in v0.5.13 —
scripted `daemon events --limit N` now exits; pass `--follow` to stream.

## PR Issues

### PRs not getting merged

Merge/PR/commit is expressed per workflow as `command:` phases that run
`git`/`gh` — there is no declarative merge knob. The old daemon-level
`auto_merge`/`auto_pr` knobs were removed in v0.5.13, and `post_success.merge`
has since also been removed (it now triggers a hard parse error, so don't use
it as the live mechanism).

```bash
animus workflow list --limit 5
animus output phase-outputs --workflow-id WF-XXX
```

If merges depend on a review phase, inspect that phase output and the relevant
GitHub PR checks.

### Merge conflicts

```bash
gh pr list --state open --json number,mergeable
```

Rebase manually, run a rebase workflow if the project defines one, or create a
new task subject for conflict resolution.

## Process Leaks

`animus doctor` absorbed orphaned-CLI detection (the `animus runner` group
was removed in v0.5.13):

```bash
animus doctor                # detects orphaned tracked CLI processes
animus doctor --fix          # prunes dead tracker entries; live PIDs get a manual kill suggestion
animus doctor --fix --yes    # additionally removes orphan worktrees
```

## permission_denied Errors

When `principals.yaml` sets `policy.rbac: enforce`, daemon control calls are
authorized per principal and denied calls fail with `permission_denied`.

```bash
animus auth whoami
```

Shows the resolved principal. Use the global `--as <principal>` flag to run a
command as a different mapped principal.

## MCP OAuth Failures

If an OAuth-protected MCP server rejects requests or its token expired:

```bash
animus mcp auth-status
animus mcp auth <server>
```

`auth-status` shows token expiry per server; `auth` reruns the browser login.
As of v0.5.13, `invalid_grant` responses self-recover (the cached refresh
chain is evicted and the env seed retried in the same call) and corrupt
keychain credentials degrade to unauthenticated instead of bricking
`auth-status` / `auth-logout`.

## Disk Fills Up From Old Runs

`runs/<run-id>/` and `artifacts/<run-id>/` under `~/.animus/<repo-scope>/`
are never auto-deleted. Both verbs are dry-run by default; `--yes` deletes.
Only terminal runs are eligible.

```bash
animus workflow prune --older-than 30            # preview (days)
animus workflow prune --older-than 30 --yes
animus workflow prune --keep-last 50 --status failed --yes
animus workflow delete --run-id <RUN_ID> --yes
```

## Plugin Version Drift

```bash
animus plugin outdated                 # installed vs recommended pin vs latest (--exit-code for CI)
animus install --locked                # restore the exact committed set into <project>/.animus/plugins/
animus plugin update --all --yes --restart-daemon   # without --yes it needs a terminal
animus plugin lock verify              # sweeps global + project lockfiles
```

Daemon discovery skips `<project>/.animus/plugins/`; start it with
`ANIMUS_PLUGIN_PATH="$PWD/.animus/plugins"` to use a `--locked` install.

Self-update note: on an avm-managed binary (`~/.avm/versions/`),
`animus update` defers and prints `avm install` / `avm use` commands
instead of self-replacing (v0.6.11).

## State Location Reference

```text
<repo-root>/
├── animus.toml            # committed project manifest (plugins + packs) — animus install resolves it
├── .env.example
└── .animus/
    ├── config.json            # self-update + CLI settings only (no daemon settings)
    ├── workflows.yaml
    ├── workflows/
    ├── skills/
    ├── plugin-scope.yaml      # scope mode + active_flavor
    ├── plugins/               # `animus install --locked` binaries (gitignored), skipped by normal discovery
    ├── plugins.lock           # committed — SOURCE OF TRUTH for the plugin set
    ├── plugins.yaml           # derived projection of the lock (regenerated; never hand-edit)
    └── .gitignore             # written by init/project installs; covers plugins/
```

```text
~/.animus/<repo-scope>/
├── core-state.json
├── cost-state.v1.json  decisions.jsonl  budget-enforcement.v1.json  daily-cap.v1.json
├── workflow.db
├── daemon/              # pm-config.json (daemon runtime settings), daemon.log (raw stdout/stderr)
├── interactions/        # pending agent questions/approvals
├── logs/                # events.jsonl (structured log)
├── runs/  artifacts/
├── state/
├── workflow-environments/   # environment-broker leases (<run_id>.json), v0.7+
└── worktrees/
```

## Tasks Marked Done But PR Never Merged

The implementation phase may complete successfully while push/PR/merge phases
fail later.

Detection:

```bash
animus subject get --kind task --id TASK-XXX
animus workflow list --subject-id TASK-XXX
gh pr list --state merged --search "TASK-XXX"
```

Fix in a reconciler prompt:

```text
Check for task subjects marked done that have no merged PR.
Set them back to ready and queue rebase-and-retry or a replacement task.
```

## Worktrees Have No Dependencies

**Local (no-environment) runs:** command phases can fail in worktrees because
dependencies are not installed. Add an install phase before build/test/lint
commands, and list its program in the top-level `tools_allowlist`:

```yaml
tools_allowlist: [pnpm]

phases:
  install-deps:
    mode: command
    command:
      program: pnpm
      args: ["install"]
      cwd_mode: task_root
    idempotency: idempotent
```

Read-only phases can skip worktree creation entirely with `worktree: skip`.

**Environment-pinned runs (v0.7):** dependencies can persist across phases
sharing the same remote workspace. Check whether the runner delegated the
whole workflow, acquired a broker node, or prepared its own environment;
do not infer the mode from a workflow pin alone. Verify acquisition and the
first install phase before diagnosing later missing dependencies.

## Remote Node and Broker Failures (v0.7)

This section applies to any 0.7 install, local or Portal, that routes runs to an
execution environment. Runs without an environment are local.

Use [node lifecycle and cleanup](../../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
for the rc.52 / runner 0.4.74 / Railway 0.4.33 contract. On a hosted Portal,
also read the [Portal node procedure](../../animus-portal-operations/references/remote-nodes.md)
to identify which management surface is actually available.

1. Correlate the workflow run ID/status with checkpoint bindings, broker
   leases if present, provider service identity, and publication receipts.
   A whole-run remote session may have no local runner PID or broker lease.
2. Broker acquisition is single-flight by workflow run ID. Investigate
   shared provider capacity or relay health when several different runs
   stall; same-subject identity does not prove they share acquisition.
3. Startup may adopt an exact Ready lease. Do not restart solely to destroy
   nodes or assume a restart proves cleanup. Inspect reconciliation results.
4. Broker auth/connection failures need socket/process/relay evidence. Keep
   `ANIMUS_ENVIRONMENT_BROKER_*` daemon-owned; restart only when the diagnosed
   stale process wiring requires it, then verify the retained run/handle.
5. For authorized cancellation, use workflow control first and verify the
   handle/provider cleanup result. Paused sessions and unpublished work may
   intentionally retain nodes. Direct teardown/reap bypasses the handle's
   cleanup hook and requires separate ownership/publication evidence.
6. Default reap uses journal liveness when readable; dry-run can include
   healthy nodes whose owner is no longer live. `--all --force` omits that
   protection. Resolve random session-node mappings before relying on a
   run-ID-derived ownership set; `orphan` alone is not cleanup authority.

If remote routing resolves but the plugin is missing or acquisition fails,
fix readiness; do not assume silent local fallback. If new nodes run an old
runtime after a release, compare the effective image with the active manifest
and the node's own version, not only the parent daemon's version.

## Reviewer Merges PRs With Failing CI

Add explicit CI policy to the reviewer prompt:

```text
Before merging, run: gh pr checks <number>
If checks fail, decide whether the failure belongs to this PR.
If it does, queue rework. If it is pre-existing, merge only if policy allows and create a fix task.
If checks are pending, skip and let the next cycle pick it up.
```

## Daemon Doesn't Reload YAML Changes

A running daemon hot-reloads `.animus/workflows.yaml` and
`.animus/workflows/*.yaml` automatically (500 ms debounce); a malformed edit
keeps the prior config and broadcasts `config_reload_failed`. If the
filesystem watcher misses an edit:

```bash
animus --json workflow config validate | jq -e '.data.valid == true' || exit 1
animus workflow config reload          # manual hot-reload trigger
```

Run `animus daemon restart` after changing plugin binaries or `plugins.lock`,
transport settings, `principals.yaml`, `ANIMUS_DAEMON_*` variables or the
queue pool size above its startup limit. Pass `--phase-timeout-secs N`
on every start or restart that needs a runner timeout. The saved value alone
has no effect in rc.55.

## Infinite Retry Loop

Detection: a subject cycles between `ready` and `blocked`, or the same
workflow repeatedly fails with the same phase verdict.

Fixes:

1. Inspect `animus workflow get --id WF-XXX`.
2. Inspect run output with `animus output read --run-id <run-id>`, or use the
   `animus.output.tail` MCP tool with `task_id: "TASK-XXX"` to find the actual
   error when you only have the task id.
3. Check the worktree: `git -C <worktree_path> log --oneline -3`.
4. If the task is fundamentally stuck, cancel or mark it blocked and create a clearer replacement.
5. Add a failure limit to the planner prompt: count recent failed runs with
   `animus workflow list --subject-id <ID>` and skip the subject after three. Do
   not use `consecutive_dispatch_failures`; the CLI never sets it.

## Parallel Agents Cause Merge Conflicts

Mitigations:

1. Use a rebase-and-retry workflow if the project defines one.
2. Reduce `pool_size` to 1 for conflict-heavy repos.
3. Split broad tasks into smaller subjects that touch fewer shared files.
