# Changelog

## 3.3.2 — 2026-12-28

This patch updates 21 skills for Animus CLI **v0.7.0-rc.55**. The CLI,
runner and plugin version targets remain unchanged.

### Corrections for Animus CLI 0.7.0-rc.55

- Corrected the v3.3.1 budget guidance. An unchanged cap can stay silent
  after a phase advance or pause again when the phase that recorded it
  reruns. Earlier attempts can count toward daily spend under separate
  workflow IDs. Repeated cost reports can inflate breach counts.
- Clarified the startup timeout, live pool changes, five-lease queue limit,
  agent reporting, queue order checks and worktree pruning for plugin tasks.
  Repeating `daemon start` on a live daemon can clear a manual pause.
- Updated setup, pack, approval and plugin trust guidance. Added checks for
  omitted YAML fields, stale CLI hints and incomplete installed skill files.

### Verification

All 31 skills passed the repository and Codex validators. The starter
workflow, model routing, budget and pack support examples passed in
isolated rc.55 projects.

## 3.3.1 — 2026-12-28

Full audit of the skills against animus-cli **v0.7.0-rc.55** (runner 0.4.74,
queue 0.4.0, Railway environment 0.4.33). 28 of 31 skills now target rc.55.
Not re-audited: `animus-portal-operations` (rc.52), `document-author` and
`transcript-cleanup` (rc.50).

### Fixed
- **Local use:** the skills no longer describe v0.7 features as Portal-only or
  "local" as 0.6.x. `--subject-id`, `environment`, the budget tools, and
  `subject update --title/--data` work on any v0.7 CLI.
- **Approval rules:** `approval_policy` patterns match the tool name (`Bash`),
  not the shell command. The old `auto_deny: ["git.push*"]` example did not
  block a push. If you copied it, use `default: ask` and leave `Bash` out of
  `auto_allow`.
- **Budgets:** documented rework and resume behavior, corrected above.
  Token caps must be written without underscores (`1000000`).
- **Setup and packs:** the starter workflows now validate. The first-party
  `animus.task`, `animus.requirement`, and `animus.review` packs need agents
  and phases that rc.55 no longer ships; the skills say how to supply or
  disable them.
- **Daemon start:** rc.55 needs queue plugin v0.4.0 or later, and
  `install-defaults` does not upgrade an older one. The fix command is included.
- **Commands:** `workflow list` uses `--subject-id`, `agent control` is
  documented as unavailable, `agent run --detach` still blocks, and per-user
  chat uses `--actor-json`.
- **Plugin security:** `animus install` / `animus add` auto-trust unknown
  publishers on an interactive terminal. Daemon discovery skips project-local
  plugins, but dispatch falls back to a workflow runner in
  `<project>/.animus/plugins/` when none is discovered, so don't use
  `--skip-preflight` in a repo you did not write.
- **Validation:** `workflow config validate` exits 0 even when the config is
  invalid, so the skills now check `data.valid`.

### Changed
- MCP parameter tables match the live rc.55 tool schemas.
- Workflow references state which YAML fields the local config plugin drops
  and which fields parse without having any effect.

## 3.3.0 — 2026-12-28

Remote-node and Portal operations audit. 14 skills target animus-cli
**v0.7.0-rc.52** (runner 0.4.74, Railway environment 0.4.33); the other 17
retain their v0.7.0-rc.50 baseline.

### Changed
- Audited Portal/remote-node operations against CLI rc.52, runner 0.4.74,
  Railway environment 0.4.33, and Portal source dated 2026-09-23.
- Added Portal node and environment lifecycle references; corrected execution
  modes, run-ID ownership, restart adoption, journal-aware reap, retained
  publication work, and the distinction between workflow cancellation and
  raw provider deletion across related operations skills.
- Documented missing dedicated Portal node controls, actor-bound MCP limits,
  lossy Team authoring paths, node-image activation verification, and pinned
  skill-registry delivery. Updating these skills does not deploy Portal fixes.
- Version metadata now supports explicit per-skill audit baselines instead of
  forcing every skill to claim rc.50.
- Synchronized the Claude plugin and marketplace manifest versions with the
  release; they had remained at 2.3.0 and 3.0.0.

## 3.2.0 — 2026-09-23

Targets animus-cli **v0.7.0-rc.50** plus current animus-launchapp behavior.

