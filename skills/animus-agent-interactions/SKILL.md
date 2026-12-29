---
name: animus-agent-interactions
description: Operate Animus human-in-the-loop interactions, including agent questions, approval requests, pending replies, approval_policy routing, and suspend/resume behavior. Use when a run is waiting for a human answer or when designing agent approval behavior; use animus-agent-operations for ordinary run control, status, memory, or messages.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Agent Interactions (Human-in-the-Loop)

Animus agents escalate to humans through two blocking MCP tools on the
kernel's `animus mcp serve` server:

- `animus.agent.ask` — a clarifying **question** (`agent_id`, `question`,
  `options[]`, `questions[]` — array of question objects to ask several at
  once (see below) — `timeout_secs`, `workflow_id`, `task_id`, `wait`).
- `animus.agent.request_approval` — an **approval** for a sensitive action
  (`agent_id`, `action` — derived as `use tool <tool_name>` when omitted —
  `tool_name`, `input`/`arguments`, `tool_use_id`, `suggestions`,
  `timeout_secs`, `workflow_id`, `task_id`, `wait`).

Each call writes a pending record under
`~/.animus/<repo-scope>/interactions/` until a human answers it. Timeouts:
default 600s, max 3600s.

## Wait modes: block vs suspend

| Mode | Default for | Behavior | Timeout |
|---|---|---|---|
| `block` | ad-hoc `animus agent run` / `animus chat` | tool call parks until answered | approval ⇒ **deny (fail closed)**; question ⇒ structured error telling the agent to proceed on best judgment |
| `suspend` | workflow phases (server pinned via `animus mcp serve --workflow-id <ID>` or `ANIMUS_MCP_WORKFLOW_ID`) | tool returns `{ status: "pending", interaction_id, instruction }` immediately, the workflow pauses, the interaction id is stamped into the phase session checkpoint | no auto-expiry; workflow stays paused until answered |

Answering a suspend-created record resumes the workflow via the detached-runner
resume path with the decision threaded in as session feedback. Only
suspend-created records trigger a resume — a block-mode payload `workflow_id`
is observability metadata only. Agents may downgrade suspend→block; a
block→suspend request on an unpinned server is ignored with a warning.
Prefer suspend for daemon-driven phases: no process parks waiting, and a
crash mid-wait is recoverable from the checkpoint.

## Approval policy (workflow YAML)

Per-agent routing for `animus.agent.request_approval` calls, consulted before
escalating:

```yaml
agents:
  swe:
    permission_mode: acceptEdits    # transport-level guard (provider's own flag)
    approval_policy:                # kernel inbox layer
      # Patterns match the TOOL NAME, not the shell command inside it.
      auto_allow: ["Read", "Grep", "Glob"]
      auto_deny: ["WebFetch", "mcp__github__*"]
      default: ask                  # ask | allow | deny | llm; leave Bash to ask/llm
      evaluator_model: anthropic/claude-haiku-4-5   # default: llm only — judge model
      evaluator_instructions: "Deny anything touching billing or prod."
```

> **Do not rely on `auto_deny` to block a shell command such as a push.** For a
> claude permission prompt the matched name is `Bash`, so `git push*` or
> `git.push*` never matches, and with `default: allow` the push runs. To gate
> commands, leave `Bash` out of `auto_allow` and use `default: ask` (or `llm`):
> the reviewer sees the full command.

- `auto_allow` / `auto_deny` are case-sensitive `*`-glob lists that must match
  the whole `tool_name` when present, otherwise the `action`. `auto_deny` wins
  on overlap (fail closed). `default: ask` escalates to a pending interaction.
- The `animus agent approve-hook` path also tests the shell command, but only
  against `auto_deny`, and the glob must match the whole command: `git push*`
  denies `git push --force` but not `cd repo && git push`.
- `default: llm` auto-approves via an in-process judge model: the judge reads
  the tool call and returns allow/deny, recorded with `source: "llm"` and the
  judge's reason. `evaluator_model` picks the judge (defaults to the agent's
  own model) and is passed verbatim to the profile's own `tool`, so set `tool`
  and use a model id that provider accepts; with no `tool` or no model the
  request escalates to a human. `evaluator_instructions` appends an operator
  rubric to the built-in judge prompt. The judge runs with no MCP tools (cannot recurse),
  and any evaluator failure falls back to manual `ask` escalation — an LLM
  outage never silently auto-approves (fail safe). In llm mode the judge also
  auto-answers `animus.agent.ask` questions, flat and structured (recorded in the inbox,
  answered_by `llm`, for auditability).
