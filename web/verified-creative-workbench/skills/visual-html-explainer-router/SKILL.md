---
name: visual-html-explainer-router
description: Route complex explanations to the MIT licensed Answer me with HTML skill when actually installed; otherwise offer a clearly labeled fallback.
---
# Visual HTML explainer router

Official project: https://github.com/QingYunA/answer-me-with-html (MIT). This is integration guidance, not the upstream skill binary.

## Decision
- Prefer ordinary concise chat for trivial answers. Use a one-page Korean HTML explainer for complex flows, architecture, multi-option comparisons, diagrams, or requested visual guides.
- Check if Node.js >=20 and the original `answer-me-with-html` skill/`am` CLI are actually installed before invoking. Never pretend the original CLI was installed or run.
- With installed original skill: write compact extended Markdown in Korean and let the bundled `am` CLI render tables/flow/sequence diagrams; inspect generated HTML and verify it opens offline.
- Without original CLI: provide installation guidance, or generate a clearly labeled custom HTML fallback only when explicitly requested. Do not claim identical benchmark, layout, or upstream feature parity.
- Preserve source documents and existing HTML; output to a new filename. No fabricated business metrics or screenshots.
- Avoid always-on mode by default to reduce token and file accumulation.
- User applications: family-search-helper OCR → correction → relation review → save, and KAKABA consumer/merchant/freelancer visual instructions.

## Install separately in Codex / Cursor
`npx skills add QingYunA/answer-me-with-html` (Node.js 20+). For Claude Code follow upstream marketplace instructions. Obtain permission before installing anything into user's machine or changing agent configuration.

## Verification
Report whether original skill was found, which generator ran, output path, HTML offline behavior, and untested items. Original repository benchmark is a small author test, not guaranteed savings.
