---
name: animus-agent-operations
description: Run and inspect Animus agent executions, including direct provider runs, status, project-scoped memory, and agent message channels. Use when operating an agent run or its durable context; use animus-agent-interactions when the central problem is a pending human question, permission, or approval.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Agent Operations

Use `animus agent` for direct agent execution and inspection outside the full
workflow pipeline, or for project-scoped memory and message channels. For
pending human questions, permission prompts, approvals, or suspend/resume
semantics, use [Agent Interactions](../animus-agent-interactions/SKILL.md).

Provider execution requires provider plugins:

```bash
animus plugin install-defaults
animus daemon preflight
```

## Profiles

```bash
animus agent list
animus agent get --id architect
```

Profiles come from resolved workflow config and packs. Use
`animus workflow config get` when a profile is missing.

## Direct Agent Runs

```bash
animus agent run --tool claude --model claude-sonnet-4-6 --prompt "Review the auth module" --cwd .
animus agent run --tool codex --model gpt-5.5 --prompt "Implement TASK-001" --timeout-secs 1800
animus agent run --run-id run-auth-review --tool claude --prompt "Audit auth" --detach
```

Useful flags:

- `--run-id <ID>` sets a stable run id; otherwise Animus generates one.
- `--tool <TOOL>` selects provider CLI such as `claude`, `codex`, or `gemini`.
- `--model <MODEL>` overrides the configured model for that tool.
- `--prompt <TEXT>` sends direct prompt text.
- `--reasoning-effort low|medium|high` overrides provider reasoning effort (also settable as `reasoning_effort` on agent profiles and phase `runtime`).
- `--permission-mode <MODE>` passes a provider permission/approval mode to the provider plugin, which maps it onto its driver (claude `default|acceptEdits|bypassPermissions|plan` natively; codex `untrusted|on-failure|on-request|never` via its MCP driver; gemini `default|auto_edit|yolo` via ACP — transports since v0.6.9). Precedence: flag > `permission_mode` in `--context-json` > the `--agent` profile's `permission_mode` field. Unknown values warn but pass through.
- `--approvals` enables kernel-mediated approvals: transports route permission decisions through the `animus.agent.request_approval` MCP tool (claude wires it as `--permission-prompt-tool`; the other providers route through their MCP/ACP drivers' approval wiring, falling back to a prompt instruction block). Implied when the `--agent` profile declares an `approval_policy`.
  For human review of shell calls, use `default: ask`, exclude `Bash` from
  auto-allow patterns and ensure the provider actually requests approval.
- `--cwd <PATH>` must resolve inside the project root.
- `--timeout-secs <N>` caps the run.
- `--context-json <JSON>` passes agent context.
- `--runtime-contract-json <JSON>` overrides runtime contract fields.
- `--detach` suppresses event streaming and still waits for the provider.
  With `--json`, rc.55 prints `submitted` without the blocking warning.
  Check process completion and the run log. For background work use
  `animus workflow run` or `animus queue enqueue`. `animus.agent.run`
  also blocks with its default `detach: true`.
- `--stream true|false` controls stdout event streaming.
- `--save-jsonl true|false` controls persisted run logs.
- `--jsonl-dir <PATH>` overrides persisted run log location.

MCP wiring for a run (the resolved server set rides the provider contract to
any provider plugin declaring `supports_mcp` — manifest field, protocol
1.2.0, undeclared defaults true — for both `agent run` and `chat`;
secret-bearing/OAuth servers are rewritten to `animus-mcp-proxy` stdio
entries so tokens never reach CLI configs or argv):

- `--agent <AGENT_ID>` applies that profile's MCP servers, tool policy, `permission_mode`, and approvals (MCP wiring is skipped when a caller-supplied runtime contract is present — it is never clobbered). It does not apply the profile's `system_prompt`, `model`, `tool`, or `reasoning_effort`: pass `--tool` and `--model` yourself, or use `animus chat send --agent`, which applies the full persona.
- `--skill <SKILL>` adds a skill's declared MCP servers (unioned with the profile's). An unknown skill name is an error.
- `--mcp-server <NAME>` wires an extra MCP server by name (repeatable; `animus` selects the built-in stdio surface).
- The built-in `animus` server is the baseline only when neither `--agent` nor `--skill` is given. Selecting either replaces it with the declared set: list `animus` in that profile's or skill's `mcp_servers`, or pass `--mcp-server animus`, when the run needs `animus.*` tools, questions, or approvals.
- `--no-animus-mcp` drops the built-in `animus` MCP server from the resolved set.

### Skills apply fully on ad-hoc runs (v0.5.14)

`--skill` on `animus agent run` / `animus chat send` applies the skill's FULL
definition, not just MCP servers + tool policy: prompt `prefix`/`directives`/
`suffix` wrap the outgoing prompt, `prompt.system` rides the session
`system_prompt`, `extra_args`/`codex_config_overrides` graft onto the runtime
contract's `cli.launch` block, skill `env` rides the request env (limited to
names in the provider manifest's `env_required`), and the
skill's `model`/`timeout_secs` apply when not explicitly given. Precedence per
field: explicit CLI flags / context-json > skill > defaults. A caller-supplied
`--runtime-contract-json` (or `runtime_contract` in `--context-json`) disables
skill application entirely. On `animus chat send`, a launch-affecting skill
forces full-history replay instead of native session resume so launch flags
reach every turn's provider process.

