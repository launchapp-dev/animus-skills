# Runtime And Workflows

Use this reference when authoring workflow exports, runtime overlays, MCP descriptors, or decision contracts inside a pack.

## Workflow definitions

```yaml
phase_catalog:
  my-analysis:
    label: Analysis
    description: Analyze the codebase for issues.
    category: review
    tags: ["analysis", "review"]

agents:
  swe:                       # animus.review's phases also run on an agent named `swe`
    system_prompt: You implement focused, tested changes.
    tool: claude
    model: claude-sonnet-4-6

phases:
  implementation:
    mode: agent
    agent: swe
    directive: Implement the change the subject describes.
  testing:
    mode: agent
    agent: swe
    directive: Run the test suite and fix failures caused by the change.

workflows:
  - id: my-org.my-pack/standard
    name: My Standard Workflow
    description: Full analysis and fix pipeline.
    phases:
      - my-analysis
      - implementation
      - workflow_ref: animus.review/cycle

  - id: my-org.my-pack/quick-fix
    name: Quick Fix
    description: Implement and test only.
    phases:
      - implementation
      - testing
```

Define every phase a workflow uses in the pack, or get it from a declared
dependency; a phase that is in neither `phases:` nor `phase_catalog:` makes the
config invalid. Here `my-analysis` is defined in the runtime overlay below.

## Rework loops

Use rework only when the target phase can change the failed condition. Put the
effective bound on the target phase definition; rich workflow-step
`max_rework_attempts` currently parses but is not consumed by the lifecycle.
`retry.max_attempts` counts permitted re-entries, so `1` means one remediation
and at most two executions of the target.

```yaml
phases:
  implementation:
    mode: agent
    agent: implementer
    retry: { max_attempts: 1 }

workflows:
  - id: review-cycle
    phases:
      - implementation
      - code-review:
          on_verdict:
            rework:
              target: implementation
```

## Agent runtime overlay

```yaml
tools_allowlist:
  - animus
  - gh
  - pnpm

agents:
  my-analyzer:
    description: Analyzes the codebase for issues.
    system_prompt: |
      You are a code analyzer. Inspect the codebase and report issues.
    role: reviewer
    mcp_servers: ["animus"]
    tool_policy:
      allow:
        - subject.*
        - output.*
      deny:
        - queue.drop
        - git.worktree-prune
    skills:
      - code-review
    capabilities:
      is_review: true
      implementation: false
    tool: claude
    model: claude-sonnet-4-6

phases:
  my-analysis:
    mode: agent
    agent_id: my-analyzer   # overlay files need agent_id; `agent:` works only in workflow YAML
    directive: Analyze the codebase and report findings via Animus MCP.
    capabilities:
      writes_files: false
      mutates_state: false
    runtime:
      tool: claude
      model: claude-sonnet-4-6
    decision_contract:
      required_evidence: []
      min_confidence: 0.7
      max_risk: medium
      allow_missing_decision: false
```

A phase defined in workflow YAML can only use an agent defined in workflow
YAML; define the overlay's phases and agents together in the overlay.

Every `tools_allowlist` entry must also be in the manifest's
`permissions.tools`. `tool_policy` is passed to the provider in the run's
runtime contract; do not rely on it as a security boundary.

## Agent profile fields

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | What this agent does |
| `system_prompt` | string | Instructions for the agent |
| `role` | string | Semantic role |
| `mcp_servers` | list | MCP servers this agent can access |
| `tool_policy` | object | Allow and deny glob patterns |
| `approval_policy` | object | Routing for `animus.agent.request_approval`: `auto_allow` / `auto_deny` glob lists (deny wins) plus `default: ask\|allow\|deny\|llm`; `llm` uses a judge model (`evaluator_model`, `evaluator_instructions`) |
| `skills` | list | Skill identifiers to activate |
| `capabilities` | object | Boolean capability flags |
| `tool` | string | CLI tool |
| `model` | string | LLM model ID |
| `fallback_models` | list | Fallback models |
| `reasoning_effort` | string | `low`, `medium`, or `high`; mapped per provider |
| `permission_mode` | string | Provider permission/approval mode, forwarded verbatim (claude `--permission-mode`, codex `approval_policy`, gemini approval mode) |
| `timeout_secs` | int | Agent timeout |
| `max_attempts` | int | Retry attempts |
| `max_continuations` | int | Max continuations per phase |
| `extra_args` | list | Extra CLI arguments |

## Phase definition fields

| Field | Type | Description |
|-------|------|-------------|
| `mode` | string | `agent`, `command`, or `manual` |
| `agent_id` | string | Agent profile to use (workflow YAML also accepts `agent`; overlays do not) |
| `directive` | string | Instructions for the phase |
| `capabilities` | object | `mutates_state`, `writes_files`, `requires_commit`, and similar flags |
| `runtime` | object | Override tool, model, timeout, and related settings |
| `decision_contract` | object | Required evidence, confidence, and risk thresholds |
| `output_contract` | object | Expected output structure |
| `skills` | list | Additional skills to activate |
| `command` | object | Command definition for `mode: command` |
| `manual` | object | Manual approval config for `mode: manual` |

### Phase-level skills are applied at runtime

Phase `skills:` are no longer prompt-only hints: the daemon resolves and
stages their definitions per run, passes `ANIMUS_PHASE_SKILLS_DIR`, and syncs
the directory to compatible remote environments. The runner injects prompt
fragments, tool policy, MCP servers, args/env, and capabilities. Verify with
`animus output phase-outputs --workflow-id <id>` (requested vs applied vs
missing skills per phase).

Explicit skill names in workflow YAML (`phases.<id>.skills`,
`agents.<id>.skills`) that do not resolve against the project's skill sources
WARN (never error) at compile time and in `animus workflow config validate`.
Implicit builtin agent-profile defaults are exempt — pack-provided skill names
are legitimately absent until the pack installs.

## Decision contract

```yaml
decision_contract:
  required_evidence:
    - code_review_clean
  min_confidence: 0.7
  max_risk: medium
  allow_missing_decision: false
```

Evidence kinds include `tests_passed`, `tests_failed`, `code_review_clean`, `code_review_issues`, `files_modified`, `requirements_met`, `research_complete`, `manual_verification`, `no_changes_needed`, and `custom`.

## MCP servers and schedules

Declare both in a YAML file under `workflows.root` (or in
`runtime.workflow_overlay`):

```yaml
mcp_servers:
  jira:
    command: npx
    args: ["-y", "@my-org/jira-mcp"]   # your MCP server package

schedules:
  - id: my-org.my-pack/nightly-scan
    cron: "0 2 * * *"
    workflow_ref: my-org.my-pack/standard
    enabled: true
```

The manifest can also reference TOML server descriptors:

```toml
[[server]]
id = "jira"
command = "npx"
args = ["-y", "@my-org/jira-mcp"]
required_env = ["JIRA_BASE_URL", "JIRA_API_TOKEN"]
tool_namespace = "jira"
startup = "phase-local"
```

```toml
[mcp]
servers = "mcp/servers.toml"

[permissions]
mcp_namespaces = ["jira", "my-org.my-pack"]   # every tool_namespace AND the pack id

[secrets]
required = ["JIRA_BASE_URL", "JIRA_API_TOKEN"]   # every required_env
```

rc.55 validates MCP descriptors and checks the referenced schedule file
exists. Neither file populates runtime configuration. Put `mcp_servers:` and
`schedules:` under the pack's workflow YAML root and inspect the result.

```bash
animus --json workflow config get | jq '.data.workflow_config | {mcp_servers, schedules}'
```
