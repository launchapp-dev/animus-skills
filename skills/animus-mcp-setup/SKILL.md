---
name: animus-mcp-setup
description: Connect Claude Code, Codex, Cursor, OpenCode, or another MCP host to `animus mcp serve`, including `.mcp.json`, permissions, verification, and connection troubleshooting. Use when the host cannot discover or call Animus; use animus-mcp-servers-for-agents for MCP servers consumed inside Animus agent runs.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# MCP Server Setup

Animus exposes its operations as an MCP server. MCP-aware assistants can call
typed tools instead of shelling out to `animus`.

## Quick Setup

After installing Animus, verify the binary path:

```bash
which animus
animus --version
```

Create `.mcp.json` in the project root:

```json
{
  "mcpServers": {
    "animus": {
      "command": "animus",
      "args": ["--project-root", ".", "mcp", "serve"]
    }
  }
}
```

The relative `--project-root .` resolves against the assistant's launch
directory. Use an absolute path if the assistant is launched elsewhere.

If the launch environment strips `PATH`, pin the binary returned by
`which animus`:

```json
{
  "mcpServers": {
    "animus": {
      "command": "/Users/you/.local/bin/animus",
      "args": ["--project-root", "/Users/you/my-project", "mcp", "serve"]
    }
  }
}
```

### Serve flags

`animus mcp serve` accepts five flags worth knowing:

- `--management` — also exposes the `animus.interactions.*` inbox tools
  (list/answer pending agent questions and approvals). Off by default so
  agent-injected servers can never answer their own approvals. Use it for
  your own assistant's `.mcp.json` if you want to triage the escalation
  inbox over MCP (the CLI alternative is `animus agent interactions`).
- `--agent-id <ID>` — pins the identity used by the blocking
  `animus.agent.ask` / `animus.agent.request_approval` tools (env fallback:
  `ANIMUS_MCP_AGENT_ID`), so a payload `agent_id` cannot select a looser
  `approval_policy`.
- `--workflow-id <ID>` — pins the workflow context and flips the escalation
  tools' default wait mode from block to suspend (env fallback:
  `ANIMUS_MCP_WORKFLOW_ID`).
- `--actor-json <JSON>` — binds the server to the transport-asserted caller
  identity for the run (a JSON-encoded `Actor`:
  `{"user_id","claims","tenant_id"}`) so tools can scope per-user
  integrations and subject/queue ops. Trust boundary: set ONLY by the
  trusted host from the authenticated run — never from agent output,
  workflow YAML, or subject content. Omitted = global scope (system /
  local runs).
- `--require-actor` — refuses to start unless a valid `--actor-json` is
  supplied. Use it on hosts that serve more than one user.

The pins are appended automatically on the agent-injection paths
(`animus agent run --agent`, workflow phases); set them yourself only when
hand-wiring a server for a known agent.

An actor-bound server exposes an allowlisted subset, not every global tool. It
drops `queue.*`, `daemon.*`, `environment.*`, `logs.*`, `plugin.*`, `skill.*`,
`memory.*`, `cost.*`, `budget.*`, `agent.run` and `output.tail`, all of which
the default server has. `--management` adds the interaction inbox; it does not
remove actor restrictions. Do not strip a run's actor binding to recover a
missing tool. The hosted Portal has its own flat-named catalogue; inspect it
separately using [Portal operations](../animus-portal-operations/SKILL.md).

Do not put API keys in `.mcp.json` `env` blocks. Store credentials in the OS
keychain with `animus secret set <KEY>` (preferred, v0.5.8+); workflow YAML
`${VAR}` interpolation and plugin spawning check keychain entries when the
env var is unset.

## Verifying the Connection

Restart the assistant after creating or editing `.mcp.json`, then test:

1. Call `animus.daemon.status`.
2. Call `animus.subject.list` with `{ "kind": "task", "limit": 5 }`.
3. Call `animus.workflow.config.validate` and check `valid` in the result; an
   invalid config is not returned as a tool error.

