---
name: opencodex-model-routing
description: Verify and optionally configure OpenCodex model proxy for Codex and Claude Code, without silent system changes or spending.
---
# OpenCodex model routing (optional)

Upstream: https://github.com/lidge-jun/opencodex ; verify current README, release and MIT license before instructions.

## Preconditions
- Do not claim OpenCodex is installed, connected or tested unless verified on the user's actual computer.
- Confirm Windows x64, Node 18+, npm availability, target Codex/Claude Code version and available providers. Prefer backup of original Codex and Claude configs before any change.
- For Bionic local OpenAI-compatible server, verify `http://localhost:1235/v1` is reachable **from the user's PC**, list model IDs and test a non-billable request; never assume localhost from ChatGPT cloud refers to user's computer.
- Ask before installing executables, enabling background services, editing auth/config, linking accounts, or using paid API. Never request or expose API keys in chat.

## Installation and checks (only when user authorizes PC setup)
- Official quickstart: `npm install -g @bitkyc08/opencodex`, then `ocx start`; dashboard defaults to `http://localhost:10100`. Verify release checksums and official install docs.
- `ocx status`, `ocx doctor`, `ocx health`; `ocx init` can wire Codex configuration; inspect proposed changes and backup first.
- Connect provider through dashboard, including OpenAI-compatible endpoints if supported. Verify model ID, protocol compatibility, tool calling, reasoning and streaming with a harmless test before real coding.
- `ocx claude` launches Claude Code through proxy when installed; model picker behavior depends on current CLI/Desktop modes. Do not assert official ChatGPT website can use local models.
- Use `ocx stop` for rollback and verify original configuration restored; independently inspect backups.

## Practical routing for projects
- For `family-search-helper`: use capable model for Korean/Hanja OCR reasoning, entity-boundary checks, and FamilySearch mapping; require actual regression tests and preserve originals.
- For KAKABA HTML: cheaper model for copy/CSS edits, stronger model for complex JavaScript; validate UI and browser tests.
- Avoid changing models mid-critical uncommitted edit; keep git commits, test reports, and cost logs.
- Routing does not create free provider quotas or increase Codex subscription limits. Do not use multi-account pooling to circumvent provider limits.
- If local PC access is unavailable, produce setup instructions only; report installation and tests as NOT DONE.
