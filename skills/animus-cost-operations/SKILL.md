---
name: animus-cost-operations
description: Inspect Animus token and USD spend, attribute cost to providers, models, runs, or phases, and operate workflow and fleet budget caps. Use for cost reports, `budget:` blocks, breach diagnosis, paused-for-budget workflows, or `animus cost` commands; use animus-model-operations for model readiness or routing unrelated to spend.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Cost Operations

The `animus cost` surface (v0.5.5+) reports token + USD spend per workflow
run, and the daemon enforces declared `budget:` caps on its housekeeping
sweep. Cost state lives at the scoped root
(`~/.animus/<repo-scope>/cost-state.v1.json`); budget breaches append to the
scoped fleet log `~/.animus/<repo-scope>/decisions.jsonl`.

## CLI Commands

In rc.55, `animus cost summary`, `cost workflow`, `cost top` and `cost trends`
refresh costs and can append another fleet record for each existing breach.
For a read-only breach check use `animus cost decisions --since 24h`.
Repeated records can inflate the 24-hour count without additional pauses
or notifications.

```bash
animus cost summary                       # aggregate spend, default --since 24h
animus cost summary --since 7d --top 10   # window: 30m/12h/7d/2w; top-spender cap (default 5)
animus cost summary --lifetime            # report each touched run's full lifetime spend, not just the window slice
animus cost summary --by provider         # in-window spend grouped by tool, with %
animus cost summary --by model            # grouped by model id
animus cost summary --by task             # grouped by the subject/task each run was for

animus cost workflow <WORKFLOW_RUN_ID>            # per-phase breakdown for one run
animus cost workflow <WORKFLOW_RUN_ID> --by provider|model|phase

animus cost top                           # rank runs by --by tokens|cost (default cost), --limit N (default 10)
animus cost top --by model                # cross-run model leaderboard (tokens, USD, %)
animus cost top --by provider             # cross-run provider leaderboard

animus cost trends --window day|week|month --n 30  # bucketed totals (workflow-level only)
animus cost conversation <CONVERSATION_ID>         # spend for one chat conversation (v0.5.10)
animus cost decisions [--since <DURATION>]         # recorded budget-cap breaches from the scoped breach log
```

`cost workflow` takes the workflow RUN id (the per-run identifier that
`cost summary`/`top` rows carry), not a workflow definition id.

Typed exit codes (v0.5.13+): invalid input = 2, not-found = 3,
unavailable = 5. `--json` envelope schemas include `animus.cost.summary.v1`,
`animus.cost.workflow.v1`, `animus.cost.top.v1`, `animus.cost.trends.v1`,
`animus.cost.conversation.v1`, `animus.cost.decisions.v1`, and the grouped
views `animus.cost.summary.breakdown.v1`, `animus.cost.summary.task.v1`,
`animus.cost.workflow.breakdown.v1`, `animus.cost.top.models.v1`.

### Attribution caveats

- Grouped views attribute **live** workflows only. Archived `history` rows
  keep workflow-level totals but no per-phase provider/model detail: they
  are excluded from `cost summary --by`, fold into `unknown` in
  `cost top --by model`, and `cost workflow --by` is rejected for archived
  runs.