If subject tools fail with a missing backend, the error's `remediation`
payload carries the exact install command. Typically:

```bash
animus plugin install-defaults
animus daemon preflight
```

(Flagless `install-defaults` installs the active flavor's full required set —
provider, both subject backends, transport, workflow runner, queue, and the
`config_source` plugin (`launchapp-dev/animus-config-yaml`, mandatory since
v0.6 for the daemon to start).)

If preflight reports a role with a `reason`, the installed plugin is too old
and `install-defaults` skips it. Run the printed fix, e.g.
`animus plugin install launchapp-dev/animus-queue-default@v0.4.0 --force`.

## Available Tool Groups

Exact tool counts drift between releases — enumerate the live surface with
`animus.tools.list` (grouped catalog) rather than trusting a doc snapshot.
The two `animus.interactions.*` tools are gated behind `--management`.
Families and their purposes:

| Prefix | ~Tools | Purpose |
|--------|-------|---------|
| `animus.agent.*` | 12 | Agent runs, profiles, memory, messages, ask/approval escalation |
| `animus.interactions.*` | 2 | List/answer pending agent questions and approvals (`mcp serve --management` only) |
| `animus.daemon.*` | 12 | Daemon lifecycle, monitoring, and the `observe` front-door |
| `animus.cost.*` / `animus.budget.*` | 3 | Breach log (`cost.decisions`) + fleet budget get/set (`budget.get`/`budget.set`, v0.7+) |
| `animus.subject.*` | 8 | Task, requirement, and external subject CRUD plus batch create/update |
| `animus.queue.*` | 7 | Dispatch queue management (bulk `subject_ids[]` on hold/release/drop) |
| `animus.workflow.*` | 22 | Workflow execution, phases, gate approve/reject, checkpoints (12 runtime) plus definitions/config, including the config write-back subgroup `config.set` / `config.agent-set` / `config.agent-remove` / `config.workflow-set` / `config.workflow-remove` (10 definition/config) |
| `animus.environment.*` | 4 | `list`, `get`, `teardown`, `reap` on the default v0.7+ CLI server (no `--management` needed); excluded from actor-bound servers. Default reap consults journal liveness; these names do not imply hosted Portal wrappers. |
| `animus.output.*` | 6 | Run output, JSONL, monitor, artifacts |
| `animus.logs.*` | 1 | Active log backend tailing |
| `animus.skill.*` | 5 | Skill list, resolve, search, create, update (project or user scope) |
| `animus.memory.*` | 4 | Project-scoped agent memory |
| `animus.plugin.*` | 9 | Plugin control and marketplace tools |
| `animus.tools.*` | 2 | Tool discovery: `search` (ranked intent search) and `list` (grouped catalog) |

`animus.task.*` and `animus.requirements.*` are gone — use `animus.subject.*`
with `kind: "task"` or `kind: "requirement"`. The `animus.runner.*` tools were
removed in v0.5.13: use `animus.daemon.health` (`provider_plugins_healthy`)
for runner/provider health and the CLI's `animus doctor --fix` for orphan
cleanup.

## Claude Code Settings

To auto-approve selected Animus MCP tools, add entries like these to
`.claude/settings.local.json`. If your MCP server name is `animus`, Claude
Code tool ids look like `mcp__animus__animus_subject_list` (dots become
underscores; hyphens inside a verb are kept, e.g.
`mcp__animus__animus_daemon_config-set`).

