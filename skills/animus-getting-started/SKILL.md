---
name: animus-getting-started
description: Guide a new user through installing Animus, initializing a project, creating a first subject, and running a first workflow while explaining core concepts. Use for onboarding or a first successful run; use animus-setup for concise setup execution and animus-bootstrap for a full project operating model.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Getting Started with Animus

Animus is a Rust-based agent orchestrator. A daemon dispatches workflows,
spawns provider plugins for tools such as Claude, Codex, Gemini, OpenCode, or
OAI, manages worktrees, records output, and coordinates queue-driven work.

## Prerequisites

- Git
- At least one AI CLI/auth path you intend to use
- The required plugins installed before daemon startup (one command:
  `animus plugin install-defaults`)

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/launchapp-dev/animus-cli/main/scripts/install.sh | bash
```

Working across multiple projects, or want side-by-side kernel versions?
Prefer **avm**, the Animus Version Manager
(github.com/launchapp-dev/avm) — it installs kernels under
`~/.avm/versions/` and dispatches through an `animus` shim:

```bash
avm install <version> && avm use <version>
```

(`animus update` self-updates plain installs; on an avm-managed binary it
defers and prints the `avm` commands instead.)

```bash
# From a local source checkout
cd /path/to/animus-cli
cargo install --path crates/orchestrator-cli --bin animus --locked
```

Verify:

```bash
which animus
animus --version
```

## Joining an existing Animus project?

For a repository with an existing `animus.toml`, set `REPO_URL` to its clone
URL. Review publishers, local paths, pack pins and the plugin lock before
installation. On a terminal, rc.55 can trust a
new plugin publisher and allow reserved provider names without asking.
See [install integrity](../animus-supply-chain-security/SKILL.md).

```bash
git clone "$REPO_URL" project && cd project
```

After reviewing the files in the cloned project, run `animus install` to
install its plugins and packs, then verify readiness.

```bash
animus daemon preflight
```

`animus install --locked` (CI/Docker) reproduces the committed lock exactly
and fails if the lock and `animus.toml` name different plugins. It also syncs
`.env` into the encrypted secret store and warns about keys declared in
`.env.example` but unset.

## Install Default Plugins (fresh machine, no manifest yet)

The daemon's preflight requires a provider, at least one subject backend
(the default flavor installs task + requirement), a config_source, a
workflow runner, and a queue plugin. One command
installs the default flavor's full required set (provider-claude,
subject-default, subject-requirements, config-yaml, transport-http,
workflow-runner-default, queue-default):

```bash
animus plugin install-defaults
animus daemon preflight
```

Preflight also fails (exit 2, with a `reason`) when an installed queue or
workflow runner is too old for the fenced leases the 0.7 daemon needs.
`install-defaults` and `--auto-install` skip installed plugins, so run the
printed fix, e.g.
`animus plugin install launchapp-dev/animus-queue-default@v0.4.0 --force`.
(CLI 0.6.x stays on queue v0.3.3.)

Add `--include-recommended` for the recommended extras (more providers, the
web UI, GraphQL transport — needed for `animus web serve` / `animus web open`).
The dashboards answer only loopback `Host`/`Origin` headers (403 otherwise).
`--flavor <name>` installs a different flavor manifest. API keys belong in the
OS keychain: `animus secret set <KEY>` (preferred over env vars; `${VAR}`
interpolation in workflow YAML also checks the keychain).

For team repos, declare the plugin/pack set in a committed `animus.toml`
(scaffolded by `animus init`; edited via `animus add` / `animus remove`) and
commit `.animus/plugins.lock` — teammates review both files before running `animus install`.
The lock is the source of truth; `.animus/plugins.yaml` is a derived
projection (never hand-edit or rely on it). Plain `animus install` and
`animus add` put binaries in the global `~/.animus/plugins/`; only
`animus install --locked` (with a project lock) and
`animus plugin install --project` write the gitignored
`<project>/.animus/plugins/`. Daemon plugin discovery skips that directory, so
to use verified project binaries start the daemon with
`ANIMUS_PLUGIN_PATH="$PWD/.animus/plugins"`.

## Initialize a Project

```bash
cd /path/to/your/project
animus init --walkthrough --no-install --no-packs
# For a minimal new project, omit animus.task, animus.requirement and
# animus.review from [packs] in animus.toml before continuing.
animus install
```

The walkthrough detects installed CLIs and suggests migrating API keys found in
env vars to the keychain (`animus secret set <KEY>`; never stored silently).
`--no-install` leaves the plugins to `animus install`, which keeps the lock in
step with `animus.toml`; without it the walkthrough runs
`plugin install-defaults`, whose set differs from the starter manifest.

**The recommended packs need project definitions.** `animus.task` v0.1.1
expects five phases, `animus.review` v0.1.0 needs the `swe` agent and
`animus.requirement` v0.1.0 depends on `animus.task`. To keep them, use
the [pack support example](../animus-pack-authoring/references/operations.md#first-party-packs).
`--no-packs` skips the walkthrough installation but leaves all four
manifest entries for the next `animus install`. If unwanted packs are
already installed (packs are machine-wide), disable them for this project:

```bash
for pack in animus.review animus.requirement animus.task; do
  animus pack pin --pack-id "$pack" --disable
