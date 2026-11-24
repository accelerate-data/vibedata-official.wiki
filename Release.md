# Release v0.1.88

This documentation was published for **v0.1.88**, built from studio commit `36408d638124c490c4ce8ab328a2a4566cd0f08f`.

## Release notes

## [v0.1.88] - 2026-11-24

This release makes long-running agent sessions materially better: subagents now survive for the whole session and can be replayed, resumed, or followed up directly, and operators can provision users from the terminal with the new `vibedata user add` command. It also lands a broad round of security hardening across the agent tooling and fixes several reliability issues in data loads, backups, and installations.

- Replay, resume, and follow up with subagents for the lifetime of their parent session (#6470) @vishalhirapara-acceleratedata
- Add users and assign platform or Domain roles from the terminal, including the first Vibedata Owner (#6459) @hbanerjee74, (#6465) @hbanerjee74
- Close SQL-guard bypasses and widen credential redaction before text reaches the model, Domain memory, or audit records (#6377) @ntad68, (#6378) @ntad68, (#6382) @ntad68

### ✨ New Features

- Keep subagents alive for their parent session with transcript replay, coordinator resume, and direct follow-up from the drill-down (#6470) @vishalhirapara-acceleratedata
- Add `vibedata user add` to create users and assign platform or Domain-scoped roles, with bootstrap-key login for a deployment that has no owner yet (#6459) @hbanerjee74, (#6465) @hbanerjee74

### 🐛 Bug Fixes

- Harden agent tooling by lexing dollar quotes and refusing `pg_settings` in read-only SQL, redacting labelled secrets from audit payloads, and scrubbing credentials before they reach the model or Domain memory (#6377) @ntad68, (#6378) @ntad68, (#6382) @ntad68, (#6504) @ntad68
- Fix data platform reads and loads by scoping catalog queries, classifying discovery failures, planning Fabric Lakehouse column types before writing, and resolving dlt column hints in the Assets card (#6379) @ntad68, (#6381) @ntad68, (#6518) @pradipsodha-acceleratedata
- Fix agent execution by signing Snowflake agents in with the PAT user, sending one `function_call_output` per tool result, and using the profile's compaction threshold as the only proactive condensation trigger (#6400) @pradipsodha-acceleratedata, (#6460) @ntad68, (#6526) @hbanerjee74
- Fix operational and integration flows so `vibedata backup compose` and `update` work on live installations, installer Repair takes over existing AKS/EKS objects, Kubernetes renders `STUDIO_INTERNAL_BASE_URL`, Intel Mac binaries build as x86_64, and MCP catalog scans return results (#6505) @arpit-acceleratedata, (#6524) @arpit-acceleratedata, (#6506) @vishalhirapara-acceleratedata, (#6528) @arpit-acceleratedata, (#6495) @ntad68
- Keep dialogs, banners, tables, and navigation usable at 320 px and 400% zoom, and make clipped Intent names readable by keyboard (#6463) @ntad68, (#6494) @ntad68, (#6496) @ntad68, (#6497) @ntad68, (#6498) @ntad68, (#6500) @ntad68, (#6502) @ntad68, (#6508) @ntad68, (#6512) @ntad68

### 📚 Documentation

- Correct the user guide across chat, Intents, workspace, settings, integrations, concepts, setup, CLI, and local Docker pages against current behavior (#6480) @bhabox, (#6481) @bhabox, (#6482) @bhabox, (#6483) @bhabox, (#6484) @bhabox, (#6485) @bhabox
- Install the Cloud Installer with the curl script on Mac and Linux so `vibedata` is on `PATH` (#6488) @arpit-acceleratedata


### 🔎 Small Fixes/Internal Changes
- @ukakkad: #6458, #6472, #6477, #6491, #6492, #6493, #6457, #6453, #6471, #6490
- @bhabox: #6469
- @ntad68: #6487, #6486, #6507
- @vibedata-gha-app[bot]: #6452, #6467, #6473, #6478, #6489, #6501, #6511, #6513, #6519, #6479, #6521, #6522, #6523, #6527
- @hbanerjee74: #6456, #6455, #6466, #6454, #6462, #6464, #6520
- @arpit-acceleratedata: #6525

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.87...v0.1.88
