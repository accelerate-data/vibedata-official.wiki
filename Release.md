# Release v0.1.77

This documentation was published for **v0.1.77**, built from studio commit `b2f735152abbbee19b69258e562ebdd68dd5350d`.

## Release notes

## [v0.1.77] - 2026-10-30

This release finishes the Data Platform identity model, makes Announcements available everywhere, and hardens the agent sandbox: credential boundaries now fail closed, and the protected-path refusal is back. There's also a batch of Redshift, Azure billing, and marketplace fixes.

- **Announcements is generally available** on every install, with no Owner action needed.
- **Data Platform identity model tightened**: invalid platform/lane/store combinations are gone.
- **Agent sandbox hardened**: Landlock is opt-in, and protected-path refusal returns.

### ⚠️ Breaking Changes

- Remove invalid Data Platform × lane × Identity Provider × Secret Store combinations and give each rule one server owner; Databricks Domains that reused their sign-in app as the service identity now read `not_configured` until a Databricks service principal is entered, and AWS/GCP Secret Manager bindings are gated behind flags for new bindings (#5803) @ukakkad

### ✨ New Features

- Make Announcements generally available on every install with no Owner action; the preview flag, its registry entry, and its mount gates are gone (#5781) @hbanerjee74
- Offer Landlock enforcement as an opt-in `landlocked` capability in Instance Settings → Preview features, and restore the payload-only protected-path refusal for `/proc`, `/sys`, `/dev` and `/run` across tools, shells and sub-agents (#5786) @hbanerjee74, (#5813) @hbanerjee74
- Build `semantic_model` assets from a Domain's Ossie logical models instead of MetricFlow `semantic_models:` definitions, with asset layers taken from the repo map (#5796) @ukakkad

### 🐛 Bug Fixes

- Mount Intent cache, uploads and secrets under `/data` so Landlock-enforced containers can read them, and unquarantine the flag-on Intent open (#5792) @arpit-acceleratedata, (#5810) @hbanerjee74
- Close ambient credential paths: agents are refused the service lane and production Databricks tokens, Redshift and BigQuery runtime access fails closed, and expired Redshift passwords surface as a classified dbt error (#5793) @ukakkad, (#5658) @trang-acceleratedata, (#5645) @trang-acceleratedata
- Bill Azure credit packs by `resourceId` on the plan's `credit-pack` dimension, so marketplace installs meter instead of being refused (#5817) @vishalhirapara-acceleratedata
- Resolve the official marketplace at `accelerate-data/vibedata-official` and adopt existing old-slug rows without disturbing installed plugins or Domain exclusions (#5821) @hbanerjee74
- Bring User › Automations, Domain › Automations and Domain resources into design system conformance, with skeleton loading states and aligned headers, dialogs and schedules (#5778) @ntad68, (#5774) @ntad68, (#5814) @ntad68


### 🔎 Small Fixes/Internal Changes
- @vibedata-gha-app[bot]: #5777, #5788, #5805, #5806, #5807, #5811, #5815, #5822
- @hbanerjee74: #5791, #5818, #5823
- @jasonkhaihoang: #5790

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.76...v0.1.77
