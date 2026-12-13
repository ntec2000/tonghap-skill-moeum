---
name: frontend-slides-router
description: Route presentation and PPTX-to-HTML requests to the verified frontend-slides three-preview workflow, preserving sources and validating exports.
---
# Frontend Slides workflow
Upstream: https://github.com/zarazhangrui/frontend-slides (MIT). This is a routing and verification guide, NOT an installation of the upstream software. Forks may differ; do not claim specific template or layout counts without checking the selected repository.

## When to use
Use for presentation requests that need distinctive web slides, 3 visual style previews, PPTX conversion, or PDF output. Do not force this workflow for simple factual answers or standalone diagrams. Use existing presentation, design, and diagram skills as appropriate.

## Procedure
1. Inspect supplied files and gather audience, purpose, target length, density, output format, and source evidence. Do not invent metrics, works, dates, prices, or citations. For user projects (KAKABA, genealogy, exhibitions), preserve all approved copy and images.
2. Generate THREE materially different one-slide style previews (safe, bold, wildcard). Show actual preview outputs, not verbal claims of rendered previews. Stop and ask user to select before creating the full deck, unless user explicitly delegates selection.
3. After selection, build accessible 16:9 web slides, avoid generic AI aesthetics, test overflow, Korean fonts, contrast, image rights, responsive stage scaling, keyboard navigation, and reduced motion.
4. For PPTX input: extract text, notes and media, present extraction for confirmation, preserve original file and all meaningful content. Explicitly distinguish recreated layout from pixel-perfect conversion.
5. For PDF: export actual HTML slides with a browser renderer when available; inspect page count and screenshot legibility. Animated transitions do not survive PDF. If environment lacks browser/export tools, report the limitation rather than claim successful export.
6. Offline promise only if fonts, images, scripts, CSS and other assets are embedded; a single HTML file that imports CDN assets is NOT offline-ready.
7. Report actual deliverables, tested vs untested steps, file locations, and source attribution. Never publish or use paid services without consent.

## Compatibility and setup
Claude Code supports upstream marketplace plugin installation; Codex and other agents can read upstream SKILL.md with filesystem/shell access. A ChatGPT personal plugin guide cannot install CLI binaries, run local browsers, or modify the user's PC by itself. Prefer existing presentation tools for native PPTX if needed.
