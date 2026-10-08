# Release v0.1.65

This documentation was published for **v0.1.65**, built from studio commit `eec51c3eba93f9272f1efdd42b1c5b6e036771ea`.

## Release notes

## [v0.1.65] - 2026-10-08

This release makes Snowflake and warehouse setup much smoother, tightens API concurrency handling, and adds long-awaited governance and agent connectivity upgrades.

- Snowflake agent runtime goes live with guided, access-aware setup across warehouses
- Single HTTP ETag concurrency contract across the entire API
- Audit Records view plus connect-on-use MCP servers

### ⚠️ Breaking Changes
- Collapse every settings and lifecycle resource to a single HTTP ETag validator and require If-Match with the response ETag header instead of body etag fields; refetch and resend the latest ETag on 412/428 (#4919) @hbanerjee74, (#4920) @hbanerjee74, (#4921) @hbanerjee74, (#4926) @hbanerjee74, (#4927) @hbanerjee74, (#4928) @hbanerjee74, (#4930) @hbanerjee74, (#4934) @hbanerjee74, (#4933) @hbanerjee74, (#4948) @hbanerjee74, (#4931) @hbanerjee74, (#4984) @hbanerjee74, (#4945) @hbanerjee74, (#4995) @hbanerjee74
- Remove the Databricks Entra exchange and standardize on the databricks Identity Provider lane on Azure, AWS and GCP; reconnect Databricks Domains with the databricks provider (#5046) @ukakkad
- Remove Kubernetes install from the vibedata CLI and start the cloud installer only via vibedata wizard; use the Cloud Installer for cloud installs and local Docker via the CLI (#5061) @arpit-acceleratedata, (#4917) @arpit-acceleratedata

### ✨ New Features
- Activate the Snowflake agent runtime and let users pick Snowflake, BigQuery, Redshift and Databricks warehouses, databases and schemas from their own access with separate Ephemeral compute (#4897) @ukakkad, (#4966) @ukakkad, (#4957) @ukakkad, (#4955) @ukakkad, (#4956) @ukakkad, (#4952) @ukakkad, (#4970) @ukakkad
- Add an Audit Records view backed by Loki, rename Org Automations to Maintenance Jobs, launch platform-level custom automations, enforce the per-run budget ceiling and ship a canonical model per LLM Profile (#4809) @ntad68, (#4972) @hbanerjee74, (#4991) @hbanerjee74, (#5053) @hbanerjee74, (#5045) @hbanerjee74
- Let agents surface and connect ready MCP servers on use via availability states and request_mcp_connection, plus multi-user Exa Search (#5011) @ntad68, (#5028) @ntad68, (#5047) @ntad68, (#5056) @ntad68, (#4962) @ntad68
- Show chat message send times, live Turn elapsed time with worked-for summaries, and order the Intent sidebar by last user message with recency-capped listing (#4903) @vishalhirapara-acceleratedata, (#4918) @vishalhirapara-acceleratedata, (#5038) @vishalhirapara-acceleratedata, (#5041) @vishalhirapara-acceleratedata
- Create a write-once 7-year protected store for billing and audit records on Azure and AWS installs (#5058) @arpit-acceleratedata

### 🐛 Bug Fixes
- Warm the domain git object cache to fix slow Intent create, bound gateway recovery and reclaim stalled Pause claims, drain SSE streams on shutdown, drop node-gone warm pool rows, tolerate Domain pins on managed packages, and fix Snowflake schema handoff and token reassignment (#4904) @hbanerjee74, (#4907) @hbanerjee74, (#4908) @arpit-acceleratedata, (#4913) @arpit-acceleratedata, (#4925) @ukakkad, (#4940) @ukakkad, (#4905) @ukakkad, (#4906) @ukakkad
- Explain failed Domain readiness scopes, surface Fabric FIC provider errors, guide missing GitHub App setup, heal stale readiness on settings save, deduplicate Resources readiness display and fix Snowflake and GCP access-denial reporting (#5050) @hbanerjee74, (#4998) @hbanerjee74, (#5025) @hbanerjee74, (#5020) @hbanerjee74, (#5030) @hbanerjee74, (#5036) @hbanerjee74, (#4967) @ntad68, (#5009) @ukakkad
- Block oversized DuckDB exports, warn when an imported Domain database is not applied, and publish BigQuery and Databricks ephemeral sandbox prefixes (#4960) @ntad68, (#5010) @ntad68, (#4952) @ukakkad


### 🔎 Small Fixes/Internal Changes
- @arpit-acceleratedata: #4980, #5042, #5004, #5035, #4989, #4997, #5031
- @hbanerjee74: #4979, #5027, #5034, #4899, #4915, #4924, #4953, #4975, #4983, #5022, #5033, #4912, #4923, #4949, #4950, #4954, #4958, #4963, #5001
- @ntad68: #4973, #4993, #5006, #5057, #4951, #4965, #4968, #4986, #4994, #4992, #5002, #5005, #5007, #5008, #5048
- @ukakkad: #5040, #4916, #4985, #4988, #4901, #5003, #4910, #4914, #4971, #4996
- @trang-acceleratedata: #4895, #4969, #5029, #5032
- @vibedata-gha-app[bot]: #4896, #4898, #4902, #4909, #4911, #4932, #4943, #4947, #4959, #4961, #4964, #4974, #4981, #4982, #4990, #5000, #5018, #5017, #5019, #5021, #5024, #5044, #5049, #5055, #5059

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.64...v0.1.65
