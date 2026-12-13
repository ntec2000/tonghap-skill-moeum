---
name: design-three-skills-router
description: Selectively apply Taste, Impeccable, and Emil Kowalski motion design principles while verifying source, installation, screenshots and token cost.
---
# Three design tools: selection and verification

Upstreams to verify before install:
- Taste: https://github.com/Leonxlnx/taste-skill
- Impeccable: https://github.com/pbakaus/impeccable
- Emil Kowalski skills: https://github.com/emilkowalski/skills

This file is an integration guide, NOT the upstream implementation, and does not install local CLI packages. Check README, license, dependency versions, maintenance and security before running third-party commands.

## Routing
1. Taste for a new design direction or substantial redesign, only if user accepts higher runtime/token cost. Define visual direction before coding, inspect responsive widths after. Do not claim browser validation without actual browser results.
2. Impeccable for critique and polish of existing pages: hierarchy, generic cards, contrast, spacing, typography, consistency, accessibility and responsiveness. Compare with existing website-human-polish, egm-design-gate and ui-ux-pro-max to avoid duplicate analysis.
3. Emil Kowalski for purposeful motion: timing, easing, enter/exit transitions, perceived responsiveness and reduced-motion preferences. Keep animations subtle, performance-conscious and accessible.

## Local installation reference (not executed)
- Taste: `npx skills add https://github.com/Leonxlnx/taste-skill --skill design-taste-frontend`
- Impeccable: `npx impeccable install`, then `/impeccable init` in each Claude Code project when supported.
- Emil Kowalski: `npx skills@latest add emilkowalski/skills`
Verify current upstream installation syntax, Node version, browsers and required permissions before use. Avoid global installs when project-scoped options exist.

## Verification-first safeguards
- Preserve existing HTML, CSS, JavaScript, images and data; make a backup or branch and review diff.
- For KAKABA, retain confirmed business copy and translations, don't invent discounts, commission rates or revenue. Check mobile views and language-specific app mockups.
- For genealogy app, do not modify OCR or family relationship data as part of visual polish.
- Never repeat unverified popularity counts, token savings or timing claims as facts.
- Report actual installed tools, changed files, screenshots and browser/test results separately from recommendations.
