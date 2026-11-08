# Release v0.1.83

This documentation was published for **v0.1.83**, built from studio commit `77b9ae5e38a31cd2e7864c250d7d1af3db390035`.

## Release notes

## [v0.1.83] - 2026-11-08

This release lands Snowflake-native secret storage with an SPCS runner, brings Snowflake's delegated agent tools to parity with Databricks, and removes the retired ingress-nginx controller from Kubernetes installs in favour of the installer-owned entrance Service. It also closes a large batch of security and reliability gaps across the native data tools and the Identity Provider / Secret Store transports.

### ⚠️ Breaking Changes

- Kubernetes installs no longer ship ingress-nginx (retired upstream); the installer-owned `ingress-public` entrance Service now fronts the frontend, which listens on port 8081 for edge traffic, with the edge-origin guard moved into the frontend nginx — existing cloud installs migrate in place during upgrade (old `ingress-nginx` release, Service and namespace removed, reserved public IP rebound by name), and rolling back across this cutover to an older release is unsupported. (#6061) @hbanerjee74, (#6066) @arpit-acceleratedata

### ✨ New Features

- Add a Snowflake-native Secret Store (`snowflake_secrets`) with Open and Reconcile secret checks and an SPCS job-service runner; new Snowflake Domains default to it, while `none` stays available for legacy and credential-free bindings. (#6037) @ukakkad
- Bring Snowflake delegated auth to Databricks parity: `list_code_objects`, `describe_view` and `describe_stored_procedure` now work on Snowflake, and `lakehouse_schema` reports declared primary, unique and foreign keys plus column and table comments. (#6054) @ukakkad

### 🐛 Bug Fixes

- Harden and bound the native data tools: move the MotherDuck token out of the `md:` URI, refuse unsafe ODBC connection-string delimiters, allowlist `FABRIC_API_URL` to `*.fabric.microsoft.com`, and add query timeouts, row/byte caps, structured diagnostics and residue cleanup so failures are visible and classifiable. (#6035) @ntad68, (#6048) @ntad68
- Stop leaking credential material through the shared idempotency ledger and vault receipts by switching to keyed request fingerprints and scrubbing stored plaintext, and run Identity Provider discovery, JWKS and the Entra token exchange over bounded, cancellation-aware transports. (#6053) @ukakkad
- Return `secret_store.credential_rejected` when a stored secret-store credential is expired or revoked, instead of the misleading `secret_store.permission_denied`. (#6027) @ntad68
- Explain in the approval card when a recovered agent session is still using the confirmation settings it started with, rather than leaving the pause unexplained. (#6033) @ntad68
- Restore default tools for delegated subagents so children keep `think` after the OpenHands 1.60.1 runtime upgrade. (#6045) @ntad68


### 🔎 Small Fixes/Internal Changes
- @arpit-acceleratedata: #6025, #6042
- @pradipsodha-acceleratedata: #6036, #6046, #6051
- @vibedata-gha-app[bot]: #6040, #6039, #6044, #6047, #6043, #6049, #6050, #6060, #6062, #6058
- @hbanerjee74: #6059, #6063, #6057
- @ukakkad: #6055
- @ntad68: #6028

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.82...v0.1.83
