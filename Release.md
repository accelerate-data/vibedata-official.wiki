# Release v0.1.89

This documentation was published for **v0.1.89**, built from studio commit `33aa53dbc6adae6fac1350d33d7b4f3b4e80f4e8`.

## Release notes

## [v0.1.89] - 2026-12-03

This release rebuilds the opened Intent around a full-width conversation and a bottom status bar, lets creators name Intents up front, and adds private cloud installation plus broader AWS sign-in. It also hardens agent permissions and clears a long list of reliability, data-platform, and accessibility defects.

### ⚠️ Breaking Changes
- Require `title` and `slug` on both agent-facing `create_intent` tools; agent and MCP callers must supply them instead of relying on Studio-generated names (#6717) @hbanerjee74

### ✨ New Features
- Rebuild the Intent workspace with a bottom status bar for Goal, Subagents, Branch, Files, Sources, and MCP/skills, move the Usage meter onto the bar, and name each subagent in its panel (#6702) @vishalhirapara-acceleratedata, (#6808) @vishalhirapara-acceleratedata, (#6753) @vishalhirapara-acceleratedata
- Name an Intent when creating it with a title, editable slug and branch, and type; use a single New intent button and a suggested slug, and have agent tools report the branch name the server actually created (#6646) @vishalhirapara-acceleratedata, (#6676) @vishalhirapara-acceleratedata, (#6694) @vishalhirapara-acceleratedata, (#6749) @vishalhirapara-acceleratedata, (#6787) @ntad68
- Install privately on Azure from the local installer or Azure Marketplace, sign in to AWS with Identity Center, a profile, or access keys, and derive AWS base identity from the cluster on EKS, AKS, and GKE (#6681) @arpit-acceleratedata, (#6720) @arpit-acceleratedata, (#6776) @arpit-acceleratedata, (#6813) @arpit-acceleratedata, (#6674) @arpit-acceleratedata
- Manage the Inbox in bulk: select rows or all, mark read, archive, delete, restore, mark all read, archive all, and empty Trash (#6743) @ntad68
- Preview conversation-grounded Prompt Suggestions with next-step ghost text, and split model-profile execution settings into Context, Sampling, Reasoning, Caching, and Costs sections with API mode beside Model (#6647) @hbanerjee74, (#6677) @hbanerjee74, (#6642) @hbanerjee74

### 🐛 Bug Fixes
- Refuse `--upload-pack` in always-allowed `git fetch`/`git pull` families, deny the build agent secret reads, environment dumps, and vendor writes, deduplicate API security headers, and clear critical/high npm advisories in `cross-spawn`, `react-router`, `ws`, and `tar` (#6583) @ntad68, (#6778) @ntad68, (#6610) @hbanerjee74, (#6695) @arpit-acceleratedata, (#6691) @arpit-acceleratedata, (#6737) @hbanerjee74
- Bound `read_file` and tool observations so one large payload cannot OOM the API, cap chat attachments at 10 MB per file/50 MB total/10 files, keep full trace exports under a 10 MiB ZIP, give Snowflake loads the worker deadline, list BigQuery datasets past 10,000, cap each DuckDB process at 20% of its container, and let DuckDB downloads run without a Domain lock (#6607) @hbanerjee74, (#6612) @hbanerjee74, (#6616) @hbanerjee74, (#6606) @hbanerjee74, (#6621) @hbanerjee74, (#6584) @ntad68, (#6548) @pradipsodha-acceleratedata, (#6565) @ukakkad, (#6529) @hbanerjee74
- Make `lakehouse_query` read-only on Domain targets, refuse dbt models that write outside the Intent's database on Redshift, MotherDuck, and DuckDB, run MotherDuck queries on MotherDuck's side, read BigQuery views from the caller's dataset, fix Redshift selectors and Fabric/named-selector lineage, map ephemeral schemas through the environment prefix, and accept truncated asset definitions (#6665) @ntad68, (#6741) @ntad68, (#6779) @ntad68, (#6773) @ntad68, (#6659) @ntad68, (#6768) @pradipsodha-acceleratedata, (#6780) @ntad68, (#6671) @ntad68
- Settle finished Turns, stop false "Agent session stopped" docks and growing durations, keep a refused Mark as merged lease and make Close/Delete/Archive own the pull request, keep fork and archive copy truthful, treat automation-driven sessions as headless and dedupe Inbox items, refresh automation runs live, run budget preflight before automation Intents and name the exhausted scope, and bill cache-hit tokens at the cache rate (#6571) @hbanerjee74, (#6576) @hbanerjee74, (#6710) @hbanerjee74, (#6712) @hbanerjee74, (#6802) @hbanerjee74, (#6586) @hbanerjee74, (#6766) @hbanerjee74, (#6771) @hbanerjee74, (#6772) @hbanerjee74, (#6746) @hbanerjee74, (#6758) @hbanerjee74, (#6754) @hbanerjee74, (#6716) @hbanerjee74, (#6733) @hbanerjee74, (#6755) @hbanerjee74, (#6793) @vishalhirapara-acceleratedata
- Make Cmd+K the single Intent search with conversation-content matches and safely gated actions, stop the Intent-open request storm, keep toasts clear of Send/Stop, show full commands and key arguments on approval cards, render reasoning-only and rejected steps correctly, add Retry and bounded reads to LLM profiles, explain empty Share/Reassign lists, load dbt docs at any `<head>` size and revalidate repeat visits, state why settings actions are disabled, and fix 320px/400% zoom and label-in-name defects (#6629) @hbanerjee74, (#6643) @hbanerjee74, (#6644) @hbanerjee74, (#6631) @hbanerjee74, (#6628) @hbanerjee74, (#6708) @vishalhirapara-acceleratedata, (#6744) @ntad68, (#6541) @hbanerjee74, (#6633) @hbanerjee74, (#6645) @hbanerjee74, (#6627) @hbanerjee74, (#6637) @hbanerjee74, (#6638) @hbanerjee74, (#6788) @ntad68, (#6762) @vishalhirapara-acceleratedata, (#6789) @vishalhirapara-acceleratedata, (#6609) @hbanerjee74, (#6618) @hbanerjee74, (#6752) @hbanerjee74, (#6536) @ntad68, (#6534) @ntad68, (#6562) @ntad68, (#6569) @ntad68, (#6573) @ntad68, (#6574) @ntad68, (#6795) @hbanerjee74

### 📚 Documentation
- Reorganize the user guide around product workflows, add a Quickstart section, collapse sidebar sections, and fold Start here into Use Vibedata (#6693) @hbanerjee74, (#6703) @hbanerjee74, (#6707) @hbanerjee74, (#6801) @hbanerjee74, (#6805) @hbanerjee74, (#6809) @hbanerjee74
- Serve the docs site from `docs.getvibedata.ai` instead of the GitHub Pages project path (#6697) @admiraldata, (#6699) @hbanerjee74
- Open this install's live Scalar API reference from the account menu (#6706) @hbanerjee74
- Document the Landlocked Agent Server preview, its host requirements, and the private files it protects (#6668) @bhabox


### 🔎 Small Fixes/Internal Changes
- @ntad68: #6539, #6588, #6799, #6582, #6537, #6696, #6546, #6547, #6555, #6554, #6559, #6556, #6579, #6589, #6599, #6662, #6661, #6709, #6719, #6745, #6790, #6794
- @arpit-acceleratedata: #6540, #6543, #6535, #6566, #6690
- @pradipsodha-acceleratedata: #6563, #6700, #6759, #6767, #6775, #6530, #6503, #6763, #6765, #6764, #6797, #6807, #6542, #6564, #6581, #6673
- @hbanerjee74: #6572, #6604, #6623, #6751, #6756, #6732, #6760, #6803, #6545, #6624, #6688, #6689, #6692, #6704, #6714, #6593, #6602, #6603, #6615, #6619, #6630, #6639, #6640, #6679, #6713, #6742, #6740, #6757, #6761, #6806, #6544, #6590, #6596, #6594, #6605, #6625, #6626, #6622, #6632, #6641, #6648, #6680, #6672, #6685, #6686, #6711
- @ukakkad: #6552, #6577, #6461, #6670, #6750, #6657, #6578, #6585, #6608, #6611, #6669
- @bhabox: #6663, #6664, #6468
- @jasonkhaihoang: #6326
- @vibedata-gha-app[bot]: #6531, #6532, #6538, #6550, #6551, #6558, #6560, #6561, #6568, #6570, #6580, #6595, #6598, #6600, #6601, #6614, #6620, #6635, #6636, #6634, #6654, #6658, #6656, #6655, #6666, #6678, #6683, #6684, #6705, #6701, #6718, #6734, #6738, #6748, #6747, #6770, #6785, #6783, #6784, #6792, #6796
- @vishalhirapara-acceleratedata: #6698

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.88...v0.1.89
