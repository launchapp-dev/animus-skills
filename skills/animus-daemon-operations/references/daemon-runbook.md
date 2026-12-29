# Daemon Operations Runbook

The Animus daemon dispatches queued subjects, supervises workflow runs, manages
agent processes, runs schedules, and coordinates installed provider, subject,
workflow_runner, queue, transport, trigger, and log-storage plugins.

## Preflight

The daemon runs plugin preflight on every startup and refuses to start when a
required role is unsatisfied: at least one provider,
`at_least_one_subject_backend` (any installed `subject_backend` plugin — as
of v0.5.20 specific kinds are no longer hard-coded), `workflow_runner`,
`queue`, and `config_source` (required since v0.6.0 — the kernel sources its
workflow config exclusively from this plugin).

Run `animus daemon preflight` and read each failing role's reason. For
missing plugins, choose the applicable installation path and rerun preflight.

- With a manifest, review `animus.toml` and the plugin lock before running
  `animus install`. It installs the declared plugins in `~/.animus/plugins/`.
  Interactive installs can trust new publishers without asking and allow
  reserved provider names.
- Without a manifest, use `animus plugin install-defaults` for the active
  flavor's required set. `--include-recommended` adds recommended extras.

`animus install --locked` with a project lock installs into
`<project>/.animus/plugins/` instead, which daemon plugin discovery skips;
verify all executables there before opting in with
`ANIMUS_PLUGIN_PATH="$PWD/.animus/plugins"`.

Preflight behavior:

- When more than one role is missing, the failure output prints per-role
  `animus plugin install ...` commands plus the single composed fix
  (`animus plugin install-defaults --flavor default --yes`).
- Non-fatal WARNING when the installed `workflow_runner` plugin is below the
  skill payload floor (v0.4.2) — such a runner silently ignores phase skills.
  Fix with `animus plugin update --name animus-workflow-runner-default --yes`.
- Preflight also starts the installed queue and workflow runner, and fails when
  the queue lacks fenced leases or the runner lacks execution fences (the
  `missing` entry carries a `reason`). `install-defaults` and
  `--auto-install` skip plugins that are already installed, so run the printed
  fix. CLI 0.6.x must stay on queue v0.3.3.

  ```bash
  animus plugin install launchapp-dev/animus-queue-default@v0.4.0 --force
  animus plugin install launchapp-dev/animus-workflow-runner-default@v0.4.74 --force
  ```

- Exit codes: `0` all roles satisfied, `2` a role is missing or unsuitable (fix
  command in the error message), `1` transient discovery failure.

Useful startup flags:

- `--auto-install` — install missing recommended default plugins before continuing.
- `--skip-preflight` bypasses readiness checks. Keep preflight enabled.
  If runner discovery fails, including after startup, rc.55 can fall back
  to an unchecked runner from the project's `.animus/plugins/` directory.

## Starting the Daemon

### Background (default)

```bash
animus daemon start
animus daemon start --pool-size 5
```

`animus daemon start` **always** detaches: it spawns the daemon as a
background process, prints the daemon pid and the background log path
(`~/.animus/<repo-scope>/daemon/daemon.log`), and returns. Starting while a
daemon is already running reports the running pid instead of failing, but it
ignores the flags you passed and **clears `daemon pause`**, so dispatch
resumes. Use `daemon restart` to apply flags. The legacy `--autonomous` flag was removed — `daemon start` now
errors on it as an unknown argument.

The daemon dispatches explicit queue entries, due schedules and triggers.
It never scans
the subject backend for Ready subjects, and a `ready` status alone does not
cause pickup.

Scheduler/start options:

- `--pool-size N` (alias `--max-agents`) — max concurrent agent workflows.
- `--interval-secs N` — fallback heartbeat (see below), not dispatch latency.
- `--startup-cleanup true|false` — run cleanup before scheduling (default true).
- `--reconcile-stale true|false` — recover stale in-progress tasks/runs on startup (default true). This is also the interrupted-run recovery path. Runner liveness checks are reboot-safe: per-process start-times distinguish a live runner from a reused PID after reboot (v0.6.32).
- `--stale-threshold-hours N` — flag stale in-progress work.
- `--max-tasks-per-tick N` — max new workflows to dispatch per scheduler pass.
- `--phase-timeout-secs N` — kill a workflow runner process that runs longer than N seconds. It covers the whole run, not one phase; without it there is no limit. Pass it on every `start`/`restart`/`run`: in rc.55 the value saved by `daemon config` is never applied.
- `--auto-install` / `--skip-preflight` — preflight controls (above).

