---
name: animus-observability
description: Gather and correlate Animus runtime evidence from status, health, metrics, structured streams, logs, run output, decisions, artifacts, plugin state, and trigger events. Use when determining what happened or whether the system is ready; use animus-daemon-operations to change daemon lifecycle and animus-troubleshooting to choose a repair.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Observability

Use this skill when the user asks what Animus is doing, why a run failed, how
to inspect logs or artifacts, or how to open the web UI.

## Fast Triage

```bash
animus status
animus status --failures 10
animus daemon health
animus daemon observe
animus daemon observe --since 1h
animus history recent --limit 20
animus queue stats
```

- `animus status` is the unified dashboard. `--failures <N>` sets how many
  recent workflow failures to list (default 3; applies to human and `--json`
  output). It also shows a Budget section: enforcement state, active breach
  count, and the worst offender.
- `animus daemon health` prints `status: <word>`, then a verdict —
  `healthy: true`, `healthy: true (paused)`, or `healthy: false` — then
  `runtime_paused`, per-plugin supervisor state (restart counts, cooldown-until), and a
  `budget_enforcement: {enabled, last_sweep_at}` line with a 24h breach
  rollup. CLI cost reports can append duplicate breach records. Check
  `animus cost decisions --since 24h` and compare run IDs and limits
  before counting distinct incidents.
- On rc.55 the connected `animus --json daemon agents` and
  `animus.daemon.agents` return a placeholder empty list. Offline they
  return an `active_agents` count. Use `animus workflow list` and
  `animus status` to check activity.
- `animus daemon observe` is the observability front-door: bare prints a
  data-source matrix plus the last ~20 merged event+log lines.

If the daemon cannot start, inspect readiness first.

```bash
animus daemon preflight
```

A role with a `reason` may have an incompatible plugin. For example, the
default queue needs v0.4.0 or later for fenced leases. For authorized
repairs see [plugin operations](../animus-plugin-operations/SKILL.md).

## Observe Front-Door

```bash
animus daemon observe                        # matrix + recent merged tail
animus daemon observe --follow               # live; delegates to daemon stream --pretty
animus daemon observe --since 2h             # merged events + logs, source-labeled
animus daemon observe --source logs --limit 50
animus daemon observe --source events --since 1d
animus daemon observe --workflow wf-abc --since 1d
animus daemon observe --json
```

`--source <logs|events|stream|workflow>` routes to one existing surface;
`--follow` cannot combine with `--since` or a non-stream `--source`. Every
branch reuses the existing `daemon events` / `daemon logs` / `daemon stream`
readers. MCP: `animus.daemon.observe` (non-streaming; works offline).

## Daemon Views

```bash
animus daemon status
animus daemon health
animus daemon events --limit 50              # one-shot by default
animus daemon events --follow                # opt into streaming
animus daemon logs --limit 100
animus daemon metrics --pretty               # live counters; offline-tolerant
animus daemon metrics --watch --interval-secs 5 --pretty
animus daemon metrics status                 # telemetry opt-in state
```

`animus daemon metrics` is now a subcommand group: bare invocation is the
live display (with no daemon it prints an offline telemetry summary and exits
0; only `--watch` requires a running daemon), and the telemetry verbs are
`daemon metrics {status,enable,disable,flush,cleanup}` (folded in from the
removed top-level `animus metrics`). `daemon metrics` and `daemon observe`
are CLI surfaces; only `observe` has an MCP counterpart.

## Live Stream

```bash
animus daemon stream --pretty
animus daemon stream --cat phase --level warn --pretty
animus daemon stream --workflow wf-abc --tail 100 --pretty
animus daemon stream --run run-xyz --no-follow
```

Stream flags:

- `--cat <prefix>` filters categories such as `llm`, `phase`, `schedule`, `queue`, `runner`, `daemon`, `agent`, or `task`.
- `--level <debug|info|warn|error>` sets minimum level.
- `--workflow <id-or-ref>` narrows to one workflow.
- `--run <id>` narrows to one run.
- `--tail <n>` replays recent entries before following.
- `--no-follow` prints recent entries and exits.
- `--pretty` renders human-readable output instead of raw JSONL.
- `--full` (with `--pretty`) renders full message bodies instead of truncated previews.