### Added
- `document-author` skill: authoring policy for the author-document workflow —
  draft an xlsx/pptx/docx spec, render and store it with `store_document`, and
  record it as a `document` subject via `create_subject` (JSON-object `data`).

### Changed
- Rebaselined `animus-workflow-authoring`, `animus-workflow-patterns`, and
  `animus-portal-operations` around the current runtime: new optimal-patterns,
  portal runtime/authoring, and runtime/lifecycle references replace the old
  patterns-and-examples reference.
- Reworked all 31 skills around the portable Agent Skills frontmatter subset,
  explicit activation/exclusion descriptions, string-valued rc.50 metadata,
  and Codex-specific `agents/openai.yaml` sidecars.
- Split the bootstrap, configuration, daemon-operations, and troubleshooting
  entrypoints into concise routers plus on-demand references; no `SKILL.md`
  now exceeds the repository's 400-line limit.
- Added a cross-harness authoring contract and a dependency-free validator for
  frontmatter, discovery descriptions, Codex sidecars, entrypoint size, and
  relative Markdown links.

## 3.1.0 — 2026-07-23

Not tagged separately at the time; tagged retroactively alongside 3.2.0.

### Changed
- Deep-dive alignment audit of all 29 skills against three ground truths: ao-cli `main` (v0.6.33 — the current local-install line), the v0.7.0-rc line (tags rc.19–rc.27), and the animus-launchapp portal source (deploys ao-cli v0.7.0-rc.27 / workflow-runner v0.4.49 / animus-environment-railway v0.4.15). All `animus_version:` pins bumped rc.18 → rc.27.
- **Dual-line fencing convention:** the skills keep documenting the v0.7-rc/portal surface, but every rc-only claim now carries a "(v0.7-rc/portal only — on 0.6.x local installs use X)" fence: `--subject-id`-only dispatch, `subject update --title/--data`, `queue enqueue --adhoc`, `animus.budget.get/set`, `mcp tools`/`mcp call`, execution environments, signature-policy env + fail-closed TOFU, multi-kind plugins, `workflow config phase-set`, `prompt render --subject-id`, fan-in `ANIMUS_DEPENDS_ON`.
- **Factual fixes (wrong on every line):** only `sql_execute` is admin-gated on the portal (`sql_query`/`list_tables`/`describe_table` are read-scope); the portal admin-only set fully enumerated (trigger_*, queue_drop/reorder, daemon_pause/resume, agent_control, plugin mutators, kind management, note reviewer tools); `daemon start --resume-interrupted` deleted (exists on no line); `approval_policy.default` gains the missing `llm` mode (+ `evaluator_model`/`evaluator_instructions` — mainline v0.6); flavor manifest example gains the required `[config_source]` section (was non-bootable); `workflow list` example fixed (`--task-id` on 0.6.x; qualified `task:ID` with `--subject-id` on rc); "params are camelCase" scoped to dispatch/team tools (trigger_*/kind/run_events are snake_case).
- **Portal tool census:** portal-launchapp-tools.md now tables every live family — trigger CRUD (`trigger_{list,create,update,delete,test}`), knowledge notes (`note_*`), documents, subject-kind management, SQL, packs, plugins, `run_events`/`knowledge_search`/`logs_tail`/`daemon_pause`/`daemon_resume` — plus the durable runtime root (`/data/runtime`) story.
- **Mainline (v0.6.x) capabilities added:** chat `--as-user`/`--visibility`/`--actor-json` + `conversation_store` plugin; `agent approve-hook` command-hook enforcement; v0.6.31 cost attribution (conversation-stamped enqueue, OpenRouter prefix strip); v0.6.32 reboot-safe runner liveness; v0.6.33 handshake stderr capture + spawn retry; `secret migrate` + device-encrypted backend; owner-scoped schedules; journal `subject_id`; `warn_skill_pins_model` (skill-authoring examples de-pinned — skills should be model-agnostic); `config_source` added to every preflight role enumeration; init no longer scaffolds workflow YAML (v0.6.4).
- **Model-roster rule:** no skill claims a concrete model id as the current default; alias-based wording pointing at the protocol routing table.

## 3.0.0 — 2026-07-15