The old `--auto-merge` / `--auto-pr` / `--auto-commit-before-merge` /
`--auto-prune-worktrees-after-merge` / `--idle-timeout-secs` flags were
removed. Git automation (commit / push / PR / merge) is now expressed as
`command:` phases running `git` / `gh` in the workflow — `post_success.merge`
was removed and now fails to parse.

### Restart

```bash
animus daemon restart
animus daemon restart --shutdown-timeout-secs 120 --pool-size 5
```

Gracefully stops the running daemon, then starts it again detached. If the
daemon is not running, it just starts. Accepts every `daemon start` flag.
`--pool-size`, `--interval-secs`, `--max-tasks-per-tick` and
`--stale-threshold-hours` are saved and reused when omitted. Pass
`--phase-timeout-secs`, `--startup-cleanup`, `--reconcile-stale` and
any required preflight overrides again each time. Keep preflight enabled
for normal operation.
`--shutdown-timeout-secs` (max seconds to wait for in-flight agents before
force-stopping the old daemon) defaults to **60**.

### Foreground mode (dev/debug)

```bash
animus daemon run --pool-size 2
animus daemon run --once
```

`animus daemon run` runs in the current foreground process (Ctrl-C to stop);
`--once` runs a single scheduler tick and exits. Use it for startup failures
and plugin preflight debugging.

## Event-Driven Scheduler

The daemon main loop is event-driven, not polling. A dispatch pass runs on:

1. **`daemon/nudge` control messages** — sent fire-and-forget by
   `animus subject create/update/status` and `animus queue enqueue/release`
   (and their MCP equivalents); also fires on workflow/phase completion
   events and workflow-config hot-reloads. Pickup is typically sub-second.
2. **Cron deadlines** — the loop sleeps until the next compiled `schedules:`
   occurrence, so cron fires on time. Schedules can be owner-scoped
   (v0.6.22+): an owned schedule dispatches under its owning user's Actor.
3. **Fallback heartbeat (`interval_secs`)** — the maximum sleep when no event
   arrives. It bounds pickup of out-of-band state edits made without the
   CLI/MCP and paces heavier housekeeping legs (zombie/stale reconciliation),
   which run at most once per heartbeat period.

See `docs/reference/configuration.md#scheduler-wake-model`.

## Pool Size Guidance

Queued work runs at most `min(pool_size, 5)` workflows at once. The 5 is a
fixed kernel limit in 0.7, so a larger `pool_size` does not drain the queue
faster. Schedule and trigger runs start outside the queue but use the same
pool, up to `ANIMUS_WORKFLOW_CONCURRENCY_MAX` (default 10) in total.

- `pool_size=2`: minimal; one long run leaves a single slot for everything else.
- `pool_size=5`: full queue concurrency when no schedule or trigger run is active.
- `pool_size=8`: still five queued workflows, with three more slots for schedule
  and trigger runs. Needs enough provider API quota.

If the queue has more pending work than open slots, entries remain pending
until capacity frees.

## Monitoring

In rc.55, `animus --json daemon agents` and `animus.daemon.agents` return
a placeholder `agents: []` over the daemon connection. Offline they fall
back to an `active_agents` count. Plain `animus daemon agents` uses the
count even when connected. Check `animus workflow list` and `animus status`
before concluding the pool is idle.

### Observe (front-door)

```bash
animus daemon observe                       # data-source matrix + last ~20 merged lines
animus daemon observe --follow              # live: delegates to daemon stream --pretty
animus daemon observe --since 2h            # merged events + logs window, source-labeled
animus daemon observe --source events --limit 50
animus daemon observe --workflow wf-abc --since 1d
animus daemon observe --json
```

`daemon observe` is a router over the existing `events` / `logs` / `stream`
surfaces — start here when you don't know which surface to reach for.
`--follow` cannot be combined with `--since` or a non-stream `--source`.

### Status

```bash
animus daemon status
animus daemon status --json
```

