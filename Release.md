# Release v0.1.87

This documentation was published for **v0.1.87**, built from studio commit `5886a2ac29e3b520dd6b75f54ec1f1587a32504a`.

## Release notes

## [v0.1.87] - 2026-11-21

This release brings Google Cloud to full day-2 parity in the cloud installer, rounds out the `vibedata` CLI with post-install configuration commands, and clears a long list of Intent, usage-ledger, and UI defects. Operators also get security hardening across the Agent Server, NFS, and MotherDuck paths.

- Google Cloud installations now support the full day-2 lifecycle in the cloud installer
- New `vibedata` CLI commands cover setup readiness, identity, LLM, and domain configuration
- Security floors raised across Agent Server packages, NFS images, and MotherDuck connections

### ✨ New Features

- Complete the Google Cloud lifecycle in the cloud installer: upgrade, backup, restore, stop/start, change domain, recover, teardown, import, state, and custom network/key/allow-list/label choices (#6361) @arpit-acceleratedata, (#6426) @arpit-acceleratedata, (#6443) @arpit-acceleratedata
- Add `vibedata` post-install commands — `doctor setup`, `idp script`/`idp add` for Entra ID, `llm`, and `domain create --kind duckdb_local` — plus credential-file recovery in `logout` (#6386) @hbanerjee74, (#6394) @hbanerjee74, (#6401) @hbanerjee74, (#6410) @hbanerjee74, (#6417) @hbanerjee74
- Let the agent describe Fabric semantic models by advertising `describe_semantic_model` to the backend (#6389) @trang-acceleratedata
- Name new Intents with their own model, falling back to deterministic derivation (#6434) @hbanerjee74
- Run ambient Snowflake SQL, dlt, and dbt with the host default-connection PAT (#6359) @pradipsodha-acceleratedata

### 🐛 Bug Fixes

- Fix Intent and usage-ledger reporting: derived names for attachment-only messages and formatted ticket prefixes, retained title/status for permanently removed Intents, accurate Turn counts, and clear daemon reasons on setup failure (#6446) @hbanerjee74, (#6391) @hbanerjee74, (#6398) @hbanerjee74, (#6396) @hbanerjee74
- Fix data-platform correctness: report Fabric Warehouse pre-write failures as nothing written, preserve nested profile column types via JSON, lock DuckDB configuration on MotherDuck connections, and stop `/install-ci` failing for platforms whose CI bundles were retired (#6353) @ntad68, (#6357) @ntad68, (#6397) @ntad68, (#6363) @ukakkad
- Fix UI rendering: load brand fonts, cache MCP catalog provider images and repair icons, render Domain Memory previews as text at word boundaries, use one ellipsis glyph, and hold layout at common window widths (#6395) @hbanerjee74, (#6440) @hbanerjee74, (#6436) @hbanerjee74, (#6435) @hbanerjee74, (#6441) @hbanerjee74
- Give every shell and pre-sign-in route its own browser tab title, link Terms and Privacy on login, and align Org settings headings with menu labels (#6439) @hbanerjee74, (#6442) @hbanerjee74, (#6448) @hbanerjee74, (#6371) @hbanerjee74, (#6433) @hbanerjee74
- Harden runtime and infrastructure: ship profile workers with their own pyarrow, restore the malformed-history dead end, raise Agent Server pip and Debian security floors, rebase NFS images on Alpine 3.24 (CVE-2026-107891), and let the local Docker stack recover after a Docker restart (#6415) @trang-acceleratedata, (#6418) @hbanerjee74, (#6449) @hbanerjee74, (#6380) @ntad68, (#6403) @ntad68, (#6445) @hbanerjee74

### 📚 Documentation

- Add a dedicated `vibedata` CLI guide section with a command reference generated from the Typer app (#6406) @hbanerjee74, (#6408) @hbanerjee74, (#6431) @hbanerjee74
- Add "Read with Claude", "Read with ChatGPT", and "Copy for agent" to the docs site for agent and crawler discoverability (#6370) @hbanerjee74
- Let readers pick their setup option on the Setting up Vibedata pages (#6351) @bhabox


### 🔎 Small Fixes/Internal Changes
- @vishalhirapara-acceleratedata: #6362, #6450, #6375, #6438, #6222, #6364, #6392, #6419, #6432
- @bhabox: #6354, #6344, #6385, #6388, #6383
- @hbanerjee74: #6374, #6444, #6373, #6411, #6447, #6413, #6414
- @ukakkad: #6390, #6402, #6420, #6422, #6424, #6407, #6404, #6405, #6421, #6437, #6343, #6345, #6358
- @vibedata-gha-app[bot]: #6355, #6356, #6360, #6365, #6372, #6376, #6369, #6384, #6387, #6399, #6409, #6416, #6423, #6425, #6428, #6427, #6429, #6430, #6451
- @pradipsodha-acceleratedata: #6393, #6412
- @ntad68: #6323

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.86...v0.1.87
