# Release v0.1.64

This documentation was published for **v0.1.64**, built from studio commit `dd66827b11a36f4ce2b1b6f0727aa8a3873adcaf`.

## Release notes

## [v0.1.64] - 2026-10-05

This release adds three new Data Platforms, rounds out Domain Bundles with automated exports and Plugin snapshots, ships a feature-flag system, and makes LLM/agent infrastructure production-ready with generic model discovery, deterministic MCP attach, and scoped Intent Access Tokens. Over 200 commits also bring pervasive bug fixes across Fabric, AWS delegated access, the agent runtime, and the provisioning pipeline.

- **Three new Data Platforms: Databricks, Snowflake, and BigQuery/GCP** — each with identity, binding, per-Intent sandbox, and agent runtime
- **Domain Bundles now cover dbt Docs, Custom Automations, Secrets (names only), and Plugin availability snapshots** — export and import all four alongside the existing categories
- **Feature flags, provision-focused Intent UX, and preview-features page** — unfinished features ship dark and an Owner opts in

### ✨ New Features

- Databricks Data Platform: federated user identity (Route A via `entra_oidc` or Route B via a `databricks` custom OAuth app), a Databricks service principal, Ephemeral mirror catalog, and full agent runtime (#4777) @ukakkad
- Snowflake Data Platform: OAuth user lane (confidential client, PKCE S256, refresh rotation), key-pair service lane, per-Intent sandbox, and agent runtime (#4893) @ukakkad
- Google BigQuery / GCP delegated access: GCP identity library, the `google` IdP kind with delegation, BigQuery binding with keyless service lane, `gcp_secret_manager` Secret Store, and native BigQuery SQL tools (#4822) @ukakkad, (#4878) @ukakkad, (#4891) @ukakkad
- AWS delegated access — Redshift user lane for provisioned clusters (#4644) @ukakkad and Redshift Serverless (#4804) @ukakkad
- Domain Bundle export and import for dbt Docs (`static_index.html`) (#4687) @ntad68, Custom Automations (human-authored markdown-agent Jobs) (#4689) @ntad68, Secrets (names only, never values) (#4688) @ntad68, and Plugin availability snapshot (#4690) @ntad68
- Feature-flag system with a **Preview features** page in Instance Settings — stages `preview`, `upcoming`, and optional `ga` bridge with removal deadline (#4762) @ukakkad
- Provision page replaces the legacy activate/open/repair paths — every "open this Intent" entry goes through the provision DAG (#4612) @hbanerjee74
- Fork is now admission-only — blocked while the source Intent has a running Turn (#4792) @hbanerjee74, and never refused because of an earlier child (#4793) @hbanerjee74
- Domain export chooser with persisted selections, v6 bundles, and DuckDB Intent data retention (#4653) @hbanerjee74
- Obot opens signed in with the existing Studio session — no extra "Continue with" click (#4649) @vishalhirapara-acceleratedata
- Fabric Warehouse Domain CI lane (`/install-ci`) (#4750) @pradipsodha-acceleratedata
- Azure Marketplace managed-application package (`deploy/marketplace/azure/`) (#4710) @arpit-acceleratedata
- Generic per-provider model discovery route replaces the azure-only one — supports azure-foundry, OpenRouter, Together AI, and more (#4712) @hbanerjee74
- One LLM provider registry (`src/shared/llm-providers.ts`) derived into every enumeration site — Zod enum, DB column, FE picker, LiteLLM prefix, Vercel AI SDK mapping, price lookup, model-discovery adapter (#4719) @hbanerjee74
- Searchable provider picker with compact advanced layout (#4763) @hbanerjee74
- azure-foundry profiles call Microsoft Foundry's v1 OpenAI-compatible surface — deployment name as `model`, `Authorization: Bearer`, no `api-version` (#4704) @hbanerjee74
- Relay recovered MCP tools to the agent through a multi-server composite — a server that attaches on retry now actually delivers its tools (#4705) @hbanerjee74
- Deterministic MCP attach settlement with cause-specific failure hints — absolute `nextAttemptAtMs`, terminal-outcome-based `settled`, unref'd watchdog (#4723) @hbanerjee74
- `DBT_PROFILE_NAME` exported into every Intent on every platform (#4746) @pradipsodha-acceleratedata
- On Fabric Domains, Intent Open writes the Intent's own dbt profile so committed `transformation/profiles.yml` runs as-is in git (#4742) @pradipsodha-acceleratedata
- Intents now write Delta straight into their Ephemeral Lakehouse — no local staging, no upload, so `replace` really replaces (#4709) @pradipsodha-acceleratedata
- `studio.agent_tool.call_failure_total{tool_name, reason}` metric for operator alerting on agent tool-call failures (#4675) @hbanerjee74
- `studio.dependency.failure_total` emitted at the outbound-call boundary — distinguishes 401s from 5xx per dependency (#4678) @hbanerjee74, with remaining bare calls routed through `withOutboundCall` (#4691) @hbanerjee74
- Intent chat composer grows with its text up to 250px (12 lines) before scrolling (#4698) @vishalhirapara-acceleratedata
- Standardize user-visible product copy on **Vibedata** across the app, API, CLIs, installer UI, and docs (#4718) @hbanerjee74
- SSO test attempt modelled as an explicit durable state machine in PostgreSQL (#4656) @ntad68

### 🐛 Bug Fixes

- Fix AWS installer day-2 defects: new operation to remove replaced clusters, storage-share permission failure hardening, certificate DNS verification, and Helm-ready A records (#4667) @arpit-acceleratedata
- `lakehouse_query` spells non-finite doubles (`Infinity`, `-Infinity`, `NaN`) instead of collapsing them to `null` (#4797) @ntad68; bounded by bytes with explicit truncation disclosure — `rowLimit` removed from tool input (#4798) @ntad68
- `lakehouse_schema` reports `capReached` only when a row beyond the cap actually exists (#4807) @ntad68; Fabric MLV registry read bounded with fetch-one-past pattern (#4814) @ntad68; narrowed by caller's selectors (#4819) @ntad68; T-SQL `[` correctly escaped in `tableNameContains` selectors (#4824) @ntad68
- Narrow MotherDuck missing-database detection so repair cannot drop a live sandbox — one name-anchored classifier shared by `validateRetained` and `verifyDatabase` (#4743) @ntad68
- Fork status dialog shows the real error and leaves opening the child to the user — cannot be dismissed while running, ends on the new Intent's name (#4766) @hbanerjee74
- Remove NFS slot detach failure by cleaning up the `.studio-store-read-probe` file before `rmdir` (#4720) @ntad68
- A background completion finishing mid-step no longer breaks the conversation (#4770) @hbanerjee74
- Background proactive-item failures (Recap, Insights) are silent, logged, and counted — no red error card for automatic operations (#4772) @hbanerjee74
- Budget cancellation now uses the OpenHands interrupt path; the inline budget notice appears only when the turn was active before cancellation (#4729) @hbanerjee74
- nginx no longer weakens `ETag` headers when compressing JSON — fixes `400 If-Match` on versioned API writes behind the shipped nginx (#4773) @hbanerjee74
- Rolling regression fixes: Domain bundle Plugin snapshot admission, budget sidebar item, stale-contract expectations, and dbt Docs Intent open (#4680) @hbanerjee74; non-container Rolling failures for Domain bundle plugin guard, user-registration event target, and auth-user metadata (#4789) @hbanerjee74; seven further failures including export availability and delegated carry-over (#4833) @hbanerjee74
- Databricks, BigQuery, and Redshift agent-runtime fixes from a manual Intent matrix run (#4854) @ukakkad
- Novita's OpenAI-compatible base URL updated to the vendor's current surface — valid for both Vercel AI SDK and OpenHands runtimes and for model discovery (#4828) @hbanerjee74
- Intent Fork agent tools (`fork_intent`, `check_fork_status`, `open_intent`) hand back to the user instead of polling while the source is locked (#4786) @hbanerjee74
- `tool_search` now classifies live MCP tools by type (`isinstance`), not by a brittle name prefix that never matched the pinned SDK (#4806) @ntad68
- Fix cold resume with OpenHands 1.51 — restore the helper location and `persisted_agent` signature, keep SDK tool verification and persona behavior (#4863) @hbanerjee74
- `agent_tool.dispatched` audit records now carry `metadata.correlation.intentId` on pooled runtimes by reading the Intent context file (#4821) @ntad68
- Persist-grace is now the default for managed-clone Pause reap — opt down with explicit `shortGrace` instead of opting in (#4856) @hbanerjee74
- DuckDB domain bundle import rejects manifests whose schema names don't match the target binding (#4844) @hbanerjee74
- GCP base identity can use Application Default Credentials under delegated auth, matching AWS's default credential chain (#4865) @ukakkad
- Obot image pinned with actionable MCP initialize errors — retains the sanitized JSON-RPC error instead of reducing it to `Bad Request` (#4769) @hbanerjee74
- Relative-source Installed Plugins no longer fail with `422 Could not materialize` when the API process doesn't own the marketplace git clone (#4872) @hbanerjee74
- `readFile` and `file_editor` decode strictly as UTF-8 first, fall back to `charset-normalizer`, and preserve encoding for atomic edit rejection (#4758) @hbanerjee74
- Upgrade gate retries not just connection failures but also "database/role does not exist yet" during Postgres bootstrap (#4826) @arpit-acceleratedata
- Fabric Lakehouse metadata refresh failure carries a token-free `detail` (failing step, HTTP status, Fabric `errorCode`) instead of a bare `remote_failure` (#4733) @ntad68

### 📚 Documentation

- Design proposals for Google BigQuery (#4650) @ukakkad, Databricks (#4668) @ukakkad, and Snowflake (#4668) @ukakkad Data Platforms; spike results for BigQuery (#4666) @ukakkad and Databricks (#4670) @ukakkad; identity decisions for Databricks (#4686) @ukakkad
- One orientation paper covering identity, binding, and runtime across all seven Data Platforms (#4693) @ukakkad, extended with admin setup, token chains, and audience-to-scope map (#4696) @ukakkad
- AWS delegated-access end-to-end identity flow walkthrough (#4694) @ukakkad
- Metrics emission contract reconciled with the actual app-emitted metric set, plus two ADRs enshrining the boundary (#4647) @hbanerjee74
- Agent-readiness design updated with a third instrument (LLM) chosen by answer shape rather than difficulty (#4658) @hbanerjee74
- Licensing credit-pack implementation plans and system design (Azure Marketplace) (#4684, #4734, #4747, #4753, #4761) @vishalhirapara-acceleratedata
- Design spike for dynamic MCP discovery and connect-on-use (#4699) @ntad68
- macOS NFS read-stall spike findings recorded — no fix implemented (#4860) @hbanerjee74
- Audit Records view design in Org Settings (#4697) @ntad68
- Environment-message review and approved chat-presentation categories (#4832) @hbanerjee74
- Intent create/open pipeline benchmark design and run results (#4862) @hbanerjee74
- Manual Intent matrix run results and resource ledger (#4866, #4868) @ukakkad


### 🔎 Small Fixes/Internal Changes
- @hbanerjee74: #4827, #4646, #4669, #4674, #4795, #4655, #4659, #4664, #4679, #4836, #4838, #4846, #4869, #4870, #4881, #4883, #4884, #4885, #4886, #4887, #4894, #4648, #4652, #4661, #4672, #4683, #4685, #4701, #4702, #4722, #4736, #4755, #4751, #4779, #4784, #4785, #4794, #4796, #4834, #4837, #4841, #4842, #4840, #4847, #4845, #4871, #4874, #4876, #4875, #4879, #4882
- @pradipsodha-acceleratedata: #4651, #4657, #4662, #4700, #4706, #4756, #4759
- @vibedata-gha-app[bot]: #4654, #4660, #4671, #4665, #4681, #4708, #4714, #4711, #4716, #4726, #4735, #4740, #4732, #4748, #4757, #4760, #4776, #4780, #4783, #4782, #4781, #4787, #4791, #4802, #4803, #4810, #4811, #4813, #4815, #4820, #4823, #4825, #4829, #4830, #4831, #4835, #4839, #4850, #4858, #4857, #4859, #4861, #4864, #4867, #4873, #4880, #4888, #4892
- @ntad68: #4721, #4737, #4790, #4799, #4663, #4730, #4745, #4744, #4749, #4741, #4805, #4812, #4817
- @ukakkad: #4852, #4848, #4853
- @arpit-acceleratedata: #4692, #4767, #4801
- @trang-acceleratedata: #4800

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.63...v0.1.64