`daemon status` prints only the status word. While the daemon is reachable,
`--json` adds pid, uptime, version, `runtime_paused` / `paused_at`,
`dispatch_paused` and `daily_cap_exceeded`; offline, `data` is a plain string.
For pool and queue numbers use `animus status`, `animus daemon config` and
`animus queue stats`.

### Health

```bash
animus daemon health
```

Human output prints `status: <word>`, then a verdict: `healthy: true`,
`healthy: true (paused)` (a paused runtime is deliberate, not a failure), or
`healthy: false` (daemon down/crashed, critical subsystem failing, or any
plugin unhealthy — including supervisor-disabled plugins). With the daemon down
it prints only `status: stopped`. Also reports:

- `runtime_paused` (+ `paused_at`) — distinguish paused from stuck.
- One row per plugin from the live status registry, with supervisor state:
  a plugin disabled by the restart supervisor (default budget: 3 restarts in
  60s, then 5-minute cooldown) shows restart count and `cooldown until <ts>`.
- `budget_enforcement: {enabled, last_sweep_at}` plus a breaches-in-last-24h
  rollup with the worst offender. Repeated CLI cost reports can log the
  same breach again. Compare run IDs and limits with `animus cost decisions`.

### Metrics

`animus daemon metrics` is a subcommand group:

```bash
animus daemon metrics                       # live counters/gauges/histograms
animus daemon metrics --watch --interval-secs 5 --pretty
animus daemon metrics status                # telemetry opt-in state, install id, buffer
animus daemon metrics enable
animus daemon metrics disable
animus daemon metrics flush
animus daemon metrics cleanup
```

Bare `daemon metrics` works offline: with no daemon it prints
`daemon not running; live metrics unavailable` plus the telemetry summary and
exits 0. Only `--watch` still requires a running daemon. The telemetry verbs
(folded in from the removed top-level `animus metrics` group) always work
offline.

### Events

```bash
animus daemon events --limit 50             # one-shot: print and exit
animus daemon events --follow               # stream until Ctrl-C
animus daemon events --all-projects         # drop the current-project scope
```

`daemon events` is one-shot by default; `--follow` opts into streaming.
Output is scoped to the current project root by default — pass
`--all-projects` for the fleet-wide view across every project root on this
host.
Use events for a lower-volume audit trail.

### Logs

```bash
animus daemon logs --limit 100
animus logs tail --level info --since 1h --limit 100
```

`animus logs tail` reads the active log storage backend, falling back to the
in-tree structured event log when no log-storage plugin is installed.

### Live Structured Log Streaming

`animus daemon stream` is the full-fidelity live view. It merges daemon,
workflow, and run events into one stream with fields such as `ts`, `level`,
`cat`, `workflow_id`, `run_id`, `phase`, `msg`, and `data`. Neither
`daemon stream` nor `daemon events --follow` loses records across log
rotation.

```bash
animus daemon stream --pretty
animus daemon stream --cat phase --level warn
animus daemon stream --workflow wf-abc123 --tail 50
animus daemon stream --run run-xyz789 --no-follow
animus daemon stream --cat llm | jq -r '.data.tokens'
```

Filters:

- `--cat <prefix>` — category prefix. Common: `llm`, `phase`, `schedule`, `queue`, `runner`, `daemon`, `agent`, `task`.
- `--level <debug|info|warn|error>` — minimum level.
- `--workflow <id-or-ref>` — narrow to one workflow id or ref.
- `--run <id>` — narrow to one run.
- `--tail <n>` — replay recent entries before following.
- `--no-follow` — print the tail and exit.
- `--pretty` — colorized human output. Omit for raw JSONL.
- `--full` — with `--pretty`, render full message bodies (LLM output, command stdout) as formatted markdown instead of truncated previews.

There is no `--phase` flag in the current CLI; filter phase entries with
`--cat phase` and pipe JSON to `jq` when needed.

## Useful Stream Patterns

```bash
animus daemon stream --cat schedule --pretty
animus daemon stream --cat phase --level info --pretty
animus daemon stream --cat llm --pretty
animus daemon stream --level error --pretty
```

```bash
animus daemon stream --cat phase --tail 1000 --no-follow \
  | jq -r 'select(.data.verdict) | "\(.ts) \(.workflow_id) \(.phase) -> \(.data.verdict)"'
```

## Stream vs Other Surfaces