There is no `--phase` stream flag; use `--cat phase` and filter JSON when
needed. `daemon stream` and `daemon events --follow` no longer lose records
across log rotation.

## Workflow Lifecycle Events

```bash
animus events tail
animus events tail --workflow-id wf-abc --since 5m --json
```

Subscribes to `workflow/events` and renders `phase_started`,
`phase_completed`, `workflow_completed`, `workflow_failed`. A `--workflow-id`
stream closes only on `workflow_completed` or `workflow_failed`, so bound the
wait in scripts; otherwise it follows until Ctrl-C. `--since` is a client-side rewind filter (the daemon
does not buffer history).

## Logs

```bash
animus logs tail --level info --since 1h --limit 100
animus logs tail --plugin animus-provider-codex --level debug --since 15m
```

`animus logs tail` reads the active `log_storage_backend` plugin. When none is
installed, or the daemon is down, it reads the in-tree `events.jsonl` log. Set
`ANIMUS_DAEMON_DISABLE_LOG_STORAGE_PLUGIN=1` only to force that fallback.

MCP: `animus.logs.tail`.

## Run Output, Decisions, and Artifacts

```bash
animus output read --run-id <run-id>
animus output read --workflow-id <workflow-id>     # resolves the latest run
animus output read --workflow-id <workflow-id> --phase implement   # one phase's transcript
animus output decisions --run-id <run-id>
animus output decisions --workflow-id <workflow-id>
animus output monitor --run-id <run-id>
animus output jsonl --run-id <run-id>
animus output jsonl --run-id <run-id> --entries
animus output phase-outputs --workflow-id <workflow-id>
animus output phase-outputs --workflow-id <workflow-id> --phase-id test
animus output artifacts --execution-id <execution-id>
animus output download --execution-id <execution-id> --artifact-id <artifact-id>   # JSON with a bytes array; writes no file
animus output cli --run-id <run-id>
```

- `output read` replaced `output run` (alias removed). Both `output read` and
  `output decisions` accept `--run-id` or `--workflow-id` (latest run for that
  workflow; clear error when none or ambiguous).
- `output monitor` is a one-shot snapshot; for live output use
  `animus daemon stream --run <run-id> --pretty`. Standard run events carry no
  `task_id` or `phase_id`, so its `--task-id` / `--phase-id` filters drop them.
- `output decisions` reads the per-run LLM decision log
  (`runs/<run_id>/decisions.jsonl`: session header, prompts, tool
  calls/results, errors). Distinct from `animus workflow decisions`, which
  shows phase-advance decision history (advance/skip/rework verdicts) stored
  on workflow state.
- `output phase-outputs` renders one human block per phase (verdict, reason,
  commit) plus a Skills section — requested vs applied (source scope +
  contribution kinds) vs missing — so attached skills are verifiably applied;
  `--json` carries the raw outputs including persisted skill records.

## Forensic Chain from History

History records carry a `run_id` when resolvable, so a task id pivots into
run forensics:

```bash
animus history task --task-id TASK-001
animus history search --since 7d --status failed
animus output read --run-id <run-id-from-history>
animus output decisions --run-id <run-id-from-history>
```

`history search --since` takes a relative window (`7d`, `12h`, `30m`);
RFC3339 `--started-after` / `--started-before` remain, and `--since`
conflicts with `--started-after`.

The workflow journal populates `subject_id` for every run (v0.6.30+,
including dynamic/BaaS kinds), so journal-backed views can always pivot from
a run back to its subject.

MCP output tools include `animus.output.run`, `monitor`, `jsonl`,
`artifacts`, and `phase-outputs`. The MCP reference also exposes
`animus.output.tail`; the current CLI tree does not have a matching
`animus output tail` command.

## Plugin and Provider Health

