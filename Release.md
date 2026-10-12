# Release v0.1.66

This documentation was published for **v0.1.66**, built from studio commit `f74f14a75e738fef45637e1cef6d8a259c7f74a4`.

## Release notes

## [v0.1.66] - 2026-10-11

This release brings Databricks Model Serving in as a first-class LLM provider, introduces licensing credit packs and an immutable billing and audit archive, and lands a broad round of Agent, installer, and conversation-UI fixes.

- Databricks Model Serving joins the LLM provider list (#5052) @ntad68
- Licensing credit packs give Intent work a metered, terms-signed billing path (#5051) @vishalhirapara-acceleratedata
- The new immutable billing and audit archive makes spend and audit records write-once (#5100) @arpit-acceleratedata

### ✨ New Features
- Add Databricks Model Serving as an LLM profile provider with endpoint discovery and bearer-token auth, sending `max_tokens` where Databricks expects it (#5052) @ntad68, (#5089) @ntad68
- Sell licensing credit packs that Intent work draws from, with commercial terms signed by the Terms Service and an Azure emitter (#5051) @vishalhirapara-acceleratedata
- Add the Immutable billing and audit archive job and expose Storage Mode on the usage and Audit Records APIs (#5100) @arpit-acceleratedata
- Let operators pick any VM size that meets the minimum, on every cloud and in the Azure Marketplace (#5112) @arpit-acceleratedata
- Align Studio's shared primitives and the Org, Domain, User Settings, shell, and remaining screens with the Vibedata Design System 1.2.0 (#5119) @hbanerjee74, (#5129) @hbanerjee74, (#5138) @hbanerjee74

### 🐛 Bug Fixes
- Keep provider failure wording after a credential key instead of redacting it (#5054) @hbanerjee74
- Fix protected-store live upgrade and repair, and name the Azure audit-store retention policy "default" so new installs succeed (#5071) @arpit-acceleratedata, (#5107) @arpit-acceleratedata
- Strengthen Agents and their data-platform tooling — clarify async Bash and sub-agent timeout finality, restore tool-call history after runtime recovery, recover Intents after a backend restart, lazily detach stuck NFS slots, keep saved edit conversations resumable, stop offering a duplicate SDK `edit`, steer unconnected MCP servers to `request_mcp_connection`, route Fabric Lakehouse gaps to `dbt show`, state Fabric reads are T-SQL, reuse Livy REPLs with dbt-fabricspark 1.13.8, and read BigQuery through the shared query path (#5123) @hbanerjee74, (#5070) @hbanerjee74, (#5121) @hbanerjee74, (#5126) @hbanerjee74, (#5128) @ntad68, (#5134) @ntad68, (#5085) @ntad68, (#5099) @pradipsodha-acceleratedata, (#5106) @pradipsodha-acceleratedata, (#5101) @pradipsodha-acceleratedata, (#5065) @pradipsodha-acceleratedata
- Verify Identity Center token claims, end the link at Disconnect, check grants in Test, and recover from a dead refresh token (#5066) @ukakkad
- Fix Conversation UX — preserve scroll across Code View diffs, match search across Markdown formatting, and open external links in a new tab (#5092) @vishalhirapara-acceleratedata, (#5098) @vishalhirapara-acceleratedata, (#5063) @vishalhirapara-acceleratedata


### 🔎 Small Fixes/Internal Changes
- @ukakkad: #5116, #5060, #5117, #5096
- @pradipsodha-acceleratedata: #5104, #5074
- @hbanerjee74: #5130, #5137, #5102, #5082, #5083, #5087, #5088, #5086, #5067, #5081, #5097, #5108, #5110, #5120, #5122, #5125
- @vibedata-gha-app[bot]: #5062, #5068, #5069, #5072, #5079, #5080, #5090, #5094, #5093, #5095, #5111, #5113, #5115, #5118, #5124, #5132, #5135, #5136
- @arpit-acceleratedata: #5064
- @jasonkhaihoang: #5103, #5043
- @ntad68: #5073, #5091

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.65...v0.1.66