| Tool | Use |
|------|-----|
| `animus daemon observe` | Front-door: routes to the right surface; merged recent window |
| `animus daemon stream` | Full-fidelity live view across daemon, workflows, and runs |
| `animus daemon events` | Coarse audit trail (one-shot; `--follow` to stream) |
| `animus daemon logs` | Snapshot of structured log entries (`logs/events.jsonl`), not raw daemon stdout |
| `animus logs tail` | Active log-storage backend |
| `animus events tail` | Workflow lifecycle events (phase/workflow started/completed/failed) |
| `animus output monitor --run-id <id>` | Snapshot of one run's persisted output |
| `animus output read --run-id <id>` | One-shot dump of a finished run |

## Stopping

```bash
animus daemon stop
animus daemon stop --shutdown-timeout-secs 120
```

## Persistent Config

```bash
animus daemon config
animus daemon config --pool-size 3 --interval-secs 60
animus daemon config --max-daily-usd 50 --silent-threshold-mins 20
```

Hot-reloaded settings: `--pool-size`, `--interval-secs`,
`--max-tasks-per-tick`, `--stale-threshold-hours`,
plus notification config (`--notification-config-json` /
`--notification-config-file` / `--clear-notification-config`). Two fleet
knobs: `--max-daily-usd` (rolling-24h fleet cost cap; pass `0` to clear) and
`--silent-threshold-mins` (default 20). There is no `--auto-run-ready`; the
old `--auto-merge` / `--auto-pr` knobs were removed.

Queue dispatch takes the smaller of the configured pool size and the
recorded startup size when both are set. A decrease applies on the next
tick, and you can raise it again up to the startup size. Restart to exceed
that size. For example, a daemon started with three slots can go from
three to one and back to three live. Four needs a restart. Pass any
required `--phase-timeout-secs` again on restart.

The fleet cap can also be set in workflow YAML as
`daemon.budget.max_cost_usd_per_day`. The `daemon config` value wins, and `0`
means "no cap" even when the YAML sets one.

The daemon's persistent config lives at
`~/.animus/<repo-scope>/daemon/pm-config.json` and is hot-reloaded once per
tick. The base *workflow* config is served by the resident `config_source`
plugin host (one warm process per project root since v0.6.7; the role is
required at preflight since v0.6.0).

MCP names:

| Tool | Purpose |
|------|---------|
| `animus.daemon.start` | Start the daemon (always detached) |
| `animus.daemon.stop` | Stop the daemon |
| `animus.daemon.status` | Basic running/stopped check |
| `animus.daemon.health` | Detailed health metrics (carries the `healthy` verdict) |
| `animus.daemon.observe` | Merged events+logs window or single-source route (non-streaming) |
| `animus.daemon.events` | Recent daemon events |
| `animus.daemon.logs` | Read structured daemon log entries |
| `animus.daemon.agents` | Placeholder: returns an empty list while the daemon runs. Use `animus status` or `animus.workflow.list` |
| `animus.daemon.config` | Read daemon config |
| `animus.daemon.config-set` | Update daemon config |
| `animus.daemon.pause` | Pause dispatch |
| `animus.daemon.resume` | Resume dispatch |
| `animus.budget.get` | Fleet budget posture: daily cap, rolling-24h spend, headroom, exceeded/dispatch-paused flags (v0.7+) |
| `animus.budget.set` | Set/clear the fleet daily cap (`max_daily_usd`, `clear`) (v0.7+) |

`daemon stream`, `clear-logs`, `preflight`, and `restart` are CLI surfaces,
not MCP daemon tools on the local serve surface (the portal additionally
exposes `daemon_metrics`).

**Budget breach behavior (v0.7+):** a latched fleet daily-cap breach flips
daemon health **Healthy → Degraded** and surfaces `dispatch_paused` /
`daily_cap_exceeded` in `daemon status --json` and `daemon health` (CLI and
MCP). Human `animus daemon health` also prints a `dispatch: PAUSED` line;
human `daemon status` and `animus status` do not. `healthy` stays `true` while
Degraded, so check `dispatch_paused` before diagnosing an idle daemon.

