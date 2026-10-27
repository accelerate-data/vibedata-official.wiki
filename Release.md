# Release v0.1.74

This documentation was published for **v0.1.74**, built from studio commit `6c222a9e162b1d8f2afd1ee0f6df4557ebb747a4`.

## Release notes

## [v0.1.74] - 2026-10-27

This release rebuilds how Studio talks to MCP: connectors now live on a single shared, customer-managed Obot vMCP instead of one deployment per organization, and the MCP settings page splits catalog from instances. It also makes offboarding the only way to delete a user, adds prod-manifest deferral for Snowflake, Databricks, and Redshift Intents, and fixes a set of install-time and settings paper cuts.

- Move MCP connectors onto one shared Obot v0.27 vMCP per installation, with catalog and instance management rebuilt around it (#5642) @hbanerjee74, (#5681) @hbanerjee74
- Make user offboarding the only way to delete a user — `DELETE /api/v1/users/{userId}` now starts offboarding and returns `202` (#5665) @vishalhirapara-acceleratedata
- Let Azure Marketplace customers choose the bootstrap key on the install form, so they can sign in to the install they just created (#5679) @vishalhirapara-acceleratedata

### ⚠️ Breaking Changes

- Retire the legacy per-deployment MCP server and server-instance endpoints: register connectors as components on the shared vMCP catalog instead (#5642) @hbanerjee74
- Remove immediate user deletion — `DELETE /api/v1/users/{userId}` returns `202` with an offboarding job, or `409 offboarding_required` toward the offboarding preview; drive the offboarding flow instead, and avoid offboarding while a rolling upgrade is in flight (#5665) @vishalhirapara-acceleratedata

### ✨ New Features

- Split capacity settings into independently saved Capacity, Retention, and Agent pool tabs, each keeping its own draft and ETag conflict protection (#5680) @hbanerjee74
- Separate MCP catalog entries from configured instances, with partial-name search, catalog filtering, direct instance editing, OAuth setup actions, and new SQL Server, Oracle, and Power BI Authoring catalog entries (#5681) @hbanerjee74, (#5709) @hbanerjee74
- Advertise `semantic_query` to agents and load its pinned Ossie compiler inside the frozen Agent Server (#5697) @ukakkad, (#5691) @ukakkad
- Stage production manifests for Snowflake, Databricks, and Redshift Intents so Open defers unbuilt parents to production (#5676) @pradipsodha-acceleratedata, (#5644) @trang-acceleratedata
- Collect a confirmed bootstrap key on the Azure Marketplace install form, warn that Azure will not show it again, and block install until the customer confirms it is saved (#5679) @vishalhirapara-acceleratedata

### 🐛 Bug Fixes

- Make the installer's Azure NFS storage account require HTTPS, TLS 1.2 and no public blob access so common Azure Policy assignments no longer deny Marketplace installs (#5710) @arpit-acceleratedata
- Read Redshift view definitions in a single leader-node statement, fixing `describe_view` failures on materialized-view catalogs and the one-cursor-per-connection limit (#5666) @ukakkad, (#5673) @ukakkad
- Stop the Secrets Active/Archived filter clipping "Archived" with design-system 2.28.2 segment sizing (#5704) @ntad68
- Record `domain.offboarding.archived` when offboarding archives a last-owner Domain, so the archive leaves an audit trail (#5663) @vishalhirapara-acceleratedata
- Align settings and connection surfaces with the design system: one required-field marker and in-field secret reveal, no repeated "Platform" job qualifier, the GitHub default organization as a summary row, the plugin trust warning in the header, and `StatusIndicator` on User Connections rows (#5686) @hbanerjee74, (#5690) @hbanerjee74, (#5700) @ntad68, (#5678) @hbanerjee74, (#5682) @ntad68, (#5701) @ntad68, (#5662) @ntad68

### 📚 Documentation

- Document AWS delegated-access behaviour for Redshift Intents end to end, covering both topologies, the optional service role, and agent refusal, with settled glossary terms (#5671) @ukakkad


### 🔎 Small Fixes/Internal Changes
- @ukakkad: #5668, #5677, #5696, #5694
- @vibedata-gha-app[bot]: #5660, #5667, #5669, #5670, #5674, #5675, #5688, #5695, #5689, #5693, #5707, #5706
- @hbanerjee74: #5684, #5708, #5692
- @ntad68: #5699, #5661, #5672
- @trang-acceleratedata: #5664, #5702

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.72...v0.1.74
