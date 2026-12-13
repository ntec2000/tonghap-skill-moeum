---
name: unslop-design-audit
description: Audit and refine generic AI-generated website design patterns using the upstream heydamir/unslop reference, while preserving existing behavior and verifying changes.
---
# Unslop design audit and refinement

Reference: https://github.com/heydamir/unslop

When asked to remove AI-looking visual patterns from a website, review actual HTML/CSS/JS and screenshots first. Confirm the upstream repository, license, release and Claude Code installation instructions before installing or quoting commands. Do not assume the upstream plugin is installed simply because this guidance skill is present.

## Workflow
1. Inventory current design: typography, spacing, color, contrast, visual hierarchy, responsiveness, gradients, decorative emoji, glowing effects, cards, badges, and repetitive AI-template patterns.
2. Produce a prioritized, specific audit with locations and examples. Do not change files in audit-only mode.
3. Before redesign, preserve original source and assets, business copy, navigation, accessibility, forms, animations and integrations; take a backup or branch.
4. Improve typography scale, rhythm, color consistency and visual hierarchy, avoiding generic visual gimmicks only when inappropriate to brand or use case.
5. Check mobile and desktop viewport widths, overflow, keyboard navigation, reduced motion, contrast, image loading and click behavior with actual browser tools when available.
6. Report changed paths, test evidence, unresolved problems and rollback steps. Never claim a test was run without evidence.

## Suggested Claude Code prompt
Use /unslop to audit this dashboard. Before editing, show the list of generic AI-looking patterns and the proposed direction. Preserve all content and functionality. Only modify files after approval.

## Boundaries
- This is a ChatGPT plugin guidance skill, not installation of the third-party Claude Code plugin on the user's PC.
- Upstream license and attribution must be checked before copying code or distributing assets. The user-supplied image says CC BY 4.0, but that is not an independently verified license determination.
- Avoid adding fictitious testimonials, metrics, logos, or unlicensed fonts/images.
- For existing KAKABA HTML pages, retain existing markup and functionality unless migration is explicitly requested.
