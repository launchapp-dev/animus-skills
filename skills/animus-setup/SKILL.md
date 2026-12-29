---
name: animus-setup
description: Initialize or repair a minimal Animus installation in the current repository by configuring the project, MCP, required plugins, one workflow, and daemon startup. Use only when the user explicitly asks to set up Animus or fix incomplete setup; use animus-bootstrap for product-level vision and a complete autonomous operating model.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

You are setting up Animus in the current project.

Do not preload the entire `~/animus-skills/skills/` directory. Start with
targeted reads:

- Read [getting-started](../animus-getting-started/SKILL.md) first for the core Animus mental model.
- Read [mcp-setup](../animus-mcp-setup/SKILL.md) only when creating or fixing `.mcp.json`.
- Read [workflow-authoring](../animus-workflow-authoring/SKILL.md) only when editing `.animus/workflows.yaml` or `.animus/workflows/*.yaml`.
- Read [daemon-operations](../animus-daemon-operations/SKILL.md) only when starting, checking, or debugging the daemon.
- Read [troubleshooting](../animus-troubleshooting/SKILL.md) only if setup fails.
- Use [configuration](../animus-configuration/SKILL.md), [task-management](../animus-task-management/SKILL.md), [queue-management](../animus-queue-management/SKILL.md), and [mcp-tools](../animus-mcp-tools/SKILL.md) as lookup references, not mandatory preload.

## Setup flow

**Repo already has a committed `animus.toml`?** Then setup is
`animus install` (resolves the manifest into `.animus/plugins.lock` and
installs the declared plugins + packs; `--locked` in CI), then continue at
step 4.

1. Run `animus init --walkthrough --no-install --no-packs` in the project
   root. It scaffolds `animus.toml`, `.env.example`, a merge-safe
   `.gitignore`, and `.animus/`. (`animus setup` was removed in v0.4.4 — use
   `animus init`.) It also suggests migrating env-var API keys to the
   keychain (`animus secret set <KEY>` — preferred over env vars).
2. Delete `animus.task`, `animus.requirement` and `animus.review` from
   `[packs]` in `animus.toml`, then run `animus install`. Those packs
   reference phases (`requirements`, `implementation`, `ux-research`,
   `wireframe`, `mockup-review`) and an agent `swe` that the project must
   define, and the whole config is invalid until it does. If they are already
   installed on this machine, disable each one here with
   `animus pack pin --pack-id <id> --disable`, in the order `animus.review`,
   `animus.requirement`, `animus.task`. Add later plugins with
   `animus add <spec>` so the manifest + lock stay the record.
3. Run `animus daemon preflight` and resolve any missing role. When more than
   one is missing it suggests
   `animus plugin install-defaults --flavor default --yes`; with an
   `animus.toml`, run `animus install` instead. A role reported with a
   `reason` has an installed plugin that is too old: run the printed fix (see
   Daemon startup).
4. Create or verify `.mcp.json` pointing to the `animus` binary.
5. Create or validate a minimal workflow file.
6. Start the daemon with conservative defaults.
7. Create one small task subject, enqueue it, and verify end-to-end execution.
   Dispatch is event-driven — the enqueue wakes the daemon immediately.

For automation, add `--non-interactive` to the step 1 command. Without an
`animus.toml`, `animus plugin install-defaults` installs the default flavor's
full required set, covering every daemon-preflight role; don't mix it into a
manifest project, because its plugin set differs from the starter manifest.

For team repos, commit `animus.toml` + `.animus/plugins.lock` — the lock is
the source of truth for everyone (`git clone && animus install`).
`animus install --locked` fails when the two name different plugins, so declare
any extra with `animus add OWNER/REPO@TAG` before committing. Plain
`animus install` puts binaries in the global `~/.animus/plugins/`; `--locked`
puts them in the gitignored `<project>/.animus/plugins/`, which daemon plugin
discovery skips unless you start the daemon with
`ANIMUS_PLUGIN_PATH="$PWD/.animus/plugins"`. `.animus/plugins.yaml` is a
derived projection of the lock, never the authority.

## Minimal workflow

Start with a small workflow instead of a full production pipeline. Save it as
`.animus/workflows.yaml`:

```yaml
default_workflow_ref: standard
tools_allowlist: [git]   # required and non-empty; list every command-phase program

agents:
  default:
    model: claude-sonnet-4-6
    tool: claude

phases:
  implementation:
    mode: agent
    agent: default
    idempotency: idempotent
    directive: Implement the task and report what changed.

workflows:
  - id: standard
    name: Standard
    phases: [implementation]
```

Validate it. The command exits 0 even when the config is invalid, so gate on
the payload:

```bash
animus --json workflow config validate | jq -e '.data.valid'
```

Expand it only after the daemon, MCP, and subject dispatch loop work.

## Daemon startup

Start with:

```bash
animus daemon preflight
animus daemon start --pool-size 5
animus daemon health
```

`animus daemon start` always detaches (prints pid + log path; idempotent if
already running). Use `animus daemon run` for a foreground dev/debug daemon
and `animus daemon restart` to bounce it. The legacy `--autonomous` flag was
removed — `daemon start` now errors on it (it always detaches).
`--interval-secs` is only a fallback heartbeat now — dispatch itself is
event-driven.

If preflight reports missing defaults on a dev machine:

```bash
animus daemon start --auto-install
```

Preflight also fails (exit 2, with a `reason`) when the installed queue lacks
fenced leases (needs animus-queue-default v0.4.0+) or the workflow runner lacks
execution fences (use v0.4.74). `--auto-install` and `install-defaults` skip
installed plugins, so run the printed fix, e.g.
`animus plugin install launchapp-dev/animus-queue-default@v0.4.0 --force`.

Use `--skip-preflight` only when intentionally debugging without required
plugins.

## Verification

- Run `animus daemon status` or the MCP equivalent.
- Create a small task subject with `animus subject create --kind task --title "Verify setup"`.
- Enqueue it with `animus queue enqueue --subject-id task:<id>`. The enqueue nudges
  the daemon, so pickup is immediate — no tick interval to wait for. The
  enqueue (or a cron `schedules:` / event `triggers:` entry) starts dispatch;
  the daemon is queue-only and never scans the backend for Ready subjects.
- Confirm the daemon picks it up before adding more workflows or schedules.
- If a run stalls, check `animus agent interactions list` — agents can park
  mid-run on a pending question or approval; answer with
  `animus agent interactions answer <ID>`.

If something fails, read only the skill that matches the blocker instead of
sweeping the whole repo.