The `animus runner` group (and `animus.runner.*` MCP tools) was removed.

```bash
animus plugin status
animus plugin status --json
animus doctor
animus doctor --fix
```

- `animus plugin status` shows per-plugin runtime status (pid, state, last
  RPC, restart count, last error) plus supervisor fields
  (`disabled_by_supervisor`, `cooldown_until`), a `providers` array with
  per-provider install state, and `provider_plugins_healthy`, which only means
  that at least one provider binary is installed. For real health, read each
  provider's state and last error and run `animus plugin ping --name <provider>`.
- `animus doctor --fix` absorbed orphaned-CLI-process detection: it prunes
  stale cli-tracker entries for exited processes; live tracked PIDs get a
  manual `kill` suggestion.
- Plugin handshake failures capture the plugin's stderr into the failure
  message, and transient (re)spawn failures self-retry (v0.6.33) — check
  the reported `last error` before assuming a plugin binary is broken.

## Remote execution evidence

Record parent kernel, runner, environment-plugin, and node-image/runtime
identities separately. A healthy parent or a manifest digest does not prove
that a remote node runs the expected kernel. Treat an unavailable deployment
source revision as unknown, not as the latest repository revision.

For a run, correlate journal status/progress, phase checkpoint bindings,
`workflow-environments/<run_id>.json` when brokered, provider service, and
publication/cleanup receipts. Whole-run remote sessions can keep running
without a local runner PID. Broker acquisition is keyed by run ID.

With authorized host management access, `animus environment list/get` adds
provider inventory. Railway 0.4.33 returns null run/image fields and computes
`orphan` from deployment state; it is not an ownership verdict. Plugin status
may report non-provider plugins as `discovered` without a PID; use run/node
evidence before diagnosing them as dead.

Portal MCP has a separate live catalogue; do not invent flat environment
tools from the dotted local names. Use the
[Portal node procedure](../animus-portal-operations/references/remote-nodes.md)
for access and version checks, and [node lifecycle and cleanup](../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
to interpret retained handles and cleanup results. An inspection request
does not require a provisioning or destructive canary.

## Web UI

`animus web` is plugin-backed. Install transports first:

```bash
animus plugin install-defaults --include-transports
animus web serve --open
animus web open --path /runs
animus web open --url http://127.0.0.1:8082
```

`web serve`, and `web open` without `--url`, run in the foreground until
Ctrl-C. Default ports: HTTP 8080, GraphQL 8081, web UI 8082. All three answer
only loopback `Host`/`Origin` values (403 otherwise).

`install-defaults` skips transports that are already installed, and old ones
serve a dashboard whose API calls fail. Replace them:

```bash
animus plugin install animus-ecosystem/animus-transport-http@v0.2.4 --force
animus plugin install animus-ecosystem/animus-transport-graphql@v0.2.4 --force
animus plugin install launchapp-dev/animus-web-ui@v0.1.3 --force
```

There is no in-tree web server after the transport/UI plugin extraction.

## Triggers

```bash
animus trigger list
animus trigger fire <trigger-id> --payload '{"action":"test"}'
```

Use `trigger fire` to test webhook or GitHub webhook triggers without an
external HTTP request. It queues the event directly; the daemon dispatches it
on the next scheduler pass.

## Exit Codes

All commands use typed exit codes: internal error 1, invalid input 2, not-found
3, conflict 4, unavailable (daemon down / missing plugin / network) 5.
`animus doctor` exits 5 while any check still fails.
`animus workflow config validate` exits 0 even when the config is invalid; gate
on `animus --json workflow config validate | jq -e '.data.valid'`.

## Trigger-Event Subjects (Portal only)

Every trigger delivery — schedules, `triggers:` blocks, webhooks — writes a
`trigger_event` subject (status `done`, delivery metadata in the `custom`
bag). "Did my trigger fire?" is answerable from the board or
`animus subject list --kind trigger_event` / `list_subjects` with
`kind: "trigger_event"` — no log spelunking. Events are pruned past 30 days
beyond the newest 2000.
