---
name: claude-four-tools-review
description: Evaluate and selectively integrate ECC, Obsidian, Ponytail, and claude-mem into Claude Code or Codex with verification-first security and cost checks.
---
# Claude Code four-tool review

This skill is a selection and verification guide, not installation of the four products. Check official upstream repository, maintainer, current README, LICENSE, version, maintenance, compatible runtime, permissions and setup commands before any install.

## Candidates
1. ECC (Everything Claude Code): clarify exact repository identity before install; inspect commands, agents, hooks and instructions for untrusted operations. Do not accept popularity or 230,000-user claim without evidence.
2. Obsidian: a local Markdown knowledge vault; not an automatic Claude Code memory connector. Explicitly choose vault path and scope, ensure user consent before reading/writing notes. Preserve originals, backups and avoid syncing secrets.
3. Ponytail: identify actual maintained upstream project before claiming integration. Measure token use, API cost, latency and task quality before/after; never promise 50% savings. Reuse existing cloud-coding-optimizer instructions and avoid duplicates.
4. claude-mem: verify supported agent runtimes, persistence location, access controls, data retention and export/delete controls. Do not imply cross-app universal memory or silently capture private files, credentials, health data or customer records.

## Integration policy
- Claude Code plugins, ChatGPT personal plugin skills, Codex skills and local executables are separate installation targets. Never claim cross-environment installation.
- Start with repository and permission audit, then install in an isolated test project if authorized. Do not run remote shell installers without review.
- For family-search-helper preserve original genealogy images, PDF and database; use dedicated branch and test on synthetic or approved data.
- For KAKABA keep marketing and business source files separate from genealogy data; do not fabricate outcomes.
- Avoid unnecessary always-on hooks, background indexing, high-token context injection, external network exfiltration and duplicate memory systems.
- Only report real execution, measured costs and verified results. If no local runtime access, provide commands as guidance only.

## Output
For each candidate: official repo (verified/unverified), license, purpose, existing overlap, installation target, dependencies, security/privacy risks, actual installation status, measured benefit, recommendation.