```json
{
  "permissions": {
    "allow": [
      "mcp__animus__animus_daemon_health",
      "mcp__animus__animus_daemon_status",
      "mcp__animus__animus_daemon_start",
      "mcp__animus__animus_daemon_stop",
      "mcp__animus__animus_daemon_events",
      "mcp__animus__animus_daemon_logs",
      "mcp__animus__animus_daemon_observe",
      "mcp__animus__animus_daemon_agents",
      "mcp__animus__animus_daemon_config",
      "mcp__animus__animus_subject_list",
      "mcp__animus__animus_subject_get",
      "mcp__animus__animus_subject_create",
      "mcp__animus__animus_subject_update",
      "mcp__animus__animus_subject_status",
      "mcp__animus__animus_subject_next",
      "mcp__animus__animus_queue_list",
      "mcp__animus__animus_queue_enqueue",
      "mcp__animus__animus_workflow_list",
      "mcp__animus__animus_workflow_run",
      "mcp__animus__animus_workflow_get",
      "mcp__animus__animus_output_tail",
      "mcp__animus__animus_output_run",
      "mcp__animus__animus_output_phase-outputs",
      "mcp__animus__animus_cost_decisions",
      "mcp__animus__animus_logs_tail",
      "mcp__animus__animus_plugin_list",
      "mcp__animus__animus_skill_search",
      "mcp__animus__animus_tools_search",
      "mcp__animus__animus_tools_list"
    ]
  },
  "enableAllProjectMcpServers": true
}
```

Keep destructive tools such as cancel, pause, queue drop, `daemon config-set`,
plugin install, and plugin uninstall on manual approval unless the project
policy explicitly allows them.

## Multiple Projects

Run separate MCP servers with distinct names:

```json
{
  "mcpServers": {
    "animus-frontend": {
      "command": "animus",
      "args": ["--project-root", "/path/to/frontend", "mcp", "serve"]
    },
    "animus-backend": {
      "command": "animus",
      "args": ["--project-root", "/path/to/backend", "mcp", "serve"]
    }
  }
}
```

Tool ids include the server name, for example
`mcp__animus-frontend__animus_subject_list`.

## Manual Test

```bash
animus --project-root /path/to/project mcp serve
```

The server speaks JSON-RPC 2.0 over stdio.

`animus mcp memory` starts the separate memory-context MCP server that
workflow phases use.

## OAuth-Protected Upstream Servers

For MCP servers that require OAuth (configured with an `oauth:` block in
workflow config):

```bash
animus mcp auth <server>        # browser login; tokens go to the OS keychain
animus mcp auth-status          # show authenticated servers and token expiry
animus mcp auth-logout <server> # delete stored tokens
```

At run time Animus rewrites these servers to the `animus-mcp-proxy` stdio
bridge automatically, so tokens never reach CLI configs, `.mcp.json`, or
argv. Details live in `docs/reference/mcp-oauth.md` in the animus-cli repo.

## Troubleshooting

### MCP server not found

- Check that the `animus` binary path in `.mcp.json` is correct.
- Verify `animus --project-root . mcp serve` starts without errors.

### Tools not appearing

- Restart the assistant after changing `.mcp.json`.
- Check `enableAllProjectMcpServers: true` in Claude settings.
- Restart again after upgrading `animus`; many clients cache the tool list.
- `animus.interactions.*` only appear with `--management`.
- Actor-bound runs intentionally omit global tools, including environment
  cleanup. Inspect the serving context before treating omission as a
  connection failure. Use an authorized server without an actor binding for
  the target deployment; a local CLI server is not automatically the hosted
  Portal's management context.

### Subject calls fail

- Read the error's `remediation.install_command` — it names the exact fix.
- Run `animus plugin install-defaults`.
- Run `animus daemon preflight` and run the `fix` it prints for each role.

### "project_root" errors

- Ensure `--project-root` points to a directory containing `.animus/` or a git repo.
- Use absolute paths, not relative.

### Tool mismatch or missing methods

- Call `animus.tools.search` with intent keywords, or `animus.tools.list`
  for the full live catalog — results always reflect the serving binary.
- Compare against `docs/reference/mcp-tools.md` in the animus-cli repo.
- Translate stale `animus.task.*` / `animus.requirements.*` calls to
  `animus.subject.*`, and drop stale `animus.runner.*` calls (removed).
