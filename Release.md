# Release v0.1.79

This documentation was published for **v0.1.79**, built from studio commit `5992d201c376a10059408c3402286e38b4126d3d`.

## Release notes

## [v0.1.79] - 2026-11-04

Agents now run inside the Landlock sandbox by default, agents can search and pull curated skills from the Skill Library, and Databricks Domains default to Unity Catalog secrets. Alongside those, this release tightens what a Secret Store may be, compiles `semantic_query` in each platform's own dialect, and fixes a long list of Intent Open and connection-permission failures.

- Run new agent containers inside the Landlock sandbox unless an Owner opts out (#5931) @arpit-acceleratedata
- Give agents Skill Library search and retrieval (#5829, #5834) @hbanerjee74
- Make Databricks Unity Catalog secrets the default Secret Store, and offer only stores production runs can read (#5839, #5831) @ukakkad

### ⚠️ Breaking Changes

- Limit Secret Store choices for new Domain bindings to stores production runs can read: Internal and Local File are offered only where nothing runs remotely, and a store not yet generally available reads as No Secret Store; existing Domains keep the store they already bound (#5831) @ukakkad

### ✨ New Features

- Run every new agent container inside the Landlock sandbox by default, with an opt-out still available under Org settings → Preview features and a stored opt-out preserved across upgrade (#5931) @arpit-acceleratedata
- Sync the Vibedata Skill Library and advertise `skill_library_search` and `get_library_skill` so agents can find, rank and add curated skills by platform (#5829, #5834) @hbanerjee74
- Make Databricks Unity Catalog secrets the offered Secret Store for Databricks Domains, keeping the workspace secret scope as legacy for Domains already bound to it (#5839) @ukakkad
- Compile `semantic_query` in the Domain platform's dialect with the synced Ossie compiler, including level, time-series and dimension-rule metrics (#5929) @ukakkad
- Promote Bedrock from upcoming to Preview, draw Org Maintenance and Domain Automations with one renderer with schedules in words, and reduce Usage analytics to three statements (#5902) @hbanerjee74, (#5850) @ntad68, (#5894) @hbanerjee74

### 🐛 Bug Fixes

- Make Intent Open stop probing internal Secret Stores, report the real Open failure, keep the stoppage dock durable, and deliver approval snapshots beyond the 64 KiB helper limit (#5842) @hbanerjee74, (#5852) @hbanerjee74, (#5858) @hbanerjee74, (#5887) @hbanerjee74
- Give connection and permission failures the right message and fix: name the real owner and remedy for Identity Provider permissions, offer Open connections when reconnecting fixes provisioning, treat an Entra MFA prompt as a reconnect note rather than "Permissions needed", report a refused Entra consent as the tenant-admin error, and surface an upstream `invalid_scope` as scope-not-granted (#5891) @ukakkad, (#5893) @ukakkad, (#5913) @ukakkad, (#5914) @ukakkad, (#5921) @ukakkad, (#5881) @ukakkad
- Report a refused Redshift database read at Domain save as a fixable 422 instead of a retryable 503, and let Databricks Connect link a Databricks login that differs from the Studio email (#5907) @ukakkad, (#5833) @ukakkad
- Keep `describe_run` and `get_health` on the current DuckDB database's catalog, hold Code View's Close control with no tabs open and add View diff to Changes, address the Automation schedule editor within its own Automation so a deleted schedule is not recreated, and exclude deleted Intents from a Domain's `intentCount` (#5896) @pradipsodha-acceleratedata, (#5825) @ntad68, (#5926) @hbanerjee74, (#5936) @ntad68
- Bump `follow-redirects` past GHSA-mrwp-f3q8-3g9p, which let custom credentials follow cross-realm redirects (#5838) @hbanerjee74

### 📚 Documentation

- Apply the Vibedata design system to the product docs site, with new identity, typography and light/dark branding (#5841) @hbanerjee74


### 🔎 Small Fixes/Internal Changes
- @hbanerjee74: #5846, #5848, #5885, #5911, #5883, #5840, #5843, #5844, #5847, #5849, #5864, #5865, #5867, #5871, #5878, #5879, #5895, #5908, #5916, #5927, #5812, #5882, #5886, #5897, #5901, #5903, #5904, #5906, #5905, #5910, #5912, #5915, #5920, #5922, #5923, #5925, #5924
- @ukakkad: #5898, #5928, #5873, #5874, #5875, #5877, #5876, #5892, #5866, #5930, #5932, #5942
- @pradipsodha-acceleratedata: #5899, #5890, #5909
- @vibedata-gha-app[bot]: #5832, #5830, #5836, #5837, #5835, #5861, #5862, #5872, #5880, #5889, #5900, #5918, #5919, #5933
- @ntad68: #5884, #5851, #5856, #5857, #5868, #5855, #5869, #5934, #5935, #5941, #5940, #5939, #5945
- @jasonkhaihoang: #5888

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.78...v0.1.79
