# Release v0.1.86

This documentation was published for **v0.1.86**, built from studio commit `8d1ca78687b3319e9ff4ec5d699cae05a1d20c3c`.

## Release notes

## [v0.1.86] - 2026-11-19

This release lets your own AI client drive Domain Intents, brings Google Cloud into the Cloud Installer, and adds Intel Mac support for the CLI. It also tightens Agent Server data handling and clears a set of published dependency advisories.

- Read, create, and drive Domain Intents from Claude Code or claude.ai through the per-Domain MCP server (#6300) @vishalhirapara-acceleratedata
- Plan, build, and install Studio on Google Cloud from the Cloud Installer (#6301) @arpit-acceleratedata, (#6322) @arpit-acceleratedata
- Run the `vibedata` CLI and cloud installer on Intel Macs (#6307) @arpit-acceleratedata

### ✨ New Features

- Add 21 Intent tools to the per-Domain MCP server so signed-in users can read, create, change, and drive Intents and answer agent approvals and questions (#6300) @vishalhirapara-acceleratedata
- Add Google Cloud to the Cloud Installer: sign in with `gcloud`, pick a project, region, and node size, run read-only checks, then build the estate and install Studio (#6301) @arpit-acceleratedata, (#6322) @arpit-acceleratedata
- Publish a `darwin-x86_64` `vibedata` CLI binary so Intel Macs can run the CLI and cloud installer (#6307) @arpit-acceleratedata
- Simplify the workspace right panel into flat context sections and remove the duplicate header presence heartbeat introduced with the move (#6325) @arpit-acceleratedata, (#6335) @arpit-acceleratedata
- Expand Agent Server data understanding with Fabric semantic models, Snowflake tasks as jobs, richer relation kinds in `lakehouse_schema`, and a Spark route hint for materialized lake views (#6283) @trang-acceleratedata, (#6284) @trang-acceleratedata, (#6282) @trang-acceleratedata, (#6320) @trang-acceleratedata

### 🐛 Bug Fixes

- Clear published advisories in the Agent Server image by raising fastembed to 0.9.1 with pillow 13, DataProfiler to 0.14.0 with Keras 3.15, and moving to a patched Obot build (#6303) @ntad68, (#6304) @ntad68, (#6317) @ntad68
- Fix Agent Server data handling by preserving column types in profiling, keeping dlt `from`-imports, and waiting for OneLake definition reads before deleting shortcuts (#6331) @ntad68, (#6332) @ntad68, (#6333) @ntad68
- Prevent data loss by blocking Domain hard delete while Ephemeral resources still exist and keeping `meta.json` intact when the resume plugin-source save fails (#6329) @ukakkad, (#6350) @ntad68
- Advertise only shipped agents from `create_intent` (#6338) @ukakkad
- Publish the highest installer version to `cloud-installer-latest` instead of the oldest glob match (#6297) @arpit-acceleratedata

### 📚 Documentation

- Add the task-based user guide and CI checks that fail a PR when the guide drifts from the product (#6299) @bhabox, (#6316) @bhabox
- Document the Terms Service data inventory, access model, updates, and backups (#6314) @vishalhirapara-acceleratedata

### 👥 New Contributors

- @bhabox made their first contribution in #6299


### 🔎 Small Fixes/Internal Changes
- @ntad68: #6302, #6305, #6311, #6310, #6313, #6318, #6319
- @hbanerjee74: #6315, #6293
- @vibedata-gha-app[bot]: #6295, #6294, #6309, #6306, #6312, #6327, #6328, #6321, #6334, #6336, #6337, #6340
- @pradipsodha-acceleratedata: #6296, #6298, #6308
- @vishalhirapara-acceleratedata: #6280
- @ukakkad: #6330

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.85...v0.1.86
