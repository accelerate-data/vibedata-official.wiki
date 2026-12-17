# Release v0.1.93

This documentation was published for **v0.1.93**, built from studio commit `73138bbc717ac605f95d3d70029515b8fd53cc77`.

## Release notes

## [v0.1.93] - 2026-12-17

This release makes the Model Catalog something operators can edit directly, turns the Vibedata doctor into a side panel that can choose its own model and act on the install, and teaches the agent to read notebooks and jobs across Snowflake, Databricks, and BigQuery. Azure installs also gain private-cluster recovery and Claude Code-driven Marketplace setup.

- **Model Catalog:** edit canonical models, provider routes, and prices in Org Settings with a versioned, audited API.
- **Vibedata doctor:** a side panel with per-chat model choice, files, transcript export, and Studio API/`gh` actions.
- **Agent notebook reads:** Snowflake, Databricks, and BigQuery notebooks and jobs.

### ⚠️ Breaking Changes

- Remove the `vibedata doctor`, `domain`, `idp`, and `llm` command groups; use the in-app Vibedata doctor and Settings for configuration and readiness checks, while `vibedata user add` remains. (#7344) @hbanerjee74
- Default Domain Bundle exports to link repository code (branch and commit) instead of carrying files; turn on "Repository code" in the exporter to keep the previous carry behavior. (#7304) @ntad68

### ✨ New Features

- Make the Model Catalog a stored, operator-editable object in Org Settings → Model catalog, with list/search/CRUD APIs under the `ModelCatalog` subject, nightly LiteLLM imports, audited price overrides, and ETag/If-Match concurrency. (#7350) @hbanerjee74
- Run the Vibedata doctor as a non-modal side panel opened from the header instead of `Cmd+/`, with a per-chat LLM profile picker, long-conversation compaction, transcript export, and file upload/download. (#7330) @hbanerjee74, (#7355) @hbanerjee74, (#7341) @hbanerjee74, (#7319) @hbanerjee74, (#7323) @hbanerjee74, (#7331) @hbanerjee74
- Let the doctor execute Studio API and `gh` commands as the signed-in operator through the install's shared MCP server, with curated read-only allowances for `gh`, `az`, `aws`, and `databricks`. (#7295) @hbanerjee74, (#7311) @hbanerjee74, (#7297) @hbanerjee74, (#7303) @hbanerjee74
- Download published Domain Bundles from Studio, read export snapshots through the Git Object Cache instead of per-file GitHub requests, and report export/import and diagnostic-export outcomes in the Inbox. (#7313) @ntad68, (#7322) @ntad68, (#7339) @ntad68, (#7342) @ntad68, (#7316) @ntad68
- Let the agent read Snowflake code-bundle notebooks, Databricks notebooks and jobs, and BigQuery Studio notebooks. (#7100) @ntad68, (#7099) @ntad68, (#7103) @ntad68

### 🐛 Bug Fixes

- Stop forwarding `reasoning_effort` to Anthropic-protocol routes, record cancelled AI SDK calls as explicit zero-token usage, and keep credential prose visible when redacting agent diagnostics. (#7308) @ntad68, (#7312) @hbanerjee74, (#7362) @pradipsodha-acceleratedata
- Keep Intent and Domain lifecycle state honest: show a merged-PR notice, build confirmation copy from live branch/workspace presence, retain archived read-only runtimes for viewers, tear down Intent orchestration namespaces on Hard Delete, and add sender title/ID to cross-Intent messages. (#7369) @hbanerjee74, (#7368) @hbanerjee74, (#7307) @hbanerjee74, (#7315) @ukakkad, (#7302) @hbanerjee74
- Fix chat and workspace polish: show joins on `_key` columns instead of `[redacted]`, re-pin the transcript when the composer grows, retry failed doctor profile reads, show fetched pages inline, and pin the Intents list beside its toggle. (#7354) @vishalhirapara-acceleratedata, (#7360) @hbanerjee74, (#7370) @hbanerjee74, (#7298) @hbanerjee74, (#7292) @vishalhirapara-acceleratedata
- Name the real cause when an AWS import cannot read the cluster, resolve Fabric Livy cleanup coordinates through the runtime-access helper, and serve dbt docs from Docglow for Domains and Intents. (#7352) @arpit-acceleratedata, (#7321) @ntad68, (#7290) @vishalhirapara-acceleratedata, (#7348) @vishalhirapara-acceleratedata
- Improve Azure install operations: recover a private install onto a new cluster, finish "Remove replaced clusters", read the live Marketplace plan version, install the Marketplace offering from Claude Code, and notify owners about GitHub or Entra permission gaps. (#7346) @arpit-acceleratedata, (#7351) @arpit-acceleratedata, (#7328) @arpit-acceleratedata, (#7320) @arpit-acceleratedata, (#7317) @ntad68

### 📚 Documentation

- Publish a generated, evidence-backed platform support matrix under Reference → Platform support. (#7332) @ukakkad
- Document the three-object LLM Profile model and the Docglow dbt docs migration (ADR-0285). (#7343) @hbanerjee74, (#7325) @vishalhirapara-acceleratedata


### 🔎 Small Fixes/Internal Changes
- @hbanerjee74: #7329, #7324, #7314, #7337
- @pradipsodha-acceleratedata: #7345, #7333, #7353
- @vibedata-gha-app[bot]: #7299, #7300, #7327, #7335, #7334, #7336, #7340, #7363, #7356
- @arpit-acceleratedata: #7310
- @ntad68: #7338, #7306, #7349, #7357, #7358

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.92...v0.1.93
