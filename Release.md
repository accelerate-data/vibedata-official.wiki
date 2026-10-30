# Release v0.1.78

This documentation was published for **v0.1.78**, built from studio commit `575ac2806dd25d3bbba198ffa4fcec90a182e4fd`.

## Release notes

## [v0.1.78] - 2026-10-30

This release makes Azure Marketplace installs survive strict customer Azure Policies, restores the legacy in-container paths that older agent conversations still reference, and clears a round of Settings navigation and plugin-listing defects.

### ✨ New Features

- Make Azure Marketplace installs pass common built-in Azure Policies with no action after Create — secure storage defaults, customer tags applied to AKS node pools and Kubernetes-created disks, storage-access and cluster-API address form options, policy-aware preflight, and day-2 takeover of private storage (#5827) @arpit-acceleratedata
- Pin the Marketplace licensing plan version to the package it ships in so new subscriptions carry the `credit-pack` dimension instead of the stale plan (#5828) @vishalhirapara-acceleratedata

### 🐛 Bug Fixes

- Keep `/cache`, `/uploads` and `/secrets` as symlinks to their `/data` homes in the agent server image so existing conversation history, agent memory and docs that name the old paths no longer fail with "No such file or directory" (#5819) @arpit-acceleratedata
- Refresh the plugin list after adding a marketplace so that marketplace's plugins appear immediately instead of after the cache expires (#5826) @ntad68
- Fix Settings navigation residue — remove the stray scrollbar under the sidebar, make the page H1 the first heading, and show a loading skeleton while Org settings resolves its section gate (#5826) @ntad68


### 🔎 Small Fixes/Internal Changes
- @hbanerjee74: #5824

**Full Changelog**: https://github.com/accelerate-data/studio/compare/v0.1.77...v0.1.78