**Restart recovery (v0.6.27+):** with a durable `workflow_journal` backend
installed, boot reconciliation can resume eligible in-flight runs after a
restart/redeploy (kill-switch `ANIMUS_DAEMON_DISABLE_JOURNAL_RESUME=1`). With
the in-tree SQLite journal, only a run whose current phase recorded a provider
session or kept its environment is recovered; the others are cancelled. A
recovered run can be left `paused`: continue it with
`animus workflow resume --id <WF-ID>`.
For rc.52 remote execution, inspect durable handles before assuming a missing
local PID means the run died. Broker startup can adopt an exact Ready lease
claimed by a Running checkpoint. Unclaimed complete handles are torn down;
failed cleanup remains retryable. Whole-run remote sessions use checkpoint
bindings and can reattach independently of a broker lease.

The daemon also sweeps confirmed terminal handles after a grace period; it
does not need a restart for every cleanup. Restart is neither workflow
cancellation nor proof a provider service was removed. After maintenance,
verify journal progress, handle ownership, and the actual node image/runtime
as appropriate. See [node lifecycle and cleanup](../../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
and the [Portal procedure](../../animus-portal-operations/references/remote-nodes.md).

## Kill-Switches

Operator escape hatches; all require a daemon restart to take effect:

- `ANIMUS_DAEMON_DISABLE_TRIGGERS=1` — skip the trigger plugin supervisor.
- `ANIMUS_DAEMON_DISABLE_SUBJECT_PLUGINS=1` — skip subject plugin discovery.
- `ANIMUS_DAEMON_DISABLE_LOG_STORAGE_PLUGIN=1` — force the in-tree log backend.
- `ANIMUS_DAEMON_DISABLE_BUDGET_ENFORCEMENT=1` — skip the budget-cap
  enforcement housekeeping leg (no auto-pause/fail of breaching workflows);
  `daemon health` and `animus status` still report the leg as disabled. It
  also turns off the fleet daily cap's dispatch pause.

## Architecture

Animus resolves a project root, loads repo-scoped runtime state under
`~/.animus/<repo-scope>/`, manages the queue via the installed queue plugin,
and dispatches workflow phases through the installed workflow_runner and
provider plugins.

## Common Issues

### Missing plugins

```bash
animus daemon preflight
animus plugin install-defaults --flavor default --yes
```

If the web UI is needed:

```bash
animus plugin install-defaults --include-transports
```

`install-defaults` skips transports that are already installed. Old ones serve a
dashboard whose API calls fail; see the Web UI section of `animus-observability`
for the pinned versions.

### Claude Code environment variables

When starting the daemon from inside Claude Code, embedded-session environment
variables may be inherited. Current Animus strips the known Claude guard vars at
spawn points. On older builds:

```bash
env -u CLAUDECODE -u CLAUDE_CODE_SESSION_ACCESS_TOKEN animus daemon start
```

### Daemon crashes

```bash
tail -n 100 ~/.animus/<repo-scope>/daemon/daemon.log   # raw stdout/stderr: panics, startup errors
animus daemon logs --limit 100
animus logs tail --level error --since 1h
animus daemon stream --level error --pretty
```

Common causes:

- Missing or unhealthy required-role plugins.
- Disk full from accumulated worktrees or logs.
- Lock file contention.

### Stale Lock

If the daemon won't start ("daemon already running") but no daemon is actually
running, a stale pid/lock file is blocking it:

```bash
animus daemon status         # confirm whether one is really running
animus doctor --fix          # cleans stale daemon pid/lock files
```

### Stuck plugins / process leaks

The `animus runner` group was removed. Provider health lives in
`animus plugin status` (per-plugin pid, state, restart count,
`disabled_by_supervisor`, `cooldown_until`). Its `provider_plugins_healthy`
flag only means that at least one provider binary is installed.
Orphaned-CLI-process detection moved into `animus doctor`:

```bash
animus plugin status
animus doctor
animus doctor --fix          # prunes stale cli-tracker entries for exited processes
animus doctor --check orphan_cli_processes        # scoped: just the orphan check
animus doctor --check orphan_cli_processes --fix  # scoped detect + prune
```

Live tracked PIDs get a manual `kill` suggestion instead of automatic cleanup
(the tracker is global across projects).

Plugin handshake failures capture the plugin's stderr, so a crashing plugin's
own error output lands in the failure message instead of a bare
"handshake failed"; transient (re)spawn failures self-retry (v0.6.33).