### Changed
- Re-baselined every skill from Animus CLI **v0.5.21** to **v0.7.0-rc.18** and the current portal (animus-launchapp) MCP surface. Full ground truth and task list in `docs/plans/2026-07-15-v0.7-rebaseline.md`. Highlights:
  - **Dispatch:** `--task-id`/`--requirement-id` (CLI) and `task_id`/`requirement_id` (MCP) replaced by `--subject-id`/`subject_id` with qualified `kind:ID` values everywhere; requirement dispatch no longer defaults to `animus.requirement/plan`.
  - **Plugin model:** `animus.toml` manifest + `animus install/add/remove`; `.animus/plugins.lock` is the source of truth (schema 2.0, per-target integrity) and `plugins.yaml` a derived projection; avm owns kernel upgrades for managed installs.
  - **Workflow YAML:** `workspaces:`, `environment_routing:`, workflow/phase `environment:`+`workspace:`, `approval_policy.default: llm`, `retry_on`/`no_retry_on`, schedule `owner_id`, custom verdict routing, OAuth `client_secret_env`.
  - **Execution substrate:** cross-phase environment broker (one ephemeral node per run; command phases execute in it) documented alongside the local-worktree model.
  - **Portal MCP:** `team_*`, `script_*`, `skill_*`, `phase_context_schema`, paginated `list_subjects`, budget get/set; plugin renames (`animus-subject-postgres` → `animus-postgres`); new `animus-subject-mcp` and `animus-environment-railway` plugins; Claude/Codex subscription connections (no Gemini connection — removed upstream).
- New skills: `animus-environment-operations`, `animus-portal-operations`.

## 2.3.0 — 2026-06-11

### Changed
- Aligned the skill set with the Animus v0.5.13 surface: `animus task`/`animus requirements` examples moved to the unified `animus subject --kind <kind>` surface; removed MCP families (`animus.task.*`, `animus.requirements.*`) replaced with `animus.subject.*`; `.ao/` → `.animus/` and `~/.ao/<scope>/` → `~/.animus/<repo-scope>/` paths everywhere; daemon settings pointed at `~/.animus/<repo-scope>/daemon/pm-config.json`; dead daemon-block `auto_merge`/`auto_pr`/`auto_commit_before_merge`/`auto_prune_worktrees` keys removed from every example (merge/PR policy is per-workflow `post_success.merge`); `animus setup` references replaced with `animus init` (`--walkthrough`, `--install-packs`); canonical detail verbs adopted (`pack info`, `skill info`); `pack uninstall` / `skill uninstall` documented; queue bulk operations (positional ids, `--all --yes`, `subject_ids[]`) documented; pack refs renamed `ao.*` → `animus.*` and `pack.toml` `ao_core` → `animus_core`; bundled-pack claims replaced with the extracted `launchapp-dev/animus-pack-*` reality.

## 2.2.0 — 2026-05-06

### Added
- `/animus-bootstrap` — new user-invocable skill that walks a project from idea to running autonomous engineering team. Interviews the user (project shape, work character, cadence, risk tolerance, mission, kill criterion, model routing), then writes VISION.md, registry.yaml, AGENT_PRINCIPLES.md, agents/phases/workflows/schedules/mcp-servers YAML, scripts (`repo-health.sh`, `sweep-dispatch.sh`), reports/ directory scaffolding, CLAUDE.md/AGENTS.md project section, and verifies end-to-end with a real smoke-test task watched live via `animus daemon stream`. 13-phase flow, atomic commits between phases. Distinct from `/animus-setup` (minimal) — use bootstrap when committing a project to autonomous operation.
- Substantially expanded `animus daemon stream` coverage in `animus-daemon-operations`: full filter matrix, category cheat sheet (`llm`/`phase`/`schedule`/`queue`/`runner`/`daemon`/`agent`/`task`), five production stream patterns including jq pipelines, stream-vs-events-vs-logs decision table.
- New "Watching the Conductor Work" section in `animus-workflow-patterns` connecting the stream to autonomous-loop debugging — sweep diagnostics, dual-brain cost watch, real-time rework detection.
- 258 new lines of conductor patterns in `animus-workflow-patterns`: AGENT_PRINCIPLES.md as stable prompt anchor, kill criteria + ship score discipline (the three-sweep rule), reports directory convention, worktree + `<surface>:<action>` task title conventions, per-model implementation routing (implement/implement-codex/implement-opus/implement-haiku), scan-type read-only producers, Shape A vs Shape B review-then-rework, chained creative pipelines, multi-surface deploy with fail-fast healthcheck, and 8 production anti-patterns.

## 2.1.0 — 2026-05-04

