---
name: animus-supply-chain-security
description: Apply Animus plugin supply-chain controls, including checksums, cosign signatures, strict/warn policy, trusted signers, audited TOFU org trust, revocation, lockfiles, tamper detection, and CI gates. Use when evaluating plugin provenance or integrity; use animus-plugin-operations for ordinary installation or runtime troubleshooting.
license: MIT
metadata:
  animus-version: "0.7.0-rc.55"
---

# Supply-Chain Security

Deep reference for the integrity controls on `animus plugin install` and
the post-install tamper surfaces. For install/update how-tos, see
animus-plugin-operations.

Threat model in brief: the sha256 checksum catches a corrupted or
substituted artifact; cosign keyless signature verification catches a
binary not published by a trusted publisher's release pipeline; the TOFU
org prompt forces an explicit operator decision on first contact with a
new GitHub org; the lockfile detects post-install tampering and drift on
already-installed binaries.

## The Install Integrity Pipeline

> **`animus install` and `animus add` are weaker than `animus plugin
> install`.** On an interactive terminal they auto-trust unknown orgs without
> a prompt, and they always bypass the reserved-provider-name guard;
> `animus install --locked` behaves the same. Review `animus.toml` before
> running them in a repo you did not write, or set `ANIMUS_SERVER=1` so
> unknown orgs fail closed.

Every install — global or `--project` — runs these stages:

1. **sha256 checksum** — release installs verify the published checksum;
   `--url` installs REQUIRE `--sha256 <hex>`; `--path` installs may pass
   it optionally. Mismatch fails the install. If the release publishes no
   checksum, the install only warns and proceeds with
   `sha256_verified: false`.
2. **Cosign signature policy** — keyless verification of the
   `<asset>.bundle` published next to the release asset (see below).
3. **Publisher TOFU (v0.7+)** — `animus plugin install` from an org not in
   `~/.animus/trusted-orgs.yaml` prompts at the TTY, unless `--yes`/`--force`
   is passed, which auto-trusts it there. Non-interactively — and always with
   `ANIMUS_SERVER=1` — every install command fails closed: `--yes`/`--force`
   do NOT auto-trust an unknown org; `--allow-org <OWNER>` is the explicit
   escape hatch (on `animus install`, `plugin install`, and the MCP install
   tool; `animus add` has no such flag). The release-source gate runs BEFORE
   any download or `--manifest` probe. CLI 0.6.x lacks the fail-closed mode.
