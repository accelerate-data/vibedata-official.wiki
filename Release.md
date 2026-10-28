# Release v0.1.75

This documentation was published for **v0.1.75**, built from studio commit `a202419d280e0094a5c9fa22f71641a3015f1cc4`.

## Release notes

## [v0.1.75] - 2026-10-28

This release unifies how you find data access across personal and ambient connections, lets the agent drive Databricks notebooks and jobs from its sandbox, and brings the canonical Ossie semantic model and data contracts into Studio. It also tightens up ambient credential errors, the Obot/`fab` sandbox integrations, and a batch of Settings polish.

- One Connections inventory for personal and ambient access, with a single Data platforms list and shareable detail URLs
- Run Databricks notebooks and jobs from the agent sandbox
- Canonical Ossie semantic model, ontology and data contracts are now first-class Studio surfaces

### ⚠️ Breaking Changes

- Reconnect Databricks connections and register the new `dbx.jobs` and `dbx.workspace` scopes on your OAuth app; the permissions contract now requests them for sandbox runs (#5721) @pradipsodha-acceleratedata

### ✨ New Features

- Unify personal and ambient access into one Connections inventory, shown as a single Data platforms list with stable, reloadable detail URLs; the old Domain resources URL redirects (#5715) @hbanerjee74, (#5703) @hbanerjee74
- Bake Databricks CLI 1.21.0 into the Agent Server image and request the jobs/workspace scopes so agents can run notebooks and jobs from the sandbox (#5721) @pradipsodha-acceleratedata
- Surface the canonical Ossie model, ontology and data contracts with `semantic_query`, the pinned Ossie compiler and the VD-7139 CI gates (#5749) @ukakkad, (#5751) @ukakkad
- Give Profile routed tabs and a dedicated Repository access section for the GitHub connection (#5727) @hbanerjee74
- Render every Studio date and time through the design-system Timestamp primitive, so all viewers see one fixed format in their own time zone (#5698) @ntad68

### 🐛 Bug Fixes

- Report ambient host-CLI failures with stable codes and actionable host commands, invalidate caches on identity switches, and return one Credential Broker error shape with the credential's real expiry and kind (#5724) @ukakkad, (#5726) @ukakkad
- Load the Credit packs list again on its default month view by restoring optional `from`/`to` on `GET /api/v1/licensing/packs` (#5733) @ntad68
- Fix the agent sandbox and embedded services: `fab` commands no longer fail JWT decoding, and Obot's dynamic routes resolve under `/obot` (#5734) @trang-acceleratedata, (#5744) @hbanerjee74
- Hold Azure Marketplace installs in Maintenance Mode until every companion is healthy instead of opening a degraded Studio, with matching installer result-screen advice (#5743) @arpit-acceleratedata, (#5750) @arpit-acceleratedata
- Align Settings presentation: consistent Domain/Organisation tab spacing, MCP server actions behind the row overflow menu, and corrected empty-state titles, timezone help, archive empty-table placement, disabled-control cursors and Marketplace tooltips (#5728) @hbanerjee74, (#5747) @hbanerjee74, (#5712) @ntad68, (#5719) @ntad68, (#5718) @ntad68, (#5720) @ntad68, (#5714) @arpit-acceleratedata

### 📚 Documentation

- Document the ambient credential lifecycle and bring ADR-0210's status table and audience rules back in line with the code (#5723) @ukakkad


### 🔎 Small Fixes/Internal Changes
- @ukakkad: #5717, #5716, #5729
- @vibedata-gha-app[bot]: #5711, #5705, #5730, #5736, #5742
- @hbanerjee74: #5731, #5739, #5745
- @arpit-acceleratedata: #5746, #5636
- @ntad68: #5713, #5740

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.74...v0.1.75
