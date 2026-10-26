# Release v0.1.72

This documentation was published for **v0.1.72**, built from studio commit `ea63f4f646fac6714493fe4feaf59b64948a43b1`.

## Release notes

## [v0.1.72] - 2026-10-26

This release makes access failures explainable on every platform we support, gives administrators a real user-offboarding flow, and turns run-history retention into a proper Capacity setting. Two APIs step aside for clearer surfaces and one automation variable is retired, so skim the breaking changes before you upgrade.

- Offboard a departing user through a guided flow that reassigns or deletes their work and revokes every way they could still act (#5510) @vishalhirapara-acceleratedata, (#5586) @vishalhirapara-acceleratedata
- Permission rows for Databricks, BigQuery/GCP, Snowflake and AWS Identity Center name the missing grant and its approver, and Connections → Check works on AWS (#5557) @ukakkad, (#5558) @ukakkad, (#5588) @ukakkad, (#5599) @ukakkad, (#5603) @ukakkad
- Every run family is now reachable, and each keeps its own configurable retention (#5567) @hbanerjee74, (#5587) @hbanerjee74

### ⚠️ Breaking Changes

- Retire the unused Intent channel subsystem — binding, pairing, inbound messages, webhook delivery, the delivery-health UI and their published API contracts — with a forward migration dropping the three channel tables (#5657) @hbanerjee74
- Read Archive data from the new `GET /api/v1/archive/{usage|credit-packs|audit}` surface; `source=storage` is retired on the usage, credit-pack and audit APIs and now answers `400` (#5627) @hbanerjee74
- Set run-history retention per run family in Settings → Capacity; `AUTOMATION_RUN_DELETE_AFTER_SECONDS` is retired, and an unset family keeps runs for 7 days (#5567) @hbanerjee74
- Require a Paired Lakehouse on Fabric Warehouse Domains, set once on Domains created before the field existed (#5562) @ukakkad

### ✨ New Features

- Offboard a user with a four-step Impact → Decide → Confirm → Progress flow: reassign or delete each Intent, automation and membership, stop live sessions, and revoke sessions, tokens and credentials (#5510) @vishalhirapara-acceleratedata, (#5586) @vishalhirapara-acceleratedata
- Declare per-identity-provider permission rows so Intent Open, Connections → Check and Domain Resources name the failing grant across Databricks, BigQuery/GCP, Snowflake and AWS Identity Center (#5557) @ukakkad, (#5558) @ukakkad, (#5588) @ukakkad, (#5599) @ukakkad, (#5603) @ukakkad
- Bind a Databricks secret scope or an AWS Secrets Manager store as a Domain Secret Store, backed by the AWS service lane, Reconcile and Identity Center fixes (#5591) @pradipsodha-acceleratedata, (#5511) @ukakkad
- Make every run family reachable — including Domain Bundle export/import and your own diagnostic runs — and show each history's retention period (#5587) @hbanerjee74
- Read the Marketplace bootstrap key from a managed app with a new reveal-key day-2 operation, and guard the installer's Key Vault with purge protection (#5580) @arpit-acceleratedata, (#5593) @arpit-acceleratedata

### 🐛 Bug Fixes

- Keep the Domain selection on the landing and explain when creating an Intent is unavailable, instead of blaming an inactive Domain (#5552) @hbanerjee74
- Let users dismiss Agent progress for a viewer and Intent, and stop Insights suggesting a skill the Intent has already used (#5619) @hbanerjee74, (#5618) @hbanerjee74
- Ship ripgrep in the agent image so the agent's `glob` and `grep` stay bounded instead of walking `/proc` until the conversation hangs (#5539) @trang-acceleratedata
- Create Redshift Intent databases with the driving user's own database user and then hand ownership to the service identity; publish dlt destination settings for BigQuery, stop Snowflake keeping staged files, and guard Snowflake dbt writes to the Intent database (#5516) @ukakkad, (#5639) @ukakkad, (#5640) @ukakkad
- Harden the observability API — rate limits, bounded evidence archives, one audit permission, download re-authorization — and give each log class one delivery path: app logs on container stdout, audit records over OTLP (#5612) @hbanerjee74, (#5595) @hbanerjee74

### 📚 Documentation

- Document the Ossie canonical artifacts a Domain keeps — the Canonical Data Model and business ontology — and place ODCS data contracts at the published boundary (ADR-0220, ADR-0222) (#5621) @hbanerjee74, (#5622) @hbanerjee74, (#5629) @hbanerjee74, (#5635) @hbanerjee74
- Propose a read-only Domain MCP for Domain context and a direct Studio MCP provider for external clients (#5569) @hbanerjee74, (#5614) @hbanerjee74


### 🔎 Small Fixes/Internal Changes
- @ukakkad: #5605, #5571, #5579, #5582, #5578, #5590, #5606, #5610, #5624, #5625, #5634, #5637, #5638, #5650, #5651, #5565, #5568, #5623
- @arpit-acceleratedata: #5594, #5566, #5541, #5546, #5575, #5584
- @pradipsodha-acceleratedata: #5626
- @hbanerjee74: #5628, #5659, #5545, #5555, #5556, #5564, #5570, #5583, #5596, #5602, #5601, #5604, #5613, #5615, #5616, #5620, #5631, #5563, #5611, #5641
- @vibedata-gha-app[bot]: #5548, #5561, #5572, #5577, #5554, #5585, #5597, #5598, #5600, #5630, #5607, #5632, #5633, #5654, #5655, #5656, #5653
- @ntad68: #5573, #5576, #5560, #5559, #5581, #5592, #5617

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.71...v0.1.72
