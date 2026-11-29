# Sora Market

[简体中文](README.cn.md) | English

Official plugin, skill, and remote MCP catalog for [Sora](https://github.com/Sadami3066/Sora). This repository publishes the **ECDSA-signed registry** (`https://sadami3066.github.io/Sora-Market/registry.json`) and hosts verified `.ddp` / `.zip` releases. It contains no app source code.

## Catalog contents

- **Plugins** — signed `.ddp` packages that add tools, skills, prompt sections, and pages to Sora. Each package carries an Ed25519 publisher signature; the client verifies the package checksum, the publisher signature, and the manifest metadata (id, version, API level, minimum host version) before installing.
- **Skills** — `.zip` archives with a single skill directory and a `SKILL.md`, enabled globally or per workspace in Sora.
- **Remote MCP connectors** — connection templates for Streamable HTTP MCP servers with authorization hints. The registry stores no credentials and no local commands.

Entries are bilingual (`zh` / `en`), typed, categorized, and versioned. Icons (≤ 128 KB PNG) and optional portrait previews are served from this repository.

## Submit an entry

Requirements: Node.js ≥ 22 and `git` (no third-party npm packages).

1. **Create an entry manifest** under `entries/plugin/`, `entries/skill/`, or `entries/mcp/` (start from `entries/sample.json`):
   - Fill in bilingual `name`, `summary`, `description`, and `tags` (`zh` & `en`), plus a unique `id` and semver `version`.
   - For plugins, declare `plugin.apiLevel = 7`, `plugin.minHostVersion >= "2.0.0"`, `plugin.publisherKeyId` (`ed25519:...`), and the access tier the plugin actually needs in `plugin.requiredAccess` (`normal` | `adb` | `root`).
   - Put the icon at `icons/<name>.png` (≤ 128 KB); optional plugin previews go in `previews/` and are referenced as `https://raw.githubusercontent.com/Sadami3066/Sora-Market/master/previews/<file>`.
2. **Attach artifact checksums** — compute `sha256sum` and the byte `size` of the public `.ddp` (≤ 50 MB) or skill `.zip` (≤ 20 MB).
3. **Validate locally and open a PR**:

```bash
node scripts/publish.mjs
node scripts/validate.mjs --no-sig
```

Pull requests run `validate.yml` (schema only). Once an entry is reviewed against the [entry checklist](PR_REVIEW.md) and the [Marketplace Policy](https://github.com/Sadami3066/Sora/blob/main/docs/plugins/market-policy.md) and merged to `master`, `release.yml` signs `registry.json` with `MARKET_PRIVATE_KEY`, deploys it to GitHub Pages, and verifies the live endpoint byte-for-byte. A daily workflow re-checks every published artifact against its `sha256` and size, and for plugins also against the internal manifest and publisher signature.

## Repository layout

| Path | Purpose |
|---|---|
| `entries/{plugin,skill,mcp}/` | Source manifests (one JSON per entry; `registry.json` is generated, never hand-edited) |
| `icons/` · `previews/` | Entry icons and plugin portrait previews, served through GitHub Pages |
| `keys/market-public.pem` | ECDSA P-256 public key used to verify the registry signature (the private key is never stored in git) |
| `scripts/` | `publish.mjs`, `validate.mjs`, `sign.mjs`, `verify-ddp.mjs` |
| `.github/workflows/` | PR schema validation, signed Pages deployment, daily artifact verification |

> [!NOTE]
> `Sora-Market` keeps `master` as its default branch so existing preview URLs (`raw.githubusercontent.com/.../master/previews/...`) stay stable.

## Links

- Main repository and plugin developer docs: [Sadami3066/Sora](https://github.com/Sadami3066/Sora) · [Plugin Developer Docs](https://github.com/Sadami3066/Sora/blob/main/docs/plugins/README.md)
- Submissions, updates, and takedown requests: open an Issue or PR here. Please report security issues privately.

## License

Scripts and workflows are licensed under [Apache-2.0](LICENSE).
