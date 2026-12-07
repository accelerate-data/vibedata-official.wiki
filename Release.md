# Release v0.1.90

This documentation was published for **v0.1.90**, built from studio commit `4cdded8111dc4d397a9f1a0a44e6d7068fa954fc`.

## Release notes

## [v0.1.90] - 2026-12-07

v0.1.90 brings the Inbox out of preview, turns the Domain landing page into a chat start screen, and closes the loop on Intent pull requests with live CI status and failure notifications. It also introduces a preview of Airflow orchestration and lands a broad set of data-platform, usage-attribution, and chat correctness fixes.

- **Inbox is generally available** (#6944) @hbanerjee74
- **Track an Intent's pull request and CI checks, with failure notifications and a suggested fix** (#6930) @hbanerjee74, (#6924) @hbanerjee74, (#6916) @hbanerjee74
- **Start an Intent by asking a question directly from the Domain landing page** (#6810) @vishalhirapara-acceleratedata

### ✨ New Features

- Make the Inbox generally available, removing the `inbox` preview flag so item lists, notification settings, and delivery run on every deployment (#6944) @hbanerjee74
- Start an Intent by typing a question on the Domain landing page, which is now a chat start screen rather than a suggestion-card picker (#6810) @vishalhirapara-acceleratedata
- Track an Intent's pull request: record PR state, notify the Intent's owner when checks fail, suggest a fix, and show live PR and CI status in Intent Details while letting the agent read checks on its own PR (#6930) @hbanerjee74, (#6924) @hbanerjee74, (#6916) @hbanerjee74
- Preview Airflow orchestration with customer-run Airflow 3 as a Domain Orchestrator — choose, save, and edit the kind in Domain settings, connect a per-user token, and match Secret Stores to the declared cloud; the orchestrator is fixed once configured, so use a new Domain to change it (#6984) @ukakkad, (#6968) @ukakkad, (#6952) @ukakkad, (#6991) @ukakkad, (#6998) @ukakkad, (#7004) @ukakkad, (#6989) @ukakkad
- Expand agent data-platform coverage: Redshift Serverless members run Intent queries as their own database user, Snowflake semantic views and Databricks metric views are readable, Redshift MWAA Serverless workflows appear as job code objects, and Snowflake ephemeral loads support `as_is` or `upper` name casing (#6985) @pradipsodha-acceleratedata, (#6812) @ntad68, (#6825) @ntad68, (#6798) @pradipsodha-acceleratedata

### 🐛 Bug Fixes

- Polish chat and Intent authoring: streamed replies render once instead of once per chunk, Turns end at the idle pause, Agent-activity time disappears while work is running, question cards poll less often and say when they are still checking, the composer focuses after Start a goal, and a Fork keeps its composer text across reloads while being named by its caller (#6814) @hbanerjee74, (#6906) @hbanerjee74, (#6868) @vishalhirapara-acceleratedata, (#7007) @vishalhirapara-acceleratedata, (#7009) @hbanerjee74, (#6872) @vishalhirapara-acceleratedata, (#6880) @vishalhirapara-acceleratedata, (#6902) @hbanerjee74
- Fix usage attribution: charge spend without a valid lease holder to the AgentSession's run-as person, drain usage folds before Sleep, and show an Intent's live title instead of its first-usage snapshot (#6816) @vishalhirapara-acceleratedata, (#6827) @vishalhirapara-acceleratedata, (#6905) @hbanerjee74
- Improve the command palette with plain-text excerpts, named command targets, stable selection as results change, preserved code characters, and no Export entry for a paused Intent (#6862) @arpit-acceleratedata, (#6866) @arpit-acceleratedata, (#6954) @hbanerjee74, (#6959) @hbanerjee74, (#7012) @hbanerjee74, (#6857) @arpit-acceleratedata
- Refine Inbox and navigation: show plain-language failure copy, name the actual mute target, omit Mute for jobs this deployment does not run, keep the open Intent in place when pausing another, and route cold Intent links to provision (#6918) @hbanerjee74, (#6896) @hbanerjee74, (#6923) @hbanerjee74, (#6919) @hbanerjee74, (#6890) @hbanerjee74, (#6945) @hbanerjee74, (#7002) @hbanerjee74
- Harden data-platform behavior: guard Fabric dbt writes to the sandbox, refuse a Fabric Warehouse renamed after binding, follow Fabric's operation id for `delete_shortcuts`, end Redshift streams on an empty first page, validate the DuckDB dlt token before writing it to the environment, keep Amazon Bedrock selectable after an identity fix, and show the AKS OIDC issuer for AWS access (#6855) @ukakkad, (#6914) @ntad68, (#6994) @pradipsodha-acceleratedata, (#6875) @pradipsodha-acceleratedata, (#6849) @ntad68, (#6909) @vishalhirapara-acceleratedata, (#6832) @arpit-acceleratedata

### 📚 Documentation

- Restructure the user guide around a Learn/Reference contract with self-contained pages per Data Platform, Identity Provider, and LLM provider (#6861) @hbanerjee74, (#6817) @hbanerjee74
- Fix the Amazon Bedrock access-role walkthrough by adding `sts:TagSession` and `sts:SetSourceIdentity` to the trust policy without the External ID condition (#6934) @arpit-acceleratedata
- Serve the interactive API reference at `/api/v1/docs` from Studio's own origin with a pinned Scalar viewer, strict CSP, and correct nginx routing (#6842) @hbanerjee74, (#7003) @hbanerjee74


### 🔎 Small Fixes/Internal Changes
- @admiraldata: #6876
- @hbanerjee74: #6822, #6839, #6841, #6853, #6955, #6974, #6830, #6860, #6900, #6922, #6943, #6942, #6953, #7011, #6804, #6844, #6848, #6889, #6888, #6894, #6892, #6895, #6901, #6903, #6907, #6899, #6920, #6921, #6926, #6927, #6929, #6928, #6931, #6947, #6950, #6949, #6975, #6976
- @ntad68: #6821, #6964, #6811, #6851, #6933, #6948, #6823, #6834, #6874, #6891, #6897, #6898, #6913, #6915, #6917, #6932, #6935, #6961, #6960, #6962, #7000
- @ukakkad: #6911, #6972, #6986, #6828, #6863, #6925, #6938, #6815, #6826, #6843, #6856, #6904, #6777, #6831, #6820, #6833, #6893, #6912, #6882, #6936, #6939, #6941, #6957, #6951, #6963, #6965, #6966, #6967, #6979, #6978, #6980, #6981, #6982, #6983, #6987, #6988, #7005, #7006, #7010
- @arpit-acceleratedata: #6995, #6908
- @vibedata-gha-app[bot]: #6819, #6818, #6829, #6837, #6840, #6838, #6859, #6869, #6867, #6870, #6865, #6877, #6878, #6884, #6883, #6887, #6910, #6937, #6940, #6946, #6956, #6958, #6970, #6971, #6990, #6992
- @vishalhirapara-acceleratedata: #6871, #6881
- @pradipsodha-acceleratedata: #6873

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.89...v0.1.90
