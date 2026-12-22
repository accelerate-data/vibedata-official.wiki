# Release v0.1.95

This documentation was published for **v0.1.95**, built from studio commit `bb1c59dd3cb80c0a8bca6a92ba54068cab9ae7a9`.

## Release notes

## [v0.1.95] - 2026-12-22

This release focuses on observability and the Agent Doctor: Logs and Audit get a unified, paged experience with better attribution, Doctor gains logs tools and session continuity, and Data assets and Docs now refresh automatically after the agent publishes.

- Rebuilt Logs and Audit with cursor paging, plain-text log search, local-time live updates, and Intent/Domain attribution (#7518) @hbanerjee74, (#7522) @hbanerjee74, (#7529) @hbanerjee74, (#7533) @hbanerjee74, (#7538) @hbanerjee74, (#7544) @vishalhirapara-acceleratedata
- Smarter Doctor with log query/export tools, file links, session restore, and a floating panel when opening Intents (#7530) @hbanerjee74, (#7553) @hbanerjee74, (#7543) @hbanerjee74
- Automatic Data assets and Docs refreshes after the agent's turn-end publish (#7520) @vishalhirapara-acceleratedata, (#7548) @vishalhirapara-acceleratedata

### ✨ New Features

- Overhaul Logs and Audit with a unified query and record contract, backward cursor paging, queryable plain-text logs, canonical fields, severity defaulting to info and above, local-time live updates, and Intent/Domain attribution on agent logs and tool audit records (#7518) @hbanerjee74, (#7519) @hbanerjee74, (#7522) @hbanerjee74, (#7529) @hbanerjee74, (#7531) @hbanerjee74, (#7533) @hbanerjee74, (#7535) @hbanerjee74, (#7538) @hbanerjee74, (#7544) @vishalhirapara-acceleratedata
- Expand Doctor with log query/export tools, file links in replies, improved ask_user_question selection, last-session restore on reopen, and floating over Intents as you navigate (#7530) @hbanerjee74, (#7552) @hbanerjee74, (#7553) @hbanerjee74, (#7543) @hbanerjee74
- Refresh Intent Data assets and Docs after the turn-end publish without polling, and let dbt docs address the open page and open a Studio-owned dbt docs chat (#7520) @vishalhirapara-acceleratedata, (#7548) @vishalhirapara-acceleratedata, (#7521) @vishalhirapara-acceleratedata
- Lock a Domain by hand from Settings or the API, and declare Domain Bundle export per Data Platform with resumable exports (#7541) @ntad68, (#7542) @ntad68, (#7546) @ntad68
- Rename the "Google Cloud Vertex AI" provider label to "Google Gemini platform" (#7540) @ntad68

### 🐛 Bug Fixes

- Attribute CSRF-rejected writes to the signed-in user as unverified in audit records (#7523) @hbanerjee74
- Stop cloud-installer upgrades from waiting for dead pods when backends are stopped (#7555) @arpit-acceleratedata
- End stalled MotherDuck reads at their deadline and retry describe_view once (#7550) @ntad68
- Stop dragged resize bars from keeping keyboard-focus lines in Data assets, Code view, conversation, Intent sidebar, and Doctor (#7539) @vishalhirapara-acceleratedata

### 📚 Documentation

- Document the repository-style layout delivered for Intent Airflow code in sandbox deployments such as MWAA and Composer (#7537) @pradipsodha-acceleratedata


### 🔎 Small Fixes/Internal Changes
- @ntad68: #7526, #7547
- @arpit-acceleratedata: #7442
- @vibedata-gha-app[bot]: #7524, #7525, #7527, #7528, #7534
- @hbanerjee74: #7532, #7536
- @pradipsodha-acceleratedata: #7549

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.94...v0.1.95
