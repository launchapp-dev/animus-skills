---
name: animus-project-history-git
description: Inspect Animus execution history, Git repository and worktree state, repo-scope resolution, and destructive-operation approval records. Use for post-run forensics, worktree housekeeping, history cleanup, or approval round-trips; use animus-observability for live runtime evidence and animus-environment-operations for remote coder nodes.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# History, Git Inspection, and Approvals

Surface changes to know before reaching for older commands: the
`animus project` command group (list/active/get/create/set-active/rename/
archive/remove) was **removed in v0.5.14** — there is no project registry;
the daemon routes purely via git root + repo-scope. `animus git` was
**trimmed to inspection-only**: mutation verbs (`repo get/init/clone`,
`branches`, `status`, `commit`, `push`, `pull`, and `worktree
create/get/remove/pull/push/sync/sync-status`) are gone. Agent-driven
merge/PR/commit is expressed as `command:` phases running `git`/`gh` in
workflow YAML (the `post_success.merge` block was removed and now hard-fails
to parse).

## Repo Scope (replaces the project registry)

Project root resolution per command: `--project-root <PATH>` → git common
root for the cwd or linked worktree → cwd. Scoped runtime state lives at
`~/.animus/<repo-scope>/` (scope is `<repo-name>-<12-hex>`). To target a
different repo, pass `--project-root` on the individual command — there is
no global "active project" to switch.

## Execution History

```bash
animus history recent --limit 20
animus history task --task-id TASK-001 --limit 20
animus history get --id <history-id>
animus history search --task-id TASK-001 --status failed --limit 25
animus history search --workflow-id wf-abc --since 7d
animus history search --started-after 2026-05-01T00:00:00Z --started-before 2026-06-01T00:00:00Z
animus history cleanup --days 30
```

- `--since` takes a relative window (`7d`, `12h`, `30m`; bare numbers are
  seconds) and conflicts with `--started-after`. `search` also takes
  `--offset` for paging.
- History records carry a `run_id` when resolvable — pivot into the run's
  raw output with `animus output read --run-id <id>` (forensic chain:
  history → run events → artifacts via `animus output artifacts`).
- `history cleanup` trims only a legacy record store and normally removes
  nothing. History comes from the workflow journal; to remove old runs from
  history and disk use `animus workflow prune` / `animus workflow delete` —
  dry-run by default, `--yes` to delete.

History replaced the retired `animus errors` surface for post-run
investigation.

## Git Inspection

```bash
animus git repo list                        # "current" plus any legacy registry entries
animus git worktree list --repo current     # repository worktrees
```

In rc.55, `animus git worktree prune` checks the built-in task store for
done or cancelled tasks. A worktree linked only to a plugin-backed subject
can be missing from the candidate list. The dry run shows candidates and
their count. It omits reasons for skipped worktrees.

```bash
animus git worktree prune --repo current --dry-run
```

For a missing candidate, match the branch and path with `git worktree list`
and check `animus subject get --kind task --id TASK-001`. Verify no run still
uses it, check `git -C <path> status` and preserve any unpublished work.
Only for authorized cleanup of a finished task with a clean worktree, use
`git worktree remove <path>`. For listed candidates, review each path and
obtain the prune approval described below.

```bash
animus git worktree prune --repo current --confirmation-id <id>
animus git worktree prune --repo current --confirmation-id <id> \
  --delete-remote-branch --remote origin
```

Prune uses `git worktree remove --force`, so uncommitted work is lost. `--repo`
accepts `current` (or `.`) or a path; no command registers repo names. For
everything else (status, branches, commits, pushes), use plain `git`; Animus no
longer wraps those operations.

v0.7 note: worktree pruning covers **locally managed** task worktrees.
Runs pinned to an execution environment materialize their workspaces inside
remote nodes instead. Whole-run sessions, broker leases, and runner-owned
environments have different lifecycle owners; `worktree prune` does not
release them. Correlate run/checkpoint/lease/provider identity and publication
state before reclaiming a node. History deletion also does not establish
provider teardown. Use [node lifecycle and cleanup](../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
for the appropriate cancellation, retention, or residual-cleanup path.

`animus doctor --fix --yes` additionally removes orphan worktrees
(`git worktree remove --force`) as part of its remediations.

## Approval Records

`animus approval` (formerly `git confirm`; the hidden alias was removed in
v0.5.14) manages the records gating destructive operations.
When `git worktree prune` has candidates, it refuses to run until an approved
`prune_worktrees` record exists and its id is passed via `--confirmation-id`.
The record's `--repo-name` must match the `--repo` value you prune with:

```bash
animus approval request --operation-type prune_worktrees --repo-name current
animus approval respond --request-id <id> --approve --comment "OK to prune"
animus git worktree prune --repo current --confirmation-id <id>
animus approval outcome --request-id <id> --success --message "pruned"
```

- `respond` requires exactly one of `--approve` / `--reject` (omitting both
  errors "provide exactly one of --approve or --reject"); pass `--reject` to
  decline. For `outcome`, `--message` is **required** and `--success` is a
  flag: omit it to record failure.
  `request` takes optional `--context-json`; `respond` takes optional
  `--user-id`; `outcome` takes optional `--metadata-json`.
- The record schema still accepts the legacy operation types
  (`force_push`, `remove_worktree`, `remove_repo`, `hard_reset`,
  `clean_untracked`) for plugins that perform their own git mutations.
- This store is distinct from the agent human-in-the-loop inbox: approvals
  agents raise mid-run via `animus.agent.request_approval` are answered
  with `animus agent interactions answer <ID> --allow|--deny`, not here.

## Safety Notes

- Always `--dry-run` a worktree prune first; never prune worktrees with
  user changes unless the user approved that exact action.
- Triage combo: `animus status`, `animus daemon health`,
  `animus history recent`.
- All verbs answer `--json` with the `animus.cli.v1` envelope; exit codes
  follow the typed scheme (2 invalid input, 3 not found, 5 unavailable) —
  see `docs/reference/cli/exit-codes.md` in the animus-cli repo.
