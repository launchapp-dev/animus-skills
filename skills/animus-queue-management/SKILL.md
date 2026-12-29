---
name: animus-queue-management
description: Inspect and operate the Animus dispatch queue, including enqueue, hold, release, drop, reorder, deferred work, capacity, and duplicate prevention. Use when controlling admission or queue state; use animus-task-management for task content/status and animus-workflow-authoring for the workflow being dispatched.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Queue Management

The dispatch queue controls what work the daemon picks up next. Subjects can be
tasks, requirements, or custom dispatches. Task and requirement records now come
from `subject_backend` plugins; create them through `animus subject ...` before
enqueueing their ids. The queue itself is a required-role plugin
(`launchapp-dev/animus-queue-default`, installed by `animus plugin
install-defaults`); the daemon's plugin preflight refuses to start the
daemon without it.

CLI 0.7 needs `animus-queue-default` v0.4.0 or later (fenced leases); CLI 0.6.x
stays on v0.3.3. With an older queue installed, preflight fails with exit 2 and a
`reason`. `install-defaults` and `--auto-install` skip installed plugins, so
upgrade it explicitly:

```bash
animus plugin install launchapp-dev/animus-queue-default@v0.4.0 --force
```

Dispatch is event-driven: `animus queue enqueue` and `animus queue release`
(and their MCP equivalents) send a fire-and-forget `daemon/nudge` to the
daemon, so pickup is effectively immediate — `--interval-secs` is only a
fallback heartbeat, not the dispatch latency.

## Queue Entry States

```
pending (deferred) → pending, leasable (when --at run_at passes)
pending → assigned → (removed on completion)
pending → held → pending (released)
any → dropped (via animus queue drop)
```

`deferred` is not a separate state: it is the not-yet-leasable subset of
`pending` (entries whose `--at run_at` has not passed), matching the
`(N deferred)` annotation in `queue stats`.

## CLI Commands

### List Queue
```bash
animus queue list
```

Shows each entry's `subject_id`, status, and selected metadata. The rc.55
empty-queue hint uses removed flags. Use `animus queue enqueue --subject-id task:TASK-001`.

### Queue Stats
```bash
animus queue stats
```

Returns: total, pending, assigned, held counts. When any entries are
scheduled but not yet due it also prints `(N deferred)` — `deferred` is a
subset of `pending` that is not yet leasable.

### Enqueue
`animus queue enqueue` enqueues a subject dispatch by subject id or custom
title (`--subject-id` / `--title` are mutually exclusive):

```bash
animus queue enqueue --subject-id TASK-001
animus queue enqueue --subject-id task:TASK-001 --workflow-ref animus.task/quick-fix

# Requirement — name the workflow explicitly (see the upgrade note below)
animus queue enqueue --subject-id requirement:REQ-039 --workflow-ref animus.requirement/plan

# Any custom/dynamic kind — the kind prefix routes to that kind's backend
animus queue enqueue --subject-id blog:BLOG-001 --workflow-ref publish-blog

# Custom subject
animus queue enqueue --title "Run nightly build" --description "Verify the release branch" --workflow-ref ops
```

> **Upgrading from 0.6.** `--task-id` / `--requirement-id` (and the `task_id` /
> `requirement_id` MCP params) are removed in 0.7. Use `--subject-id` with a
> qualified `kind:ID`, or a bare id (the subject router resolves the kind by
> probing backends). Task and requirement are now ordinary kinds: a requirement
> enqueued without `--workflow-ref` uses the project **default** workflow, not
> `animus.requirement/plan`, so always name the workflow.

The daemon picks up pending entries and assigns them to agents. `--subject-id`
enqueues a subject of **any** kind: the kind prefix is trusted, the queue
lease and runner resolve the subject via that kind's backend (`<kind>/get`).

A task must be `ready` or `in-progress` as reported by its backend, or enqueue
fails; change its status first. A subject that sets `git_repo` must also set
`git_ref` (or `base_ref`), and must not set git fields without `git_repo`. Two
entries for the same repository and head branch never run at the same time; the
default head is `animus/<native-id>`.

Subjectless runs do not work in rc.55 with the default plugins:
`animus queue enqueue --adhoc` fails fast, and the default runner rejects
`animus workflow run` with no subject. For ad-hoc work use a custom subject:
`animus queue enqueue --title "..." --workflow-ref <ref>`.

Deferred dispatch flags:

```bash
# Schedule for later (RFC 3339 or an offset like 30m, 2h); stays pending until due
animus queue enqueue --subject-id TASK-001 --at "2026-06-18T18:00:00Z"

# Grace window after --at; if still pending past --at + window the entry is
# dropped instead of dispatched. REQUIRES --at.
animus queue enqueue --subject-id TASK-001 --at "2026-06-18T18:00:00Z" --expire-after 30m

# Attach structured input forwarded to the workflow
animus queue enqueue --subject-id TASK-001 --input-json '{"branch":"main"}'
```