- Declaring an `approval_policy` implies `--approvals` on `animus agent run`
  (sets `extras.approvals` so transports route permission decisions through
  the kernel tool).
- `permission_mode` **composes** with `approval_policy` — neither overrides
  the other. `permission_mode` is the transport-level guard — each provider plugin maps
  it onto its own driver (claude `--permission-mode` natively; codex inside
  its MCP driver, gemini/opencode inside their ACP drivers, since v0.6.9) —
  deciding whether the provider escalates at all;
  `approval_policy` decides what happens to escalations that reach the
  kernel. Caveat: ad-hoc surfaces honour `permission_mode` in the kernel;
  workflow phase execution depends on the independently versioned
  workflow-runner plugin consuming the field. Verify the deployed runner
  contract instead of inferring support from config parsing. Phase
  `runtime.permission_mode` wins over the agent profile's value when the
  runner supports it.

## Native enforcement (claude) — SDK conformance

With approvals enabled, the claude transport wires
`animus.agent.request_approval` as the claude CLI's
`--permission-prompt-tool`, so every native permission decision routes
through the kernel — enforced, not voluntary. The wire contract:

- Input: `{ tool_name, input, tool_use_id }`. No `agent_id` — identity comes
  from the server pin.
- Response (first text content block, SDK permission-result schema):
  `{ "behavior": "allow", "updatedInput": <original or modified input>, "updatedPermissions"? }`
  or `{ "behavior": "deny", "message": <string> }` — with the legacy
  `{ tool, result: { decision, source, … } }` envelope alongside.
- Native `AskUserQuestion` calls become structured **Question** records
  (`questions[]` parsed from the input) in the same inbox, bypassing the
  approval policy; the allow answer carries
  `updatedInput { questions, answers, response? }`.
- A `suggestions` array (SDK `PermissionUpdate[]`) is stored on the record;
  answering `--allow --remember` echoes the localSettings-destination subset
  back as `updatedPermissions` (pure echo — no kernel permission-rule engine).
- Suspend mode on a native prompt-tool call answers `behavior: "deny"` with
  an end-your-turn instruction, pauses the workflow, and the session later
  resumes with the answer as feedback (voluntary agent calls keep the
  `pending` payload).

codex / gemini / opencode route approvals through their provider plugins'
`request_approval` wiring (kernel-mediated approvals landed on all five core
providers in the v0.6.0 line; codex is MCP-driven and gemini/opencode
ACP-driven since v0.6.9, and ACP carries a native permission-request
channel). Where a driver cannot intercept natively, the hidden
`animus agent approve-hook` verb (v0.6.4) provides **enforced** command-hook
interception: gemini's BeforeTool hook, claude's PreToolUse hook, the
opencode plugin, and the oai harness each invoke it with one tool call as
JSON on stdin, and it routes the call through the same decide_approval logic
that backs `animus.agent.request_approval`, rendering the decision in the
provider's own hook contract (`--format claude|gemini|generic`;
`--agent-id` is required — the hook supplies no pinned identity; an Ask
escalation that times out fails closed to deny). Claude remains the only
provider with the full SDK permission-prompt-tool conformance described
above.

## Operator inbox: `animus agent interactions`

```bash
animus agent interactions list                # pending only
animus agent interactions list --all          # include answered + expired
animus agent interactions list --agent swe    # filter by requesting agent
animus agent interactions show <ID>           # renders structured questions readably
animus agent interactions answer <ID> --text "use the copy table"   # question
animus agent interactions answer <ID> --allow                       # approval
animus agent interactions answer <ID> --deny --message "too risky"
animus agent interactions answer <ID> --allow --remember            # echo localSettings suggestions
animus agent interactions answer <ID> --allow --updated-input '{"command":"rm -rf build/sandbox"}'
animus agent interactions answer <ID> \
  --select "Format=Summary" --select "2=Introduction,Conclusion" \
  --text "keep it short"                      # structured (AskUserQuestion)
```