4. **Lockfile (schema 2.0)** — the install records version, `installed_kind`,
   and per-target-triple hashes into the resolved `plugins.lock` (see
   [Lockfiles](#lockfiles)); an unreadable lockfile fails the install closed
   first.

Two further refusal guards: a plugin whose `manifest.name` differs from
the repo basename is refused (anti-typosquat; `--force` overrides), and
the reserved provider names (`claude`, `codex`, `gemini`, `opencode`,
`oai`, `oai-agent`, `oai-runner`) are an anti-squat guard: a canonical
`animus-provider-<reserved>` from a built-in trusted publisher
(`launchapp-dev`, `animus-ecosystem`) installs with **no flag**; other orgs
and `--path`/`--url` installs (owner unknown) are refused without
`--allow-shadow-builtin`. The guard also covers secondary-role providers (any
plugin whose `plugin_kinds` serves the provider role) and keys off the
effective installed name. It applies to `animus plugin install`; the
manifest commands (`animus install` / `add`) bypass it.

## Signature Verification (cosign keyless)

No PEM keys. `launchapp-dev/animus-*` releases sign via GitHub Actions
OIDC + Sigstore Fulcio + the Rekor transparency log. Animus verifies
cryptographic validity (cert chain + Rekor entry), cert identity (SAN
must match the publisher's `identity_regex` — for `launchapp-dev`, the
standardized `release.yml` workflow under a `v*` tag; for every other org,
including `animus-ecosystem`, any workflow or ref in the source repo), and the OIDC
issuer (`https://token.actions.githubusercontent.com`). Verification
shells out to the `cosign` binary; it must be on `$PATH` for `strict`.
The workflow-runner default releases are cosign-signed like any other
first-party plugin — `animus plugin install` verifies them identically
(pins advance; check the current one with `animus plugin outdated`).

Policy precedence (v0.7+): per-call `--signature-policy` flag >
`ANIMUS_PLUGIN_SIGNATURE_POLICY` env (`strict`/`warn`/`skip`) > `plugins.signature_policy` global config >
`warn` default. CLI 0.6.x has no env or global-config layer.

Policy modes via `--signature-policy <MODE>`:

- `strict` — fail closed on missing, invalid, or untrusted-signer
  signatures (and on missing `cosign`). Recommended for production;
  legacy alias `--require-signature`.
- `warn` — **current default.** Verification still runs and the result
  is recorded, but failures log a stderr warning and the install
  proceeds. Alias `--allow-unsigned`.
- `disabled` — skip verification (local `--path` builds, air-gapped
  flows). Legacy alias `--skip-signature`.

```bash
animus plugin install --signature-policy strict launchapp-dev/animus-provider-claude
```

Every install records `signature_status`: `verified`, `unsigned`,
`invalid`, `untrusted_signer`, or `skipped`. Read it from the plugin's entry
in `~/.animus/plugins.yaml` (or `<project>/.animus/plugins.yaml`), or from the
install's `--json` output. `plugin info`, `plugin list`, and the lockfile do
not carry it. Audit it
periodically; anything other than `verified` or an intentional `skipped`
deserves investigation.

### trusted-signers.yaml

Optional allowlist at `~/.animus/trusted-signers.yaml` (override:
`--trusted-signers <PATH>`, or `$ANIMUS_TRUSTED_SIGNERS`):

```yaml
trusted_signers:
  - identity: "launchapp-dev/animus-*"
  - identity: "animus-ecosystem/animus-*"   # HTTP/GraphQL transports; transport-http is in the default set
```

`identity` is a glob matched against `<owner>/<repo>`. **Missing or
empty file = permissive**: any signature whose cert chain validates
against the install source's own repo identity is accepted. Populate it
to pin installs to a known publisher set. Once populated, a repo it does not
match becomes `untrusted_signer`, which `strict` refuses.

## Audited TOFU Org Trust

`~/.animus/trusted-orgs.yaml` stores rich per-org records: `trusted_at`
(RFC3339), `decided_by` (`interactive-prompt` | `yes` | `allow-org` |
`built-in`), and `first_plugin` (the `owner/repo` that triggered the
prompt). Legacy bare-string entries still load and are rewritten in the
rich shape on the next grant. `$ANIMUS_TRUSTED_ORGS` overrides the store
location.

```bash
animus plugin trust list           # current + revoked orgs, timestamps, decided_by
animus plugin trust list --json
animus plugin revoke-trust evil-org
```

Revocation stamps a `revoked_at` tombstone instead of deleting the
record — the audit trail survives and the next install from that org
re-prompts (a deleted record would silently re-trust under `--yes`).
Re-trusting clears the tombstone and stamps fresh `trusted_at` /
`decided_by`. Revoking emits a `trust_org_revoked` audit event. The
built-in `launchapp-dev` and `animus-ecosystem` anchors cannot be revoked.

Successful release-source installs stamp an `org_trust` block (`org`,
`trusted_at`, `decided_by`) into the install JSON envelope and the
`plugin_install` audit line, so "when did we trust this org?" is
answerable from the install record itself.

TOFU is a convenience trust ledger, not a cryptographic anchor — cosign
verification is the authenticity control.

## Lockfiles

Two roots, each paired with an install dir and registry:

- Global: `~/.animus/plugins.lock` ↔ `~/.animus/plugins/`
- Project: `<project>/.animus/plugins.lock` ↔ `<project>/.animus/plugins/`
  (preferred when `.animus/` exists). `animus plugin install --project` and
  `animus install --locked` put binaries there; plain `animus install` /
  `animus add` write this lock but install the binaries globally.

Daemon plugin discovery skips `<project>/.animus/plugins/`, so binaries shipped
in a cloned repo are not normally run. One fallback remains in rc.55: if no
workflow runner is discovered, dispatch runs one found in that directory, with
no lockfile or signature check. Preflight normally stops the daemon first, so
don't use `--skip-preflight` in a repo you did not write. To run project
binaries on purpose, start the daemon with
`ANIMUS_PLUGIN_PATH="$PWD/.animus/plugins"`.

Each entry pins version, `installed_kind`, and (schema 2.0) a `targets` map
of per-platform integrity — `{triple → {archive_sha256,
signature_bundle_sha256, installed_binary_sha256}}`. `archive_sha256` is
recorded for every platform in the release's `SHA256SUMS.txt`; the other two
only for the platform that ran the install. Schema-1.0 entries (single
artifact + bundle hash) migrate with empty targets; re-install to upgrade
them.

```bash
animus plugin lock list [--lockfile <PATH>] [--json]
animus plugin lock verify [--lockfile <PATH>] [--plugin-dir <PATH>] [--json]
```

`lock verify` re-hashes every installed binary. By default it sweeps
BOTH roots: global entries against the global dir, project entries
against the project dir with a global-dir fallback for legacy entries.
`--lockfile <PATH>` restricts to one file. Row `status` values: `ok`,
`mismatch`, `missing_binary`, `missing_target` (no installed-binary hash for
this platform: a schema-1.0 entry, or a lock generated on another platform),
and `extra` (a binary installed on disk but absent from the lockfile; default
sweep only). Any status other than `ok` exits 1.

**Fail-closed:** `animus plugin install` and `install-defaults` REFUSE
when the resolved lockfile exists but cannot be parsed or has an
incompatible `schema_version`. Remediate by restoring the file from
version control/backup, or re-run with `--force-rewrite-lockfile` —
which discards the file and rebuilds from this install onward.
**Security caveat:** rewriting drops the recorded sha256 integrity
history, so tamper that predates the rewrite becomes undetectable; use
it only after confirming the damage was not tampering.

**Commit `animus.toml` and the project lockfile.** `animus init` and
project installs write a `.animus/.gitignore` covering `plugins/` so
binaries stay out of VCS, while the committed `.animus/plugins.lock` —
the source of truth the derived `plugins.yaml` is regenerated from — pins
the repo's plugin set for every clone. `git clone && animus install
--locked` reproduces the plugins exactly. Packs are not in the lock; they
install from their `animus.toml` pins.

## CI Tamper Gate

With the manifest + lockfile committed, gate CI on integrity + drift:

```bash
animus install --locked              # integrity gate on every platform: checks each archive_sha256; fails on manifest↔lock drift
animus plugin lock verify            # only on the OS/arch that generated the lock; elsewhere exits 1 with missing_target
animus plugin outdated --exit-code   # non-zero when a plugin lags its curated pin (no pin: the registry's latest)
animus plugin outdated --exit-code --offline   # cached registry index, no network
```

A plugin that is in the lock but not in `animus.toml` counts as drift, so add
project plugins with `animus add`.

Pre-populate `~/.animus/trusted-orgs.yaml` or pass `animus install
--allow-org <OWNER>`: non-TTY and `ANIMUS_SERVER=1` runs fail closed on an
unknown org, and `--yes` alone will NOT trust it. For strict signatures, set
`ANIMUS_PLUGIN_SIGNATURE_POLICY=strict` once for the whole job (v0.7+).

## Related Skills

- animus-plugin-operations — install, update, discovery, flavors, and troubleshooting how-tos.
- animus-configuration — project vs global plugin install scopes, env vars, and state layout.
