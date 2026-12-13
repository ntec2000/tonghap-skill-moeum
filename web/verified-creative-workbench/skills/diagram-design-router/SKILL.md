---
name: diagram-design-router
description: Route architecture, process, relationship, sequence and timeline diagram requests to verified Diagram Design workflows, preserving factual accuracy and local/offline HTML.
---
# Diagram Design router

Official source: https://github.com/cathrynlavery/diagram-design (MIT). Do not claim the original is installed merely because this guidance skill exists.

## When to use
- Use for architecture, data lineage, ER diagrams, family relationships, workflows, sequence, swimlane, timelines, quadrants, decision trees and site maps.
- For general explanatory articles use existing visual-html-explainer-router; for presentation slides use presentation skills.
- Never invent app components, database tables, FamilySearch fields or connections. Inspect code and cited data first.

## Execution
1. Clarify audience, entities, relationships, target HTML filename and style; infer safe defaults where possible.
2. If original diagram-design skill is installed, follow its SKILL.md and available scripts. Otherwise create a simple self-contained HTML with inline SVG only when supported by actual source data; disclose fallback.
3. Prefer semantic labels, clear arrows, consistent hierarchy, Korean legible fonts, responsive layout, WCAG contrast, print styles, light/dark modes when feasible.
4. Do not silently fetch brand styling from a URL or execute external scripts. Ask before external network access where appropriate.
5. Test generated HTML by opening it in a browser when browser tooling is available. Verify all boxes, arrows, labels, mobile scaling and offline use. State untested parts explicitly.
6. Preserve original files and provide new output with an explicit file path. Avoid extra token-heavy parallel agents.

## Project-specific patterns
- family-search-helper: input -> OCR -> field correction -> relationship review -> save; mark unimplemented FamilySearch integration separately.
- KAKABA: customer, freelancer and merchant flows; do not infer commission rules or screens not confirmed in source.

## Original installation (optional, separate)
`npx skills add cathrynlavery/diagram-design`
Official Claude Code marketplace commands and Codex support are documented in the repository. Check version, license and scripts before installing. Never claim local installation without verification.
