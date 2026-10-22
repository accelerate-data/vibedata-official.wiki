# Release v0.1.70

This documentation was published for **v0.1.70**, built from studio commit `409297acaecb60b9fb13a55b4a60bea6196dc776`.

## Release notes

## [v0.1.70] - 2026-10-22

This release tightens the Intent model — resources are now chosen when you create an Intent, and a single `build` agent drives every kind of work — and fixes a pair of Azure Marketplace installs that previously stalled before they could license. The data-platform work also brings BigQuery, Databricks and Snowflake in line with the "the driving user's own identity creates the sandbox" model already used by Fabric.

- Intent resources are now a create-time choice, any automation can record that choice, and one agent identity drives every Intent (#5506) @ukakkad, (#5512) @ntad68, (#5513) @ntad68
- Azure Marketplace installs now register their required providers and start licensing through the Terms Service (#5518) @arpit-acceleratedata, (#5532) @vishalhirapara-acceleratedata
- BigQuery, Databricks and Snowflake Ephemeral sandboxes now follow the driving user's identity, with the Domain service role taking ownership (#5486) @ukakkad, (#5521) @ukakkad, (#5529) @ukakkad

### ⚠️ Breaking Changes

- Retire the `detect` agent: existing Detect automations are migrated to the `build` agent (migration 0341), so no manual re-creation is needed (#5506) @ukakkad, (#5513) @ntad68

### ✨ New Features

- Edit custom connector sources in place and see each source's last-updated time, with official sources kept read-only (#5517) @hbanerjee74
- Choose at create time whether a new Intent gets a branch and ephemeral workspace, hide the agent picker when only one agent is available, and let any automation record that resource choice (#5512) @ntad68, (#5513) @ntad68
- Align Ephemeral sandbox ownership across platforms: BigQuery and Databricks use a user-created schema prefix with a member grant sweep, and Snowflake creates the Intent database from the driving user's session under a Domain creator role (#5486) @ukakkad, (#5521) @ukakkad, (#5529) @ukakkad
- Accept a Databricks service principal or GitHub OIDC federation for ambient Databricks, so headless hosts and CI runners no longer depend on an interactive CLI login (#5530) @ukakkad
- Drive the Domain CI/CD design-drift gate from a Vertex AI default profile over GitHub OIDC workload identity, with no stored Google credential (#5505) @ntad68

### 🐛 Bug Fixes

- Register the Azure providers a Marketplace install needs (`Microsoft.ContainerService`, `Microsoft.Network`, `Microsoft.KeyVault`, `Microsoft.Cdn`) so a fresh subscription no longer stalls at preflight (#5518) @arpit-acceleratedata
- Start licensing on Azure Marketplace installs by reading the deployment id through the Terms Service instead of a managed-identity read that is always refused (#5532) @vishalhirapara-acceleratedata
- Refuse a Fabric Warehouse Intent with no bridge Lakehouse rather than silently falling back to the Domain's production staging path (#5533) @ukakkad
- Present Domain resources, marketplaces and plugins as compact design-system rows with update times and overflow actions (#5501) @hbanerjee74, (#5515) @hbanerjee74


### 🔎 Small Fixes/Internal Changes
- @ukakkad: #5508, #5520
- @hbanerjee74: #5528, #5531, #5504, #5519, #5509
- @vibedata-gha-app[bot]: #5523, #5525
- @ntad68: #5514

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.69...v0.1.70