A not-yet-due `--at` entry is listed as `pending` and counted as deferred until
its `run_at` passes, then becomes leasable like any other pending entry.

The queue is queue-only: enqueued entries lease into free pool headroom as
slots free up (see [Queue Capacity](#queue-capacity)). There is no `auto_run_ready` gate —
that key was removed; a `ready` subject status never auto-dispatches on its
own.

### Hold / Release / Drop (bulk)
`hold`, `release`, and `drop` take one or more subject ids as positional
arguments, or `--all --yes` to target every eligible entry (`hold`: pending,
`release`: held, `drop`: pending/held/assigned). Each id is processed
independently — per-item failures do not stop the batch, results are
summarized, and the exit code is non-zero if any item failed. The legacy
`--subject-id <ID>` flag form still works and may be combined with
positional ids. `--all` covers at most 500 entries per call; repeat it on a larger
queue.

```bash
animus queue hold TASK-001 TASK-002 TASK-003
animus queue release TASK-001
animus queue release --all --yes
animus queue drop TASK-001 TASK-002
animus queue drop --all --yes
animus queue hold --subject-id TASK-001   # legacy flag form
```

`--yes` skips the confirmation prompt required by `--all` (required in
scripts, CI, and `--json` pipelines). With `--json`, the envelope carries
per-item results (`requested`, `succeeded`, `failed`, `items[]`); partial
failures emit an error envelope with the same payload under
`error.details`.

Use `drop` to remove entries regardless of status, including stale
assigned entries that are stuck. Dropping an assigned entry does not cancel its
workflow; for a live run use `animus workflow cancel`.

### Reorder
Set dispatch priority order:
```bash
animus queue reorder --subject-id task:TASK-003 --subject-id task:TASK-001 --subject-id task:TASK-002
```

Repeat `--subject-id` in the exact order you want the daemon to consider. Named
entries move to the front; only pending and held entries can move. In rc.55
`reorder` needs the qualified id exactly as `queue list` prints it: a bare id is
ignored and the command still exits 0. Run `animus queue list` again and
compare the order with the request, including any IDs that were skipped.

## MCP Tools

| Tool | Purpose |
|------|---------|
| `animus.queue.list` | List all queue entries |
| `animus.queue.stats` | Aggregate queue metrics |
| `animus.queue.enqueue` | Add a dispatch to the queue |
| `animus.queue.hold` | Hold one or more pending entries (`subject_id` or `subject_ids[]`) |
| `animus.queue.release` | Release one or more held entries (`subject_id` or `subject_ids[]`) |
| `animus.queue.drop` | Remove one or more entries, any status (`subject_id` or `subject_ids[]`) |
| `animus.queue.reorder` | Set dispatch order (`subject_ids[]`, qualified ids only) |

`hold` / `release` / `drop` accept either a single `subject_id` or a
`subject_ids[]` array and route through the same bulk path as the CLI.

### MCP Examples

```json
// Enqueue a task
{ "subject_id": "task:TASK-042" }

// Enqueue with workflow override
{ "subject_id": "task:TASK-042", "workflow_ref": "animus.task/quick-fix" }

// Enqueue a dynamic-kind subject
{ "subject_id": "blog:BLOG-001", "workflow_ref": "publish-blog" }

// Drop a stuck entry
{ "subject_id": "TASK-042" }

// Bulk hold
{ "subject_ids": ["TASK-042", "TASK-043"] }
```

(`animus.queue.enqueue` params: `title`, `subject_id`, `description`,
`workflow_ref`, `input` (structured, preferred), `input_json`,
`idempotency_key`, `run_at`, `expire_after`, `project_root`.)

## Patterns

### Queue Draining
When all pending entries are processed, the queue is empty. Refill it by
enqueueing task or requirement subjects directly, or by running whatever
workflow/schedule in your project is responsible for planning work.

### Stale Assigned Entries
An entry that stays `assigned` with no run for it in `animus status` is stale. Drop it, then enqueue the subject again:
```bash
animus queue drop TASK-XXX
```

### Duplicate Prevention
The default queue keeps one live entry per subject. While a subject is pending,
held, or assigned, another enqueue adds nothing: it returns the existing entry
with `enqueued: false` and a warning, and exits 0. The new workflow, input, and
schedule are discarded, so check `enqueued`, not the exit code. To change them,
drop the entry and enqueue again.

`--idempotency-key` makes a retry return the original receipt even after the entry
finishes; the same key with different content is an error. Pair it with an absolute
`--at`: an offset like `30m` resolves to a new time on each call and conflicts.

### Queue Capacity
Queue dispatch supports at most five concurrent queue leases in rc.55.
A smaller pool can reduce that limit. Increasing the pool above its recorded
startup size requires a daemon restart to affect queue dispatch. Remaining
entries stay pending until capacity frees up.
