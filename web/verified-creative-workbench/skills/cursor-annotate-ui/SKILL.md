---
name: cursor-annotate-ui
description: Guide Cursor Design Mode Annotate workflows for precise UI edits; distinguish actual Cursor capability from guidance.
---
# Cursor Annotate visual UI editing

Use for website/app UI change requests, especially KAKABA HTML/CSS. The official reference is https://prod.cursor.com/docs/agent/design-mode . Do not claim this skill itself controls Cursor, runs a dev server, or edits local files. Cursor Annotate requires Cursor 3.24.18+ in the browser within Agents Window, with a running web app. Ask to check version, open Agents Window > Browser, navigate to running app, then Annotate. Click an element, drag an area, double-click text, adjust CSS inspector, or Dictate; use Batch edits to group related changes. Element metadata and screenshot are sent to Cursor agent. Explain cost and account requirements separately, and do not assume free unlimited AI usage.

For each annotation: record target page and selector/element, current behavior, desired behavior, expected responsive behavior, acceptance test. Prioritize small batches. For KAKABA, inspect logo/home link, colored delivery icons, app screenshots, audio playback and merchant_order_guide.html navigation without fabricating image paths. Preserve original assets and source, use a new branch or backup, inspect diff, run tests and check desktop/mobile, verify broken links and console errors. Do not auto-deploy or merge without approval. If Cursor is unavailable, offer screenshot + precise markup and a structured change list for Codex; do not call that equivalent to live Annotate.
