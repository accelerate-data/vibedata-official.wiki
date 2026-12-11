# Release v0.1.91

This documentation was published for **v0.1.91**, built from studio commit `4fcb5034965d435c3359400d318b2cffeff68802`.

## Release notes

## [v0.1.91] - 2026-12-11

v0.1.91 makes Domain dbt docs open from a shared cache, widens Airflow orchestration to Amazon MWAA and Google Cloud Composer, and surfaces read-only production orchestration. It also expands data-platform coverage, adds memory correction from chat, and hardens the public edge.

- **Open a Domain's dbt docs from a shared cache, rendered with Docglow** (#7132) @vishalhirapara-acceleratedata
- **Run Domains on Amazon MWAA or Google Cloud Composer, with each Intent's Airflow pool created at activation** (#7025) @ukakkad, (#7044) @ukakkad, (#7141) @ukakkad, (#7149) @ukakkad, (#7111) @ukakkad, (#7140) @ukakkad
- **Add read-only production orchestration for Airflow-bound Domains** (#7008) @ukakkad

### ⚠️ Breaking Changes

- Remove CI Profile Sync: the "Sync to GitHub Actions" control and the `gha-setup`/`gha-profile-preview` endpoints are gone, so the repository owner now sets a Domain's CI variables and secrets directly in GitHub (#7157) @ukakkad
- Derive an Intent's branch from its slug: `branchName` is ignored on create and deprecated on Fork, and slug parts must be unique across Domains (#7093) @vishalhirapara-acceleratedata

### ✨ New Features

- Open a Domain's dbt docs from a shared cache, rendered with Docglow, instead of downloading and re-rendering the whole docs file on every visit (#7132) @vishalhirapara-acceleratedata
- Extend Airflow orchestration (preview) with Amazon MWAA and Google Cloud Composer, create each Intent's pool at activation, enforce least privilege through Airflow RBAC, show read-only production DAGs, runs, and task logs, and keep Fabric Lakehouse on the Fabric pipeline (#7025) @ukakkad, (#7044) @ukakkad, (#7141) @ukakkad, (#7149) @ukakkad, (#7111) @ukakkad, (#7140) @ukakkad, (#7008) @ukakkad
- Rework the Intent status bar: move the LLM Profile picker onto it, add a compact pill composer and a Domain landing status row, split MCP from Skills with tool counts, and keep the bar and Usage meter on screen at every width (#6999) @vishalhirapara-acceleratedata, (#7063) @vishalhirapara-acceleratedata, (#7077) @vishalhirapara-acceleratedata, (#7164) @vishalhirapara-acceleratedata, (#7087) @hbanerjee74
- Expand data-platform coverage: read warehouse run history and the asset graph on Databricks, Redshift, Fabric, and Snowflake, run `semantic_query` on Snowflake, create alias views on Redshift, Snowflake, and Databricks, defer Snowflake builds to the production manifest, and load Snowflake notebook SECRETs (#7052) @pradipsodha-acceleratedata, (#7054) @pradipsodha-acceleratedata, (#7108) @pradipsodha-acceleratedata, (#7015) @pradipsodha-acceleratedata, (#7067) @pradipsodha-acceleratedata, (#7122) @pradipsodha-acceleratedata, (#7166) @pradipsodha-acceleratedata
- Improve agent tools and APIs: correct memories from chat with `search_memory`, `/remember`, and `/forget`; serve only runnable, platform-matching recipes with totals and truncation hints; add a prompt-offer endpoint and an optional `Idempotency-Key` on send-message (#7174) @hbanerjee74, (#7082) @hbanerjee74, (#7088) @hbanerjee74, (#7089) @hbanerjee74, (#7126) @hbanerjee74, (#7150) @hbanerjee74, (#7138) @hbanerjee74

### 🐛 Bug Fixes

- Keep composed text when a send is refused, admit attachments per file with named errors, and rebuild pending approvals, questions, and usage after a same-owner backend restart (#7016) @hbanerjee74, (#7013) @hbanerjee74, (#7017) @hbanerjee74, (#7014) @hbanerjee74
- Reset "Worked for" at the settled edge, show duration only on the newest turn, read the conversation tail for next-step suggestions, and put a found Intent's lifecycle commands behind its own action page (#7027) @hbanerjee74, (#7060) @hbanerjee74, (#7175) @hbanerjee74, (#7021) @hbanerjee74
- Follow Fabric list pages to the end, repair poisoned Snowflake hand-overs, build in place on MotherDuck, treat `CI__` Snowflake databases as engine-owned, cap BigQuery sandbox dbt runs at 10 GiB, and fall back to the next validated address for Airflow calls and MCP icons (#7041) @ntad68, (#7096) @ntad68, (#7139) @ntad68, (#7115) @pradipsodha-acceleratedata, (#7047) @ntad68, (#7151) @ntad68, (#7134) @ntad68
- Harden the public edge with HSTS, report-only CSP, generic error pages, and `security.txt`, redact presigned-URL credentials from Databricks job output, and disable Scalar's hosted controls on the API reference (#7152) @hbanerjee74, (#7173) @ntad68, (#7180) @ntad68, (#7094) @hbanerjee74
- Replace the raw failed-count badge with latest-run automation health, print DNS records in the Marketplace installer and block Create on Container Instances quota, wait longer for External Secrets and Argo CD, and name notification alerts in plain language (#7123) @hbanerjee74, (#7176) @hbanerjee74, (#7073) @arpit-acceleratedata, (#7197) @arpit-acceleratedata, (#7056) @hbanerjee74

### 📚 Documentation

- Document Azure private and Marketplace installs end to end, including quota, DNS records, and removal (#7049) @arpit-acceleratedata, (#7075) @arpit-acceleratedata
- Document GitHub OIDC trust for Snowflake, customer-run Airflow worker prerequisites and the agent deploy step, and Ephemeral catalog grants (#7121) @pradipsodha-acceleratedata, (#7137) @ukakkad, (#7023) @ukakkad, (#7153) @ukakkad, (#7163) @ukakkad
- Publish Snowflake and Databricks backend functional specs with a matching CONTEXT glossary (#7194) @pradipsodha-acceleratedata, (#7196) @pradipsodha-acceleratedata
- Link the Cookbook and getVibedata.ai from the docs nav and serve clean URLs with canonical tags (#7114) @admiraldata, (#7112) @admiraldata


### 🔎 Small Fixes/Internal Changes
- @ukakkad: #7113, #7030, #7147, #7181, #7184, #7069, #7070, #7154, #7165
- @arpit-acceleratedata: #7145, #6977, #7092, #7104, #7066
- @ntad68: #7048, #7101, #7148, #7050, #7146, #7034, #7026, #7046, #7055, #7068, #7071, #7095, #7097, #7098, #7110, #7086, #7125, #7131, #7133, #7142, #7143, #7144, #7171, #7156, #7179, #7178
- @hbanerjee74: #7053, #7062, #7183, #7189, #7191, #7029, #7080, #7083, #7124, #7159, #7161, #7028, #7036, #7038, #7040, #7042, #7045, #7058, #7064, #7091, #7119, #7127, #7188
- @pradipsodha-acceleratedata: #7135, #7061, #7074, #7106, #7158, #7035, #7167
- @vishalhirapara-acceleratedata: #7065, #6879, #7105, #7043
- @vibedata-gha-app[bot]: #7018, #7019, #7020, #7022, #7031, #7032, #7039, #7051, #7059, #7072, #7078, #7079, #7081, #7084, #7102, #7116, #7109, #7120, #7130, #7129, #7136, #7155, #7168, #7169, #7172, #7185, #7186, #7190

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.90...v0.1.91
