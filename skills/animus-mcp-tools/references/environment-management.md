# Environment management MCP contracts

Audited against CLI v0.7.0-rc.55 and Railway environment plugin v0.4.33.
Discover the connected schema before use. These dotted tools are on the
default `animus mcp serve` (no `--management` needed), so `teardown` and `reap`
are live destructive tools there. They are not in the actor-bound workflow
allowlist or the public Portal's flat MCP catalogue.

| Tool | rc.55 parameters |
|---|---|
| `animus.environment.list` | `environment?`, `project_root?` |
| `animus.environment.get` | `id`, `environment?`, `project_root?` |
| `animus.environment.teardown` | `id`, `environment?`, `project_root?` |
| `animus.environment.reap` | `all?`, `force?`, `dry_run?`, `older_than_secs?`, `environment?`, `project_root?` |

`id` identifies the provider substrate/service, not a workflow run. The
environment selector can fall back to the sole installed environment plugin
when no exact match exists. Verify which plugin and provider project it targets.
Do not invent a confirmation parameter for teardown; the tool being callable
does not establish that deletion was requested or that a node is unowned.

Default reap reads the journal's live-run set. With that evidence, Railway can
remove old healthy nodes whose owner is terminal/gone as well as dead nodes;
it protects known live owners and applies its age grace. A failed journal read
falls back to dead-only and is different from a successful empty live set.
`all:true, force:true` omits that journal live-run set; it is not the routine
way to include healthy leaks. Start with `dry_run:true` and reconcile each
candidate with run, checkpoint/lease, relay, publication and provider evidence.

Railway v0.4.33 inventory returns `run_id:null` and `image:null`; its `orphan`
flag reflects deployment state, not complete runtime ownership. Direct
teardown/reap deletes provider services and can bypass a recorded handle's
pre-teardown flush hook. Do not substitute it for workflow cancellation.
Use [node lifecycle and cleanup](../../animus-environment-operations/references/node-lifecycle-and-cleanup.md)
for the ownership and deletion procedure.

For a hosted Portal, use
[Portal remote-node operations](../../animus-portal-operations/references/remote-nodes.md).
If its catalogue lacks these tools, obtain the already-authorized trusted
management context or report that exact missing access while continuing
available diagnosis. Do not fabricate flat aliases, start a local management
server against a different project, or route raw `plugin/call` to bypass the
management boundary. Generic RPC does not add the CLI's journal protections.
