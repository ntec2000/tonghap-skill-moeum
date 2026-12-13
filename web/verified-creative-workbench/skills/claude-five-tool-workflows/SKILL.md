---
name: claude-five-tool-workflows
description: Practical, verification-first routing and setup guidance for agent-browser, find-skills, GSD, Taste, and mcp-builder. Not a replacement for the original tools.
---
# Claude Code five-tool workflow guide

## First, verify actual installation
The existence of this skill does NOT mean any of the five upstream tools are installed in Claude Code, Cursor, Codex or ChatGPT. Inspect each tool's official repository and currently supported installation instructions before proposing commands. Do not invent an install command, repository, MCP URL, or available API. User authorization required before installing external tools or connecting accounts. Prefer free options and avoid unapproved API costs.

## Task router
- agent-browser: browser navigation and UI interaction for live site testing, only if actual browser execution is available. Capture URL, browser environment, steps, and observed result. If not available, prepare manual/browser test plan and mark as NOT EXECUTED.
- find-skills: search available skills first and verify exact name, source, version, and license. Do not assume search result is installed.
- GSD: break long coding tasks into small independently testable changes, keep concise checkpoints and acceptance criteria; do not replace source code with excessive planning.
- Taste: review typography, layout, responsive design, spacing, visual hierarchy, interaction, accessibility, and existing design tokens. Keep changes targeted, do not fabricate screenshots.
- mcp-builder: specify target tool, auth, least privilege, data scopes, failure modes, and test procedure; never expose API keys or paste secrets into repositories. MCP design alone does not connect a server.

## User projects
- KAKABA HTML/CSS/JS: agent-browser for actual browser regression if installed; Taste for visual review; GSD for incremental work. Preserve original files and links.
- family-search-helper: GSD for OCR/person mixing fixes; find-skills for suitable verified tools; preserve genealogical originals and records; require person-by-person correctness tests.

## Token and cost guardrails
Reuse existing connected tools before adding duplicates. Limit context to changed files and relevant excerpts. Prefer one agent, one minimal patch and one focused test. Use parallel agents only for genuinely independent high-risk reviews. Confirm user approval for external paid calls.

## Completion report
Report (1) guidance skill installed, (2) actual upstream tool installed/connected yes/no/unknown, (3) commands/tests executed, (4) evidence, (5) remaining actions. Never claim automatic UI interaction or source edits without evidence.
