---
name: animus-pack-authoring
description: Create or update installable Animus workflow packs, including `pack.toml`, workflow exports, runtime overlays, MCP descriptors, schedules, and marketplace metadata. Use when packaging reusable Animus workflows for distribution; use animus-workflow-authoring for project-local workflow design and animus-flavor-operations for plugin bundles.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Pack Authoring

Workflow packs bundle reusable Animus workflows, runtime overlays, and optional MCP integrations.

Do not read the full pack manual before starting. Open only the reference that matches the file you are editing:

- Read [references/manifest.md](references/manifest.md) for `pack.toml` structure and field definitions.
- Read [references/runtime-and-workflows.md](references/runtime-and-workflows.md) for workflow exports, overlays, decision contracts, or MCP server descriptors.
- Read [references/operations.md](references/operations.md) only for install, uninstall, dependency resolution, pin, registry/publish, first-party pack, or schedule questions.

## Minimal pack shape

Start with the smallest viable pack:

```text
my-pack/
├── pack.toml
├── workflows/
│   └── workflows.yaml
└── runtime/
    └── agent-runtime.overlay.yaml
```

## Authoring flow

1. Pick the pack kind: `domain-pack`, `connector-pack`, or `capability-pack`.
2. Write a minimal `pack.toml`.
3. Export one working workflow before adding more variants.
4. Add runtime overlays only for the agents and phases the pack actually needs.
5. Declare permissions and secrets early so activation failures are explicit.
6. Declare `[[dependencies]]` (other packs) and `[[requires_plugins]]` (Animus plugins) so `animus pack install` resolves them automatically (v0.5.14+).

## Rules

1. Pack-qualify workflow IDs to avoid collisions.
2. Keep agents narrow and role-specific.
3. Use workflow references to compose with installed packs instead of duplicating logic.
4. Use decision contracts on review-style phases that should gate progress.
5. Test with `animus pack info --path ./my-pack` before installing or publishing (the `pack inspect` alias was retired in v0.5.14), and preview dependency/plugin resolution with `animus pack install --path ./my-pack --dry-run`.
6. Neither command checks permissions, overlays, or MCP descriptors, and one bad active pack stops the whole project's workflow config from loading. After installing, run `animus --json workflow config validate | jq -e '.data.valid'`; the validate command itself exits 0 even when the config is invalid.
7. Put `schedules:` and `mcp_servers:` in the pack's workflow YAML. rc.55 checks schedule file paths and MCP descriptors but does not merge those files. Verify both sections in `animus --json workflow config get`.

If the task shifts from manifest work to runtime overlays or registry operations, open the corresponding reference file instead of broad-reading every pack detail.