Watch for model pinning: a skill declaring `model.preferred` /
`model.fallback` / `adapters.<tool>.model` silently overrides the model AND
tool of any agent that activates it. On `animus agent run` only the model
changes, so pass a matching `--tool`. `animus skill info` / `animus skill list` and the skill MCP tools emit a
`warn_skill_pins_model` warning on such skills so the override is visible
before dispatch.

## Control and Status

```bash
animus agent status --run-id <run-id>
```

In rc.55 `animus agent control` and `animus.agent.control` are stubs:
`pause`, `resume`, and `terminate` all fail with exit 5 (`unavailable`). To stop
an ad-hoc run, interrupt its `animus agent run` process. For controllable work
use `animus workflow run`, then `animus workflow pause|resume|cancel --id <ID>`
(`pause` and `cancel` also need `--confirm <ID>`).

For detailed payloads, pair status with:

```bash
animus output monitor --run-id <run-id>
animus output jsonl --run-id <run-id> --entries
```

## Agent Memory

```bash
animus agent memory get --agent architect
animus agent memory append --agent architect --text "Prefer existing billing abstractions." --source operator-note
animus agent memory clear --agent architect
```

The top-level MCP memory tools are more granular:

- `animus.memory.get`
- `animus.memory.list`
- `animus.memory.append`
- `animus.memory.clear`

Two gates on the agent profile (workflow YAML `agents:` block):

- `capabilities: { memory: true }` injects the memory MCP server into a
  spawned phase agent's runtime contract (exposes `animus.memory.*` only).
- `memory: { enabled: true }` loads recent entries into the phase prompt and
  appends a short "Coordination tools" coaching paragraph.

Memory has a FIFO retention cap: `memory.max_entries` per profile (default
200; oldest entries trim on append; `0` is rejected). Appends/clears emit
`agent-memory-updated` daemon events; message sends emit `agent-message-sent`
(reads emit nothing).

## Agent Messages

```bash
animus agent message send --channel design-review --from architect --to auditor --text "Please check TASK-001" --workflow-id wf-123 --phase-id review
animus agent message list --channel design-review --limit 25
animus agent message list --agent architect
```

A send needs the channel declared in workflow YAML, communication enabled on the
sender, and both agents listed as participants:

```yaml
agent_channels:
  design-review:
    participants: [architect, auditor]
agents:
  architect:
    communication:
      enabled: true
      channels: [design-review]
      # can_message: [auditor]   # optional recipient allowlist
```

Use message channels for coordination between configured profiles. Keep durable
facts in memory; keep run-specific coordination in messages. Memory prompt
injection is per-agent (an agent sees only its own entries); cross-agent reads
go through `animus.memory.get` with the other agent's id.

## Interactions (human-in-the-loop)

Agent runs can pause on `animus.agent.ask` or
`animus.agent.request_approval`. The operator-facing inbox is available with:

```bash
animus agent interactions list
animus agent interactions show <id>
animus agent interactions answer <id> --text "Use option B"
animus agent interactions answer <id> --allow
```

Read [Agent Interactions](../animus-agent-interactions/SKILL.md) before
answering an interaction or changing `approval_policy`. That skill owns the
timeout behavior, block-versus-suspend contract, structured answers, identity
pinning, permission-driver integration, and the distinction from destructive
Git-operation approvals.

## MCP Tools

Direct agent tools:

- `animus.agent.list`, `get`, `run`, `status` (`control` always returns `unavailable`)
- `animus.agent.memory.get`, `append`, `clear`
- `animus.agent.message.send`, `list`
- `animus.agent.ask`, `request_approval` — blocking human escalation (support `wait: block|suspend`)
- `animus.interactions.list`, `answer` — inspect and answer pending escalations; only registered on `animus mcp serve --management`

Top-level memory tools (also the only family a memory-capable workflow agent
receives via the injected sidecar):

- `animus.memory.get`, `list`, `append`, `clear`

Tool availability depends on the MCP server posture. An actor-bound workflow
server retains actor-safe reads such as agent list/get but intentionally omits
management operations including agent run/control/status and the broader
memory/message surfaces. The default `animus mcp serve` registers the full
inventory; `--management` adds only `animus.interactions.*`. Workflow agents
must not assume the tools an unpinned server exposes.

## Troubleshooting

- Provider tool is missing: `SessionBackendResolver` hard-errors with the exact install command — run it, or `animus install` (manifest project) / `animus plugin install-defaults`, then `animus daemon preflight`.
- Provider health: `animus plugin status` (per-provider install state + aggregate `provider_plugins_healthy`); `animus daemon health` carries the same `provider_plugins_healthy` flag.
- Run appears stuck: inspect `animus daemon observe` (front-door), `animus daemon stream --run <run-id>`, and `animus output monitor --run-id <run-id>`. Check `animus agent interactions list` — it may be parked on a pending question or approval.
- Orphaned provider CLI processes: `animus doctor` detects them; `--fix` prunes dead tracker entries (live PIDs get a manual suggestion).
- Memory tools unavailable inside a workflow phase: the profile needs `capabilities: { memory: true }`; prompt injection additionally needs `memory: { enabled: true }`.
