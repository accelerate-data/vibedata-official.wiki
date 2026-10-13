# Release v0.1.68

This documentation was published for **v0.1.68**, built from studio commit `be5931d2a104f28f29e8dced725ad2296276e1d8`.

## Release notes

## [v0.1.68] - 2026-10-13

This release is mostly about resilience and polish: Intent chat now holds onto every agent event even when the connection to the agent drops, Studio traces expose the agent's LLM calls and tool runs, and the UI moves fully onto the design system with a denser, more consistent layout. A set of day-2, licensing, and short-chat readability fixes rounds it out.

- Chat survives connection drops and shows every recorded agent event (#5169) @vishalhirapara-acceleratedata, (#5165) @ntad68
- See the agent's LLM calls and tool runs directly in Studio traces (#5170) @vishalhirapara-acceleratedata
- A denser, fully design-system-driven UI across typography, settings, chat, and observability (#5195) @hbanerjee74

### ✨ New Features
- Show the agent's LLM calls and tool runs in Studio traces (#5170) @vishalhirapara-acceleratedata
- Change Domain and Welcome email on a Marketplace Managed App with the same plan, approval, and result screens as other day-2 operations (#5168) @arpit-acceleratedata
- Archive credit packs and read them back on the Packs list (#5159) @arpit-acceleratedata
- Lead each Intent agent with its own persona definition, and constrain warm AgentSession LLM switching to the profile set it started with (#5189) @vishalhirapara-acceleratedata, (#5163) @hbanerjee74
- Refresh Studio's look with design-system typography, spacing roles, and a denser layout across settings, conversations, and observability (#5195) @hbanerjee74, (#5179) @hbanerjee74, (#5167) @hbanerjee74, (#5160) @hbanerjee74, (#5173) @hbanerjee74, (#5176) @hbanerjee74

### 🐛 Bug Fixes
- Keep chat updating after a connection drop and show every recorded OpenHands event in the Intent transcript (#5169) @vishalhirapara-acceleratedata, (#5165) @ntad68
- Keep tool output visible when an agent error replaces it, keep a tool run in one Tool Activity group when hooks fire inside it, and reveal collapsed raw detail on a transcript search hit (#5180) @ntad68, (#5181) @ntad68, (#5178) @ntad68
- Keep the Build Summary running and failed states readable at short heights and narrow widths, and move keyboard focus to full screen when its details hide (#5194) @ntad68, (#5187) @ntad68, (#5191) @ntad68, (#5192) @ntad68, (#5193) @ntad68
- List your own sessions after the fresh-session window and reopen a reaped Intent without reusing a half-prepared session (#5177) @hbanerjee74, (#5157) @hbanerjee74
- Point the production Terms host at its Cloud Run address and keep cosign v3 signatures on promoted public images (#5198) @vishalhirapara-acceleratedata, (#5156) @arpit-acceleratedata


### 🔎 Small Fixes/Internal Changes
- @hbanerjee74: #5154, #5158, #5162, #5161, #5182, #5184, #5185
- @ukakkad: #5164, #5171, #5166
- @vibedata-gha-app[bot]: #5174, #5175, #5186, #5190
- @ntad68: #5183
- @pradipsodha-acceleratedata: #5188

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.67...v0.1.68
