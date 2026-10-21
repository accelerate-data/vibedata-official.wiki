# Release v0.1.69

This documentation was published for **v0.1.69**, built from studio commit `f14240d7cac71df9885a33ba4fe29253204293df`.

## Release notes

I have enough context on style. Here are the release notes:

## [v0.1.69] - 2026-10-21

This release rounds out Studio's model support and agent hardening: Amazon Bedrock, Snowflake Cortex and GCP Vertex AI join the LLM profile providers, Azure Marketplace installs can finally buy credits, and a delegated agent no longer carries your personal cloud or GitHub credentials. A large pass of Intent runtime recovery, conversation polish, pricing and data-tool fixes fills out the rest.

- Add Amazon Bedrock, Snowflake Cortex, and GCP Vertex AI as LLM profile providers (#5127) @ntad68, (#5133) @ntad68, (#5444) @ntad68
- Turn on credit purchases for Azure Marketplace installs (#5244) @arpit-acceleratedata, (#5503) @arpit-acceleratedata
- Harden what a delegated agent can do with your credentials: App-scoped git, no tenant-wide Azure tokens, no protected runtime paths (#5457) @ukakkad, (#5474) @ukakkad, (#5476) @ukakkad, (#5348) @hbanerjee74

### ✨ New Features
- Add Amazon Bedrock, Snowflake Cortex, and GCP Vertex AI as LLM profile providers (#5127) @ntad68, (#5133) @ntad68, (#5444) @ntad68
- Make the Credit packs page appear on Azure Marketplace installs so administrators can buy credits (#5244) @arpit-acceleratedata, (#5503) @arpit-acceleratedata
- Adopt one object-list pattern across Org and User settings, split Identity Providers into a list and item page, and add agent memory records and a read-only Archive page (#5498) @hbanerjee74, (#5479) @hbanerjee74, (#5256) @hbanerjee74, (#5231) @arpit-acceleratedata
- Compare granted against required identity permissions for Fabric and Azure Key Vault at connect time, with actionable guidance (#5227) @ukakkad, (#5335) @ukakkad
- Give agents seven read-only "understanding" tools and list Domain resources for every data platform (#5475) @ukakkad, (#5485) @ukakkad

### 🐛 Bug Fixes
- Harden agent credentials: delegated agents use the Domain repo's App installation token, cannot mint tenant-wide Fabric Azure tokens, and cannot reach protected runtime paths from the terminal (#5457) @ukakkad, (#5474) @ukakkad, (#5476) @ukakkad, (#5348) @hbanerjee74
- Recover stranded Intent runtime storage, keep terminal sessions alive while someone is reading, and let closed Intents replace a deleted LLM profile (#5254) @hbanerjee74, (#5317) @hbanerjee74, (#5333) @hbanerjee74, (#5345) @hbanerjee74, (#5379) @hbanerjee74
- Rebuild the Intent conversation: one collapsed Agent activity row per step, a centered reading column, one dock for queued messages and questions, and one top dock that explains a stopped agent loop (#5363) @hbanerjee74, (#5239) @hbanerjee74, (#5380) @hbanerjee74, (#5393) @hbanerjee74, (#5349) @hbanerjee74, (#5468) @hbanerjee74
- Price cache reads at the cache rate and apply off-peak rates, and require a context window on every saved LLM profile (#5369) @hbanerjee74, (#5295) @hbanerjee74, (#5300) @hbanerjee74
- Accept Parquet in the session-local data tools, read empty files and single-file grep paths, and let Domain Bundle export leave out Intent databases (#5322) @hbanerjee74, (#5262) @hbanerjee74, (#5264) @hbanerjee74, (#5026) @ntad68

### 📚 Documentation
- Document GitHub OIDC trust and Fabric access setup for Domain CI (#5236) @jasonkhaihoang
- Describe sub-agents as rows in the Agent activity user guide (#5365) @hbanerjee74


### 🔎 Small Fixes/Internal Changes
- @arpit-acceleratedata: #5281, #5242, #5263, #5427
- @ntad68: #5246, #5315, #5329, #5429, #5451, #5464, #5318, #5323, #5324, #5443, #5480, #5200, #5266, #5280, #5312, #5313, #5314, #5310, #5332, #5421, #5131, #5428, #5436, #5439, #5441, #5440, #5448, #5452, #5453, #5460, #5459, #5477
- @hbanerjee74: #5252, #5297, #5361, #5366, #5367, #5371, #5412, #5424, #5483, #5418, #5473, #5502, #5268, #5276, #5283, #5285, #5299, #5309, #5357, #5370, #5364, #5372, #5373, #5377, #5376, #5395, #5396, #5406, #5407, #5410, #5415, #5426, #5447, #5465, #5472, #5493, #5496, #5237, #5238, #5250, #5260, #5274, #5269, #5286, #5290, #5289, #5292, #5293, #5294, #5306, #5316, #5320, #5321, #5327, #5326, #5350, #5346, #5355, #5358, #5362, #5375, #5378, #5384, #5385, #5389, #5392, #5398, #5401, #5400, #5402, #5404, #5405, #5399, #5408, #5409, #5416, #5419, #5411, #5425, #5423, #5433, #5435, #5442, #5449, #5461, #5463, #5455, #5462, #5471, #5481, #5484, #5495
- @trang-acceleratedata: #5249, #5330, #5334, #5438, #5469, #5494
- @ukakkad: #5352, #5445, #5243, #5247, #5270, #5233, #5234, #5261, #5336, #5339, #5341, #5351, #5434, #5482, #5499
- @vibedata-gha-app[bot]: #5240, #5241, #5245, #5253, #5248, #5255, #5265, #5271, #5279, #5287, #5291, #5298, #5302, #5303, #5301, #5305, #5304, #5308, #5311, #5319, #5325, #5331, #5337, #5340, #5342, #5343, #5344, #5354, #5347, #5359, #5374, #5382, #5383, #5390, #5397, #5417, #5420, #5432, #5446, #5450, #5454, #5414, #5466, #5467, #5489, #5491, #5492, #5497, #5500
- @vishalhirapara-acceleratedata: #5257, #5258, #5259, #5272, #5273, #5267, #5275, #5277, #5282, #5284, #5288, #5328
- @pradipsodha-acceleratedata: #5338, #5360, #5368

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.68...v0.1.69