done
```

In rc.55 the run command that a pack-enabled walkthrough prints still uses the
removed `--task-id` flag; pass `--subject-id task:TASK-001` instead.

When more than the bundled `default` flavor is discoverable, the walkthrough
offers an interactive flavor picker (TTY-only; non-interactive and
`--no-install` runs keep `default`).

For non-interactive automation:

```bash
animus init --walkthrough --non-interactive --no-install --no-packs
```

`--no-packs` takes precedence over `--install-packs`.

This creates or updates the project manifest and `.animus/` files:

- `animus.toml` — the committed project manifest (`[project]` kernel version,
  `[plugins]`, `[packs]`); resolved by `animus install`
- `.env.example` and a merge-safe project `.gitignore`
- `.animus/config.json` — project CLI settings such as `default_subject_kind`
  and `auto_update`, created on first use (daemon runtime settings live in
  the scoped `daemon/pm-config.json`, managed via `animus daemon config`)

`animus init` does NOT scaffold workflow YAML. Author `.animus/workflows.yaml`
or `.animus/workflows/*.yaml` yourself, starting from the
[minimal workflow](../animus-setup/SKILL.md#minimal-workflow), then check it.
`validate` exits 0 even when the config is invalid, so gate on the payload:

```bash
animus --json workflow config validate | jq -e '.data.valid'
```

Other author-written files that live alongside it:

- `.animus/skills/<name>/SKILL.md` — optional project-scoped skills
- `.animus/plugins/<pack-id>/` — optional project pack overrides

Daemon settings and mutable runtime state are stored outside the repo under
`~/.animus/<repo-scope>/`.

## Core Concepts

### Subjects

Subjects are units of work. Tasks and requirements are subject kinds backed by
plugins. Use `kind=task` for local task work:

```bash
animus subject create --kind task --title "Add user authentication" --priority p1 --status ready
animus subject list --kind task --status ready
animus subject next --kind task
animus subject status --kind task --id TASK-001 --status in-progress
# --id also accepts the backend-qualified <kind>:<native> form:
animus subject status --kind task --id task:TASK-001 --status in-progress
```

The removed `animus task ...` and `animus requirements ...` command trees are
replaced by `animus subject ...`.

### Workflows

Workflows are multi-phase pipelines. A typical delivery workflow:

1. Read and refine the subject.
2. Implement in a managed worktree.
3. Run checks.
4. Review and route rework if needed.
5. Push, open a PR, or merge according to project policy.

### Daemon

The daemon dispatches queued subjects and supervises workflow runs. Dispatch
is event-driven: subject and queue writes wake the daemon immediately, so
there is no tick interval to wait for.

```bash
animus daemon start --pool-size 3
animus daemon health
animus daemon stream --pretty
animus daemon restart
animus daemon stop
```

`animus daemon start` always detaches: it backgrounds the daemon, prints the
pid and log path. Check `animus daemon status` first. On a running daemon,
`start` ignores new flags and can clear a manual pause. Use
`animus daemon run` for a foreground dev/debug daemon (Ctrl-C to stop). The
old `--autonomous` flag was removed — `daemon start` now errors on it; the
daemon always starts detached.

Startup runs plugin preflight by default. Use `--auto-install` for one-shot dev
setup. Keep preflight enabled. When discovery fails, dispatch can fall back
to an unchecked project-local runner.

Agents can ask questions or request approvals mid-run (human-in-the-loop);
pending items land in the `animus agent interactions` inbox
(`list` / `show` / `answer`).

### Queue

Queue entries tell the daemon what subject to dispatch next. An enqueue
nudges the daemon, so dispatch is effectively immediate. The daemon is
queue-only: explicit `animus queue enqueue` entries, cron `schedules:` and
event `triggers:` are the only dispatch sources — it never scans the backend
for Ready subjects. A `ready` status makes a subject eligible to enqueue, not
something the daemon auto-runs on its own.

```bash
animus queue enqueue --subject-id task:TASK-001
animus queue list
animus queue stats
```

(`--subject-id` is the universal dispatch selector — qualified `kind:ID` for
any subject kind, or a bare id resolved by the router. v0.7 removed
`--task-id` / `--requirement-id`.)

## First Workflow

This needs a valid workflow config (see Initialize a Project).

```bash
# Create a ready task subject (note the id it returns)
animus subject create --kind task --title "Add health check endpoint" --priority p1 --status ready

# Enqueue it (use the id returned by subject create)
animus queue enqueue --subject-id task:<id>

# Start the daemon (detaches; prints pid + log path)
animus daemon start --pool-size 2

# Watch it work
animus daemon health
animus queue list
animus daemon stream --pretty
```

## MCP Integration

Animus exposes operations as MCP tools:

```text
animus.subject.create   create task/requirement/external subjects
animus.subject.list     list subjects by kind/status
animus.queue.enqueue    add work to the dispatch queue
animus.daemon.health    check daemon status
animus.workflow.run     trigger a workflow
animus.output.tail      read recent agent output
animus.logs.tail        read active log backend entries
```

For live CLI-side observability outside MCP:

```bash
animus daemon stream --pretty
animus logs tail --level info --since 1h
animus output monitor --run-id <run-id>
```

## Project Structure

```text
your-project/
├── animus.toml                   # committed project manifest (plugins + packs)
├── .env.example
├── .animus/
│   ├── config.json
│   ├── workflows.yaml
│   ├── workflows/
│   │   └── custom.yaml
│   ├── skills/
│   │   └── <skill-name>/SKILL.md
│   ├── plugins/                  # pack overrides + `--locked` / `--project` plugin binaries (gitignored)
│   ├── plugins.lock              # committed lockfile — SOURCE OF TRUTH for the plugin set (schema 2.0, per-platform integrity)
│   ├── plugins.yaml              # derived projection of the lock (regenerated; never hand-edit)
│   └── plugin-scope.yaml         # optional plugin scope + active_flavor
└── ~/.animus/<repo-scope>/
    ├── core-state.json
    ├── resume-config.json
    ├── cost-state.v1.json
    ├── workflow.db
    ├── artifacts/
    ├── cache/
    ├── config/
    │   ├── state-machines.v1.json
    │   └── agent-runtime-config.v2.json
    ├── daemon/
    │   └── pm-config.json
    ├── docs/
    ├── interactions/
    ├── logs/
    ├── mcp-oauth-cache/
    ├── runs/
    ├── state/
    └── worktrees/
```

Compiled workflow config is in-memory only — the only on-disk compile artifact
is the hash-keyed cache under `cache/`. A `config/workflow-config.v2.json`
file is a hard load error directing you back to workflow YAML.