- Phases with no `(provider, model)` attribution fold into an `unknown`
  bucket rather than being dropped. When `unknown` exceeds **20%** of
  grouped cost, the grouped views print a one-line attribution-honesty hint
  ("N% of spend lacks model attribution; provider plugins must report
  model_id"). Fix at the plugin: emit `model_id` on metadata frames.
- `cost trends` is intentionally workflow-level only — buckets are built
  from workflow-level totals (including history) and are not split by
  provider/model.
- Text output marks an estimated cost with a trailing `(est.)` (the USD
  was derived from token counts and a price table, not a provider-reported
  figure).
- Conversation attribution (v0.6.31): `animus queue enqueue` stamps
  `ANIMUS_CONVERSATION_ID` from its process environment into the dispatch
  input. `animus cost conversation <id>` reports only the chat's own messages;
  use `animus cost workflow <WORKFLOW_RUN_ID>` for the run's spend.
- Rate matching (v0.6.31) strips OpenRouter-style `<provider>/` prefixes
  before price-table lookup — e.g. `openai/gpt-5.5` matches the `gpt-5.5`
  rate and gets labeled-estimated costs instead of falling to `unknown`.

## Budget caps in workflow YAML

`budget:` declares cost ceilings at the workflow level (whole run) or
inline on a rich phase entry (one phase; resets per rework attempt). The
workflow-level cap is authoritative even if a phase declares a higher one.

```yaml
workflows:
  - id: expensive-flow
    name: Expensive Flow
    phases:
      - exploration:
          budget:
            max_tokens: 100000
            max_cost_usd: 1.00
            on_exceed: fail
      - implementation
    budget:
      max_tokens: 1000000
      max_cost_usd: 5.00
      on_exceed: pause
```

Write token caps without underscores: YAML reads `100_000` as a string and the
config does not compile.

Fields: `max_tokens` (input + output + reasoning; cache reads/writes
tracked but excluded), `max_cost_usd` (cents precision), `on_exceed:
pause|fail|warn` (default `pause`). At least one cap is required; both
must be > 0.

The daemon checks reported usage on its housekeeping sweep (default heartbeat
5 seconds). Usage reporting can lag, so a cap cannot guarantee a hard ceiling.
On a new breach, `pause` pauses the workflow, `fail` fails the phase terminally,
and `warn` records the breach and notifies. Without a daemon, cost reports can
record breaches but cannot pause work.

### Resuming and reworking phases in rc.55

- **An unchanged workflow cap can stay silent or pause again.** The daemon
  checks the decision logs linked by current phase checkpoints. Advancing
  normally keeps the earlier breach visible and suppresses another pause for
  that cap. Rerunning the phase that recorded it can replace its checkpoint
  with a new run ID. If the marker is no longer visible and measured spend
  exceeds the cap, the daemon can pause again. Phase caps reset per attempt.
- **Rework can split one workflow's spend across several rows.** Only the
  current attempt counts toward that workflow's cap. Runner 0.4.74 uses
  `wf-` run IDs. The scanner can count an earlier attempt under a separate
  workflow ID, so aggregate and fleet daily totals can include both attempts.
  Unmapped attempts without that prefix can disappear from totals entirely.
  Reconcile attempt logs with provider usage before increasing a budget.
- Bound rework with `phases.<target>.retry.max_attempts` (default 3).
  The step-level `max_rework_attempts` has no effect. Use provider-side
  limits when a hard ceiling matters.

## Fleet daily cap (`animus daemon config --max-daily-usd`)

Set an optional fleet limit with `animus daemon config --max-daily-usd <USD>`.
The daemon reloads it live and checks estimated spend over the last 24 hours.
When the limit is exceeded, `dispatch_paused` stops new dispatches. Existing
runs can keep spending. Dispatch resumes when the estimate drops below the
limit. While paused, `animus daemon health` reports Degraded and can still
show `healthy: true`. Check `dispatch_paused`, `daily_cap_exceeded` and
`budget_enforcement.daily_cap`.

The daily estimate uses workflow totals for recently active or completed
runs. It can include older spend from long-running workflows. Completed
history retains at most 200 rows, so high-volume projects can lose older
entries inside the window. Check provider usage for billing decisions.

The cap can also be set in workflow YAML as
`daemon.budget.max_cost_usd_per_day`. The `daemon config` value wins, and
`--max-daily-usd 0` means "no cap" even when the YAML sets one.

## Breach visibility

Daemon enforcement writes to the run's `decisions.jsonl` and the scoped fleet log
(schema `animus.budget-exceeded.v1`), and emits one `workflow-budget-breach`
notifier event per breach (subscribe via `notification_config`
`subscriptions[].event_types`).

- **Task annotation** — a budget-paused workflow annotates its task's
  `blocked_reason` (visible in `animus subject get --kind task --id <id>`):
  `paused by workflow wf-... — budget exceeded ($7.50 > $5.00 max_cost_usd)`
  (phase caps read `phase <id> budget exceeded (…)`). Informational only;
  cleared by `animus workflow resume`.
- **`animus daemon health`** — `budget_enforcement: {enabled, last_sweep_at}`
  (persisted each sweep to `~/.animus/<repo-scope>/budget-enforcement.v1.json`)
  plus a "breaches in last 24h: N" rollup with worst offender.
- **`animus status`** — Budget section with enforcement state and active
  breaches. A breach counts as active when `on_exceed: pause` and the
  workflow is still Paused; resuming drops it. `warn`/`fail` breaches never
  count as active.
- **`animus cost decisions`** — the full breach log; works offline (reads
  the scoped log, daemon not required).

## Three decision logs — don't confuse them

| Command | Reads |
|---|---|
| `animus cost decisions [--since <dur>]` | Scoped fleet breach log (`~/.animus/<repo-scope>/decisions.jsonl`) — budget breaches only |
| `animus output decisions --run-id <run_id>` | Per-run LLM decision log (`runs/<run_id>/decisions.jsonl`): prompts, tool calls, errors; budget breaches land here too |
| `animus workflow decisions --id <workflow_id>` | Phase-advance verdicts (advance/skip/rework) on workflow state |

## Kill-switch

`ANIMUS_DAEMON_DISABLE_BUDGET_ENFORCEMENT=1` (daemon restart required)
skips the enforcement leg: no rescan, no auto-pause/fail, no
`workflow-budget-breach` events, and no dispatch pause from the fleet daily cap.
The sweep still records `{enabled: false, last_sweep_at}` so `daemon health` / `status` show the
leg as disabled.

## Diagnose and resume a budget pause

Use the paused workflow's run ID and its subject ID. For a new run, declare
the budget in workflow YAML before launching. For an existing pause, start
with the recorded breach.

```bash
# Check enforcement, the subject and the breach log.
animus status
animus subject get --kind task --id TASK-042   # blocked_reason carries the breach
animus cost decisions --since 24h              # the breach record

# Compare the workflow's current attempts with prior logs and provider usage.
# Each report can append another fleet breach record.
animus cost workflow wf-... --by phase
animus cost workflow wf-... --by model

# If more spend is approved, set a new limit above current usage in YAML.
# Verify the effective limit and the fleet budget before resuming.
animus --json workflow config validate | jq -e '.data.valid == true' || exit 1
animus --json workflow config get | jq '.data.workflow_config.workflows[] | {id, budget, phases}'
animus daemon health
```

After checking the loaded limits and confirming further spend is authorized,
resume the paused workflow and watch for another pause.

```bash
animus workflow resume --id wf-...
animus status
```

Changing the limit re-arms enforcement for that declaration. If the new
limit is already exceeded, another pause is possible on the next sweep.

## MCP

On the local serve surface:

- `animus.cost.decisions` (`since`, `project_root`) — recorded budget-cap
  breaches; works offline.
- `animus.budget.get` (`project_root`) — fleet daily cap, rolling-24h spend,
  remaining headroom, exceeded/dispatch-paused flags, and every configured
  per-workflow/per-phase cap; works offline. (v0.7+)
- `animus.budget.set` (`max_daily_usd`, `clear`, `project_root`) — set or
  clear the fleet daily cap (wraps `daemon config --max-daily-usd`;
  hot-reloaded). (v0.7+)

The Portal additionally exposes `cost_summary` (flat-named) on its own MCP
surface.

## Remote infrastructure costs

Do not assume token/USD usage totals or model-budget enforcement account for
provider infrastructure billing. Pausing dispatch or a workflow does not
prove its remote node was deleted; retained sessions or unpublished work can
continue using infrastructure. Correlate provider service lifetime with the
run, checkpoint/lease, and publication state. Use
[node lifecycle and cleanup](../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
for authorized cancellation and residual cleanup; verify service removal
instead of inferring it from a terminal run or a zero model-spend report.

## Related skills

- **animus-observability** — status/health dashboards, the forensic chain, notifier events.
- **animus-workflow-authoring** — full workflow YAML reference beyond the `budget:` block.
- **animus-daemon-operations** — daemon lifecycle, heartbeat config, kill-switches generally.
