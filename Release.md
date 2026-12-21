# Release v0.1.94

This documentation was published for **v0.1.94**, built from studio commit `c6845825dcb07a1cc3dccc7b16cd5a4c19757c7a`.

## Release notes

## [v0.1.94] - 2026-12-21

This release reshapes Vibedata's model setup around reusable Providers and a bundled models.dev catalog, turns the doctor into a screen-aware assistant, and adds Inbox messaging plus deeper MWAA/Composer orchestration. It also makes views shareable by URL and brings Intent file changes into one panel.

- **Unified model setup:** reusable Providers and a bundled models.dev Model Catalog. (#7399) @hbanerjee74, (#7409) @hbanerjee74
- **Agent-to-user messaging:** Inbox senders and `inbox_read` across Intent, Doctor and per-Domain MCP. (#7462) @hbanerjee74, (#7461) @hbanerjee74
- **A more capable doctor:** read pasted or uploaded screenshots, inspect the current screen, and manage chats. (#7381) @hbanerjee74, (#7483) @hbanerjee74, (#7486) @hbanerjee74, (#7500) @hbanerjee74

### ⚠️ Breaking Changes

- Move LLM credentials and endpoints onto reusable Providers: each LLM Profile now names a Provider plus a model and execution settings, and a profile whose stored credential cannot be read requires credential re-entry. (#7399) @hbanerjee74, (#7468) @hbanerjee74, (#7467) @hbanerjee74
- Switch to the bundled models.dev Model Catalog; provider route/wire-model and in-app import machinery are removed, and profiles naming a removed model are flagged for repointing. (#7409) @hbanerjee74, (#7434) @hbanerjee74, (#7455) @hbanerjee74
- Update per-Domain MCP clients for API v1 result shapes (`{ data }` or `{ items, total, truncated }`); the server-synthesized `summary` field is gone. (#7458) @hbanerjee74
- Update in-Intent tool calls: `create_intent` and `fork_intent` no longer accept `branchName` (the branch is named from the slug, and a taken slug returns `409 intent.slug_taken`); Intent titles are capped at 80 characters with existing longer titles truncated by migration. (#7372) @hbanerjee74, (#7425) @hbanerjee74
- Rename Google Secret Manager secrets to dlt's names (`sources-<source>-<key>`) now that the binding prefix is dropped; sources may use one section secret or one secret per key. (#7402) @pradipsodha-acceleratedata, (#7426) @pradipsodha-acceleratedata

### ✨ New Features

- Attach screenshots by paste or upload and let the doctor read the image, inspect the current screen's identity, fields and errors with `get_view_context`, read session files from command sandboxes at `/session-files`, and delete or auto-title conversations with grouped tool activity. (#7381) @hbanerjee74, (#7483) @hbanerjee74, (#7486) @hbanerjee74, (#7464) @hbanerjee74, (#7500) @hbanerjee74, (#7427) @hbanerjee74, (#7504) @hbanerjee74
- Let automations, AI clients and the Intent agent leave Inbox items for their user, and read them with the two-mode `inbox_read` tool across Intent, Doctor and per-Domain MCP. (#7462) @hbanerjee74, (#7461) @hbanerjee74
- Run one MWAA or Composer environment as both Production and Ephemeral, refuse overlapping code locations with `orchestrator_code_location_overlap`, derive Airflow Secret Stores from the configured store with worker-read verification, scope MWAA sandbox sessions to the Intent's DAG folder, and pick up plugin fixes for BigQuery dbt on Composer, MWAA error bodies, task-log rendering, MotherDuck output and dbt-only run status. (#7439) @ukakkad, (#7496) @ukakkad, (#7459) @ukakkad, (#7457) @ukakkad, (#7383) @ukakkad, (#7374) @ukakkad, (#7445) @ukakkad
- Find every file an Intent changed in the status-bar Files panel, tag Vibedata on a PR to work on that PR's own branch, and preview dbt models, sources, seeds, snapshots and exposures in the Data assets view. (#7508) @vishalhirapara-acceleratedata, (#7436) @vishalhirapara-acceleratedata, (#7398) @vishalhirapara-acceleratedata
- Open any Studio view from its URL with scope, filters, time window and opened record preserved, including Logs and Audit, with malformed values degrading to a usable view and a notice. (#7488) @hbanerjee74, (#7487) @hbanerjee74

### 🐛 Bug Fixes

- Treat a 429 host as reachable and take over fence rules left by a deleted installation in the Cloud Installer, and let `studio-setup` check exact Azure rights and hand off only what the user cannot do. (#7377) @arpit-acceleratedata, (#7384) @arpit-acceleratedata, (#7361) @arpit-acceleratedata, (#7415) @arpit-acceleratedata
- Get canonical severity levels in the Logs picker and display (including Python `levelname`), read picker values from scoped Loki metric vectors instead of raw log lines, and keep filters independent when scope or the From/To window changes. (#7506) @hbanerjee74, (#7510) @hbanerjee74, (#7517) @h

### 🔎 Small Fixes/Internal Changes
- @hbanerjee74: #7387, #7475, #7479, #7513, #7503, #7416, #7417, #7473, #7501, #7484, #7498, #7373, #7390, #7392, #7389, #7397, #7412, #7411, #7424, #7433, #7440, #7454, #7465, #7474, #7478, #7481, #7492, #7505, #7514
- @vishalhirapara-acceleratedata: #7393, #7421, #7515, #7437, #7443, #7347, #7512
- @pradipsodha-acceleratedata: #7395, #7396, #7400, #7401, #7404, #7423, #7435, #7385, #7428, #7441, #7388
- @ukakkad: #7438, #7452, #7419, #7507, #7509, #7413, #7431, #7446, #7449, #7456, #7502
- @vibedata-gha-app[bot]: #7366, #7367, #7382, #7380, #7386, #7394, #7405, #7403, #7407, #7408, #7410, #7414, #7420, #7418, #7422, #7430, #7447, #7429, #7450, #7451, #7453, #7460, #7469, #7466, #7470, #7471, #7472, #7476, #7482, #7477, #7485, #7491, #7493, #7494, #7499, #7497, #7495
- @arpit-acceleratedata: #7516
- @ntad68: #7371, #7376