Defensive namespace pass: every skill now starts with `animus-`. Continuation of the v2.0.0 rebrand — separate version because the slash command surface changed again.

### Breaking
- Every skill renamed with an `animus-` prefix to prevent collisions with skills from other plugins (gstack, etc.). Slash commands change accordingly:
  - `/setup-animus` → `/animus-setup` (also dropped the redundant suffix)
  - `/getting-started` → `/animus-getting-started`
  - `/mcp-setup` → `/animus-mcp-setup`
  - `/workflow-authoring` → `/animus-workflow-authoring`
  - `/pack-authoring` → `/animus-pack-authoring`
  - `/skill-authoring` → `/animus-skill-authoring`
  - `/troubleshooting` → `/animus-troubleshooting`
- Auto-invoked skills change identically: `configuration` → `animus-configuration`, `task-management` → `animus-task-management`, etc.

### Migration
Re-run `./setup` from your animus-skills clone — it auto-removes the dangling un-prefixed symlinks left over from v2.0.0 and creates the new `animus-*` ones in their place.

### Internal
- Cross-references between skill files updated (`../mcp-tools/SKILL.md` → `../animus-mcp-tools/SKILL.md`, etc.).
- Setup script `host_skills_dir` host paths verified against `~/.codex/skills/`, `~/.config/opencode/skills/`, `~/.cursor/skills/` on a real machine — all three confirmed correct.

## 2.0.0 — 2026-05-04

Breaking rebrand from AO to Animus, plus the conductor pattern docs and a multi-host install script.

### Breaking
- CLI binary renamed from `ao` to `animus`. Update any scripts that call `ao …` directly.
- MCP tool prefix renamed from `ao.*` to `animus.*` (e.g. `ao.workflow.run` → `animus.workflow.run`).
- MCP server name in `.mcp.json` changed from `"ao"` to `"animus"`. Claude Code permission ids likewise: `mcp__ao__ao_*` → `mcp__animus__animus_*`.
- Slash command `/setup-ao` renamed to `/animus-setup`. Skill directory `setup-ao/` renamed to `setup-animus/`.
- Plugin name changed from `ao-skills` to `animus-skills`. GitHub repo renamed to `launchapp-dev/animus-skills` (HTTPS redirects from the old URL still work).

### Unchanged on purpose
- `.ao/` config directory and `AO_*` env vars are kept — upstream `animus-cli` still uses them.
- Bundled pack IDs (`ao.task`, `ao.review`, `ao.requirement`) and the `ao_core` field in `pack.toml` are kept — those remain the Rust-side identifiers in upstream.

### Added
- `setup` shell script — one-command install for Claude Code, OpenAI Codex CLI, OpenCode, Cursor, Slate, Kiro. Auto-detects installed hosts, installs the `animus` CLI, creates per-skill symlinks, and writes a project-local `.mcp.json`. Supports `--host`, `--no-cli`, `--no-mcp`.
- One-paste install prompt in README — paste into a fresh Claude/Codex session and the agent does the clone + setup itself.
- Conductor / sweep pattern documentation in `workflow-patterns/SKILL.md`: single-daemon SDLC, dual-brain product owner cross-check, `qa-changes` rework gate, scheduled specialists (memory-curator, competitive-scan, e2e-periodic), sweep scripts (`repo-health.sh`, `sweep-dispatch.sh`).
- Conductor system-prompt skeleton in `agent-personas/SKILL.md` — six-section structure (READ FIRST, Mission, Sweep Priorities, Self-Check, Project Root, Managed Repos, Output) plus specialist prompts for updater, scanner, syncer, and implementer-codex.

### Changed
- `mcp-setup/SKILL.md` switched from dev paths (`target/debug/animus`) to production install (`~/.local/bin/animus`, `which animus`).
- README rewritten around the 30-second one-paste install with explicit power-user fallback.

### Fixed
- `setup` script now creates per-skill symlinks (`<host>/skills/<name>`) instead of a whole-repo symlink (`<host>/skills/animus-skills`). Hosts discover skills flat — the previous layout buried every `SKILL.md` one level too deep and the host loader silently skipped them all. Idempotent re-runs detect existing symlinks (including from a parallel clone) and clean up legacy whole-repo symlinks automatically.

### Internal
- Untracked `.claude/settings.local.json` (per-machine, contained user-specific paths). Added to `.gitignore`.
