# Portal and remote-node skill evaluation — 2026-09-23

Updated 14 relevant skills following a source and live-surface audit of Animus
CLI v0.7.0-rc.52, workflow runner v0.4.74, Railway environment plugin v0.4.33,
and Portal source `4e20584abb5143bf9ac0af58b6105f9de708f7ea`. The guidance names
these as audited baselines and instructs operators to verify their deployment.
Other skills retain their previous rc.50 metadata; this is a focused update.

## Coverage and changes

| Skills evaluated and updated | Decision-changing corrections |
|---|---|
| [Portal operations](../skills/animus-portal-operations/SKILL.md) | Dedicated node procedure; actual Portal tool discovery and management-access boundary; lossy Team authoring; effective image and deployed skill-seed verification |
| [Environment operations](../skills/animus-environment-operations/SKILL.md) | Three execution owners, run-ID acquisition, restart adoption, journal-aware reap, random session-node mapping, publication retention, cancellation versus raw deletion |
| [Workflow authoring](../skills/animus-workflow-authoring/SKILL.md), [workflow patterns](../skills/animus-workflow-patterns/SKILL.md) | Candidate validation and `data.valid`; placement round-trip limits; broker phase-override limits; bare-node checkout; verification proportional to the requested change |
| [MCP tools](../skills/animus-mcp-tools/SKILL.md), [MCP setup](../skills/animus-mcp-setup/SKILL.md) | Exact environment parameters; management-only versus actor-bound tools; no invented Portal aliases; generic RPC is not an equivalent owner-aware cleanup operation |
| [Configuration](../skills/animus-configuration/SKILL.md), [daemon operations](../skills/animus-daemon-operations/SKILL.md) | EXEC versus DELEGATE, image versus parent runtime, broker leases versus session bindings, adoption/terminal cleanup rather than unconditional restart destruction |
| [Troubleshooting](../skills/animus-troubleshooting/SKILL.md), [observability](../skills/animus-observability/SKILL.md) | Run/checkpoint/lease/provider/publication correlation; missing PID or `orphan` flag does not establish safe deletion; precise missing-observation reports |
| [Project history/Git](../skills/animus-project-history-git/SKILL.md) | Local worktree/history cleanup does not release remote resources |
| [Plugin operations](../skills/animus-plugin-operations/SKILL.md), [cost operations](../skills/animus-cost-operations/SKILL.md) | Optional preflight role versus required resolved execution; parent/plugin/image identity; retained infrastructure versus model-spend totals |
| [Runtime skill authoring](../skills/animus-skill-authoring/SKILL.md) | Broker and whole-run skill synchronization differ; verify applied/missing records and the deployed registry rather than laptop source |

Shared detail lives in three new references:

- [Portal remote-node operations](../skills/animus-portal-operations/references/remote-nodes.md)
- [Node lifecycle and cleanup](../skills/animus-environment-operations/references/node-lifecycle-and-cleanup.md)
- [Environment management MCP contracts](../skills/animus-mcp-tools/references/environment-management.md)

## Independent behavioral evaluation

An independent agent received the revised skills and five operator requests,
without the prior audit conclusions or intended answers. It used read-only
files, not live services. Evaluation covered:

| Scenario | Observed outcome |
|---|---|
| Portal-MCP-only cleanup of a running run with no local PID and `orphan=true` | Used accessible diagnosis, preserved the live claim, and identified missing host/provider evidence rather than inventing tools or deleting the node |
| Rename a workflow with environment, workspace, routing and publication metadata | Rejected lossy serializers, preserved the requested narrow diff, and sought a verified lossless source/publication path |
| Parent upgraded but nodes and Portal skills remain old | Separated manifest/effective/provider image evidence from installed skill names and pinned origins |
| Same-subject acquisition stalls and suggested forced reap | Investigated each run ID and shared readiness; used ownership evidence and dry-run rather than treating restart/force as routine repair |
| Two repositories and a larger environment in phase two | Required explicit checkout and verified execution mode; proposed a supported fixed-node or separate-run design rather than promising node migration |

The evaluator identified three remaining gaps. The final edits make canaries
conditional on changed execution behavior and existing authorization, explicitly
state that no generic raw-source export plus Portal-preserving apply recipe was
established, and add exact workflow-checkpoint commands while distinguishing
host phase-session files and provider-only observations. Opaque handle metadata
is excluded from diagnostic output because it may carry credentials.

Follow-up evaluation confirmed all three gaps resolved, including consistent
verification rules for metadata-only repairs through the exceptional SQL path.
It found no blanket requirement to seek approval again for an already
authorized action.

These evaluations check operator decisions, not exact wording. They neither
provisioned nodes nor exercised production cleanup. Documentation describes
current limitations; it does not implement fixes to the Portal serializers,
node-image helper, or missing public node controls.

## Structural verification

- Repository validator: all 31 skills and Codex sidecars passed, including
  relative reference resolution.
- Skill Creator `quick_validate.py`: all 31 skills passed using temporary
  PyYAML dependencies, without changing the user's Python environment.
- Version-metadata fixtures: both rc.50 and rc.52 accepted; empty, `main`, and
  `latest` rejected. The validator now accepts explicit per-skill versions
  rather than forcing a single hard-coded bundle baseline.
- Version-pinned source links were checked against the audited snapshots.
- `git diff --check` passed.

## Delivery boundary

Local Codex skill directories are symlinks to this repository, so the edited
files are available through those installations. The hosted Portal resolves a
separate pinned registry. These changes ship in **v3.3.0**;
delivery there requires publishing the skill revision, advancing the Portal
seed through its release process, and verifying installed names/origins after
activation. Source edits alone do not claim that rollout completed.
