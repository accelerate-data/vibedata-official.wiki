# Release v0.1.84

This documentation was published for **v0.1.84**, built from studio commit `4f7f53a53a21e06944f91533cba52a7d00f814c0`.

## Release notes

## [v0.1.84] - 2026-11-13

This release brings a notification Inbox behind the `inbox` preview flag, adds Logs and Audit views to Org Settings, and replaces open dynamic client registration with Owner-created OAuth clients for MCP connectors. Snowflake orchestration, Databricks on AWS, and installing into customer-owned subnets also land, along with a boot fix for databases upgraded from v0.1.81/82.

### ⚠️ Breaking Changes

- Replace open dynamic client registration with Owner-created OAuth clients: `/api/auth/oauth2/register` now returns 404 for every caller, so create a confidential client in **Org Settings → OAuth clients** and paste its ID and secret into your connector (Claude custom connector, `claude --client-id`); previously consented clients keep working. (#6169) @vishalhirapara-acceleratedata

### ✨ New Features

- Explore one Inbox for budget crossings, Domain ownership and retention, and Automation run outcomes, with retention that reclaims expired items, per-thing mutes managed in Settings, open/closed envelope states, a search field that searches, and a filled star for saved items. (#6096) @hbanerjee74, (#6101) @hbanerjee74, (#6112) @hbanerjee74, (#6114) @hbanerjee74, (#6150) @hbanerjee74, (#6160) @hbanerjee74, (#6168) @hbanerjee74, (#6170) @hbanerjee74
- Read live logs and audit records in **Org Settings → Logs** and **Audit**, with scope, time, service and severity filters, a record drawer, and a streamed NDJSON export of the on-screen window. (#5845) @ntad68, (#6162) @ntad68
- Extend data platform support: run Snowflake orchestration as a Task graph with Intent-role `EXECUTE TASK`, dlt through the Snowflake-native secret store, a Full load card and data-contract support, and accept Databricks on AWS alongside Azure. (#6056) @ukakkad, (#6098) @ukakkad, (#6099) @ukakkad, (#6108) @ukakkad, (#6109) @ukakkad, (#6158) @pradipsodha-acceleratedata
- Describe materialized views on Snowflake and Databricks, and let Domain MCP read Domain repository content from the git object cache with a freshness check before answering. (#6138) @trang-acceleratedata, (#6176) @hbanerjee74
- Install Studio into subnets you already own on Azure Marketplace and with the AWS installer, with a reachability preflight before any cluster is built. (#6172) @arpit-acceleratedata

### 🐛 Bug Fixes

- Stop a rewritten Intent Access Token from acting as another user or reaching their provider credentials, keep Domain-scoped OAuth tokens to their own Domain's automation jobs, and authorize Domain archive, unarchive and hard delete on `update Domain`. (#6128) @ntad68, (#6129) @ntad68, (#6175) @hbanerjee74
- Boot databases that applied either text of migration 0361 instead of failing with `SchemaIntegrityError` after upgrading from v0.1.81/82, finish upgrades that stalled at "Upgrade to Vibedata", reconnect to a ready Intent when the container probe cannot answer, and report a lost runtime as retryable recovery rather than `500 server.internal`. (#6067) @arpit-acceleratedata, (#6095) @hbanerjee74, (#6117) @hbanerjee74, (#6121) @hbanerjee74, (#6153) @ntad68
- Fix data tools: spill large DuckDB-local reads to a bounded private temp directory, name the refresh that distinguishes sync lag from a Spark view in Lakehouse errors, stop asset tools crashing on dlt sources with no pipeline script, and refuse a schema-disabled Fabric Lakehouse at binding time. (#6100) @pradipsodha-acceleratedata, (#6135) @trang-acceleratedata, (#6152) @trang-acceleratedata, (#6154) @ntad68
- Fix orchestration and maintenance: let the Redshift orchestration session create its sandbox workflow, probe `sys.schemas` before `CREATE SCHEMA` on Fabric to stop spurious ERROR logs, re-read the budget validator so concurrent spend does not lose an operator's save, and move credential re-encryption, announcement and DuckDB upload cleanups onto scheduled platform Automations with run records and **Run now**. (#6082) @pradipsodha-acceleratedata, (#6116) @ntad68, (#6119) @hbanerjee74, (#6133) @hbanerjee74, (#6141) @hbanerjee74, (#6142) @hbanerjee74
- Fix model-catalog and navigation clarity: keep the Intent title in Code View and move **Leave intent** past the divider, explain why the LLM Profile **Provider** field is locked, set up the Amazon Bedrock role inside the Bedrock profile section, surface Obot catalog deprecation warnings, and name the pull-request feature **Tag Vibedata**. (#6134) @ntad68, (#6155) @vishalhirapara-acceleratedata, (#6163) @hbanerjee74, (#6164) @hbanerjee74, (#6189) @ntad68

### 📚 Documentation

- Document the full telemetry metrics contract, repairing the broken table and adding five emitted metric families. (#6167) @hbanerjee74
- Publish the cross-Domain dependency proposal on dbt mesh, with public, contracted, versioned models consumed through `ref`. (#6126) @ukakkad


### 🔎 Small Fixes/Internal Changes
- @pradipsodha-acceleratedata: #6105, #6072, #6157, #6161
- @ntad68: #6106, #6115, #6190, #6090, #6092, #6074, #6104, #6120, #6123
- @hbanerjee74: #6144, #6132, #6165, #6166, #6073, #6075, #6078, #6080, #6122, #6149, #6151, #6185, #6191, #6068, #6076, #6136, #6140, #6148, #6178, #6186
- @trang-acceleratedata: #6171
- @vibedata-gha-app[bot]: #6065, #6064, #6071, #6069, #6077, #6079, #6081, #6087, #6088, #6089, #6094, #6093, #6097, #6103, #6111, #6113, #6118, #6124, #6127, #6125, #6143, #6145, #6146, #6147, #6159, #6177, #6179, #6187
- @vishalhirapara-acceleratedata: #6052
- @arpit-acceleratedata: #6137
- @ukakkad: #6110

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.83...v0.1.84
