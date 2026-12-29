---
name: animus-skill-authoring
description: Create or update Animus runtime skill definitions in YAML, including prompts, tool policies, capabilities, adapters, registries, and project/user scope. Use for `.animus` skill definitions consumed by Animus agents; do not use for Codex, Claude Code, or Agent Skills `SKILL.md` packages.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Skill Authoring

Skills control how Animus agents behave: prompts, tool policies, model preferences, MCP access, and capability flags.

Do not memorize the full schema before making progress. Start with a narrow edit, then open only the reference that matches the gap:

- Read [references/schema.md](references/schema.md) for field-level schema details.
- Read [references/examples.md](references/examples.md) for complete examples or workflow composition.
- Read [references/cli-and-registry.md](references/cli-and-registry.md) only for create, install, uninstall, search, publish, or registry work.

## Minimal pattern

Start from a small skill and add only the sections the task needs:

```yaml
skills:
  code-review:
    name: code-review
    description: Review code for correctness and risk.
    prompt:
      directives:
        - Flag correctness issues first.
    tool_policy:
      allow: ["Read", "Grep", "Glob"]
      deny: ["Write", "Edit", "Bash"]
    capabilities:
      is_review: true
      writes_files: false
```

## Authoring flow

1. Decide whether the skill is primarily about prompt shaping, tool access, model selection, or capability flags.
2. Scaffold with `animus skill create --name <slug> --description "..." --prompt "..."` (project scope by default; `--user` for cross-project), or start with the smallest viable YAML shape.
3. Add `prompt.directives` before reaching for a long `prompt.system`. `prompt.system` is appended to the agent's system prompt; it does not replace it.
4. Keep tool policies tight and explicit. On workflow phases a skill's `tool_policy` replaces the agent profile's policy instead of merging with it, so repeat the agent's `deny` entries.
5. Add adapters only when the behavior must differ by CLI tool.
6. After a workflow run, verify the skill actually applied with `animus output phase-outputs --workflow-id <id>` — its Skills block shows requested vs applied (with contribution kinds) vs missing.

## Where skills apply

- **Workflow phases** — `phases.<id>.skills` and `agents.<id>.skills` resolve daemon-side at dispatch (union, phase entries first). The daemon stages resolved definitions in a per-run directory and passes `ANIMUS_PHASE_SKILLS_DIR`. Broker preparation can sync that directory through `skills_sync_dir` metadata; whole-run remote sessions in runner 0.4.74 sync staged files before `exec_session`. Verify requested/applied/missing records instead of assuming a local installation reached the node. The former JSON environment payload was removed because large values could prevent process spawn. A missing skill name records a warning plus `missing` metadata rather than failing autonomous dispatch. Typo'd explicit `skills:` names also warn at `animus workflow config validate` / `compile` time (`validate` exits 0 either way; read `data.warnings`).
- **Ad-hoc runs** — `animus agent run --skill <name>` and `animus chat send --skill <name>` apply the FULL skill: prompt prefix/suffix/directives wrap the prompt, `prompt.system` rides the session system prompt, `extra_args` / `env` / `codex_config_overrides` graft onto the launch, and the skill's `model` / `timeout_secs` apply when not explicitly given. An unknown `--skill` name is an error here. Precedence: explicit CLI flags / context-json > skill > defaults; a caller-supplied `--runtime-contract-json` disables skill application entirely.

Source precedence on both paths is project > user > installed > agent-host
(prompt text only). In rc.55, `skill install --name` can write a project
`SKILL.md` that shadows the full installed definition. For structured
directives, MCP servers or tool policies, keep the reviewed YAML in
`.animus/config/skill_definitions/` and verify the resolved source with
`animus --json skill info --name <name>`. See the
[registry reference](references/cli-and-registry.md#install-a-skill) for checks.

Hosted Portal agents resolve the deployed registry, not the operator's local
skill checkout. Check `skill_list`/`skill_info` and installed origins; a pinned
seed must be advanced through its release path for durable delivery. See
[Portal skill/runtime verification](../animus-portal-operations/references/remote-nodes.md).

## Rules

1. Keep one skill focused on one behavior.
2. Prefer composable `directives` over large system prompts.
3. Restrict destructive tools by default unless the skill is explicitly mutating.
4. Put project-specific skills in `.animus/config/skill_definitions/`.
5. Put personal preferences in `~/.animus/config/skill_definitions/`.
6. Check that a definition loaded, and from which source, with `animus skill info --name <name>`. An invalid file is skipped with only a stderr warning.
7. Tag skills for discoverability only when tags add real value.

If the task expands into registry operations or a complex schema question, open the matching reference file instead of reading all references preemptively.