Answer flags: `--text` (question answer; on structured records it maps to the
single question's answer, or the freeform `response` on multi-question records
or when `--select` is given), `--allow`/`--deny` (exactly one, approvals),
`--message`, repeatable `--select "<question text|header|1-based index>=<label[,label...]>"`
(comma-separate labels or repeat for multi-select), `--remember` and
`--updated-input <JSON>` (require `--allow`), `--by <NAME>` (defaults to
`human`). All subcommands support `--json` (`animus.cli.v1` envelope).

If a suspended workflow's resume spawn fails, the answer still succeeds and
the output carries a `workflow_resume.guidance` field. In rc.55 that text omits
a required flag: run `animus workflow resume --id <id>`. Two racing answers: first commit
wins, the second errors with a "not pending" message (e.g.
`interaction '<id>' is not pending (status: answered)`).

## Management-gated MCP tools and identity pins

`animus mcp serve --management` registers two non-blocking inbox tools over
the same store (the default agent-injected server omits them so an agent can
never list or answer its own approvals — the gate stays human-only):

- `animus.interactions.list` — `all`, `agent_id`, `limit`, `project_root`.
- `animus.interactions.answer` — `id`, `text`, `decision` (`allow`/`deny`),
  `message`, `answers` (keyed by exact question text; string or label array),
  `response`, `updated_input`, `updated_permissions`, `remember`,
  `answered_by`, `project_root`. Triggers the same suspended-workflow resume.

There is no `animus.interactions.get` tool; use `list` (or the CLI `show`).

Identity pins on the serving process:

- `animus mcp serve --agent-id <ID>` (or `ANIMUS_MCP_AGENT_ID`) makes the
  payload `agent_id` ignored, so an agent cannot claim a sibling profile with
  a looser `approval_policy`. The ad-hoc `animus agent run --agent` /
  `animus chat send --agent` injection path appends it automatically.
- `animus mcp serve --workflow-id <ID>` (or `ANIMUS_MCP_WORKFLOW_ID`) binds
  escalations to that workflow and flips the default wait mode to suspend.
- `animus mcp serve --actor-json <JSON>` pins a transport-asserted per-user
  Actor (`user_id`, `claims`, `tenant_id`) on the serving process, scoping
  the per-user tool surface to that identity. Trusted-host-only: the caller
  asserts the identity, so only trusted transports may set it.
- The two blocking tools accept no `project_root` override — they always
  operate on the server's own project scope.

## Events, notifications, state

- Lifecycle events land in the daemon event log: `interaction_created`,
  `interaction_answered`, `interaction_expired` — surfaced by
  `animus daemon events` (each with a summary and a ready-to-run
  `answer_command`), so no store polling is needed.
- Installed notifier plugins (Slack / Telegram / HTTP) are pushed fresh
  escalations best-effort via the daemon's notifier dispatcher.
- Store: one JSON record per interaction under
  `~/.animus/<repo-scope>/interactions/` (flock'd read-modify-write, atomic
  writes; survives daemon restarts).

## Diagnosing a paused workflow

A workflow silently "stuck"? Check whether it is parked on an interaction:

```bash
animus agent interactions list          # pending question/approval?
animus workflow list                    # suspended workflows show paused
animus subject get --kind task --id task:TASK-XXX   # blocked_reason: "paused by workflow wf-..."
animus daemon events                    # interaction_created records
```

Answering the interaction resumes the workflow through a detached runner; the
daemon does not have to be up. If the original runner is still draining, the
answer is saved but the workflow stays paused: run
`animus workflow resume --id <id>` once it exits. If a block-mode agent died
while waiting, the answer is recorded but nothing consumes it.

## Not the same as `animus approval`

`animus approval {request, respond, outcome}` is a separate surface gating
operator-initiated destructive **git** operations (e.g. `animus git worktree
prune` requires an approved `prune_worktrees` record passed back via
`--confirmation-id`). Its records live in the project-local git-confirmations
store and never appear in the agent interactions inbox; agent escalations are
answered with `animus agent interactions answer`, not `animus approval respond`.

## Related skills

- animus-agent-operations — running ad-hoc agents (`--approvals`, `--permission-mode` flags).
- animus-workflow-authoring — full agent-profile YAML, phase `runtime:` blocks.
- animus-mcp-tools — the rest of the `animus.*` MCP tool surface.
