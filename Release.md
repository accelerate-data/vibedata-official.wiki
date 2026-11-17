# Release v0.1.85

This documentation was published for **v0.1.85**, built from studio commit `edb6b406167c64ad3a83d5d3b413c7fbdda06fda`.

## Release notes

## [v0.1.85] - 2026-11-17

This release makes cloud installs safer and more predictable, gives Intents a voice in the Inbox, and closes a wide set of data-platform and agent-tooling gaps across Redshift, BigQuery, Snowflake, MotherDuck, Fabric and DuckDB.

- Bring your own encryption key and preflight policy checks now run before a cloud install creates anything.
- Intents report their own news — finished turns, failures, assignments, shares and retention — straight to the Inbox.
- The agent can now run live data-contract checks on every supported warehouse, not just DuckDB.

### ⚠️ Breaking Changes

- Retire Inbox Following: follow/unfollow endpoints and the `autoEnroll` field are gone, so recipients are now named by the producer or resolved from the subject's audience action — existing `ignore` entries are converted to equivalent mutes by migration `0380` (#6188) @hbanerjee74
- Stop publishing the eight Data Platform capability flags that no runtime or UI code read; `second_writer` and `domain_database_export` remain (#6228) @ukakkad

### ✨ New Features

- Let operators encrypt Studio's storage and node disks with their own Key Vault key or KMS key on Azure and AWS, with pre-plan validation of the key, identity, network and subnets (#6211) @arpit-acceleratedata
- Check the customer's cloud policy before the install creates anything — each resource reads Allowed, Blocked or Unverified, Blocked stops at Checks, exclusions of the install's own resource groups are honoured, and the Azure Marketplace form gains a matching Policy check step (#6285) @arpit-acceleratedata, (#6287) @arpit-acceleratedata
- Report Intent activity to the Inbox — turns finished, awaiting confirmation, runtime failed, assigned, shared, idle, completed by pull request and approaching retention deletion — plus four housekeeping kinds for orphan runtimes, crypto-sweep lag, incomplete retention and blocked deletes (#6195) @hbanerjee74, (#6215) @hbanerjee74
- Give a Domain's budget its own section beside Usage, and show its change history as the Organization budget already does — a human Domain Owner can now edit that limit themselves (#6238) @hbanerjee74, (#6243) @hbanerjee74, (#6188) @hbanerjee74
- Show Passed, Failed or Not checked on each Domain Resources row from its last Check, with the refusal message kept across reloads (#6226) @ukakkad
- Install the data-contract engine drivers in the Agent Server, including the SQL Server engine for Fabric, and install the Domain repo's root `requirements.txt` at cold spawn so sessions run the engine their CI resolves (#6261) @trang-acceleratedata, (#6263) @trang-acceleratedata, (#6231) @hbanerjee74

### 🐛 Bug Fixes

- Describe materialized views on Redshift and BigQuery and Snowflake dynamic tables, and let the semantic query tool compile BigQuery SQL (#6173) @trang-acceleratedata, (#6252) @trang-acceleratedata, (#6229) @ukakkad
- Return accurate data-tool results: keep MotherDuck and DuckDB schema reads inside the connected database, list Snowflake Secret Store names under ambient auth, name the types an unfiltered code-object listing could not cover, and send Redshift's CI bundle to `/install-ci` (#6235) @pradipsodha-acceleratedata, (#6257) @ukakkad
- Scope an Inbox mute to the item its row named instead of every job or automation in the container, and label the action "Mute this" (#6239) @hbanerjee74
- Report failures honestly: GitHub tokens without classic scopes get a 403 instead of a 500, Connect requests the Fabric Livy scopes and names a missing permission with Reconnect, and the Intent and Automation MCP tools relay Studio's refusals with their stable codes while surfacing truncation and unknown write outcomes (#6249) @ntad68, (#6253) @ukakkad, (#6258) @ukakkad
- Tidy the interfaces: stop Insights suggesting the Recipe an Intent is already running, drop the edit-lease banner when an Intent opens read-only, and explain the Azure Marketplace virtual network field, while the install retries an `nfsd` thread-start failure instead of exiting (#6200) @vishalhirapara-acceleratedata, (#6240) @hbanerjee74, (#6273) @arpit-acceleratedata, (#6224) @ntad68

### 📚 Documentation

- Refresh the user guide against the shipped product, add a Setup Studio section for Vibedata Owners and cloud operators, and add the Data engineering agent pages with the MCP server catalog (#6216) @admiraldata, (#6220) @admiraldata


### 🔎 Small Fixes/Internal Changes
- @hbanerjee74: #6214, #6246, #6289, #6290, #6213, #6245, #6194, #6193
- @ukakkad: #6227, #6197, #6196, #6230, #6234, #6237, #6223, #6259
- @ntad68: #6232, #6241, #6247, #6248, #6130, #6131
- @pradipsodha-acceleratedata: #6274, #6209, #6212, #6277, #6278, #6281
- @arpit-acceleratedata: #6286, #6291
- @vibedata-gha-app[bot]: #6192, #6198, #6201, #6210, #6208, #6207, #6217, #6218, #6219, #6225, #6236, #6251, #6266, #6262, #6267, #6272, #6279, #6270, #6276, #6269, #6288
- @dependabot[bot]: #6174, #6202, #6203, #6204
- @admiraldata: #6250
- @vishalhirapara-acceleratedata: #6199
- @trang-acceleratedata: #6038, #6275

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.84...v0.1.85
