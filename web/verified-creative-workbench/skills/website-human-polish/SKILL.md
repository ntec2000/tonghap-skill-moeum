---
name: website-human-polish
description: Apply ten conditional website design polish checks to reduce generic AI-generated appearance without damaging brand, accessibility, or existing functionality.
---
# Website human polish (10-point review)
Trigger: User asks to remove AI-looking UI patterns, polish a website, or redesign KAKABA guidance pages. This is a design QA workflow, not an installed third-party tool.

1. Inspect actual source and screenshots first. Identify target files and dependencies; never guess file names.
2. Preserve originals, business facts, copy, routes, assets, behavior, responsive states, and accessibility. Make a backup or safe branch before edits.
3. Review each proposed change as a conditional recommendation, not a universal rule:
   - Replace generic purple gradients only when off-brand; use documented brand palette.
   - Remove redundant pill/eyebrow labels above headings if they add no information.
   - Remove fabricated ratings, reviews, testimonials, logos, and unsupported metrics; preserve verified ones.
   - Evaluate editorial serif headings when appropriate, but Korean font legibility and existing brand typography take priority; don't indiscriminately shrink headings.
   - Prefer purposeful alignment and clear hierarchy; left alignment where appropriate, not for every section.
   - Refine button geometry and thin-line menus only when click targets, contrast and usability remain adequate.
   - Correct excessive English letter spacing, while respecting typographic intent.
   - Replace decorative emoji with consistent licensed line icons when appropriate; retain semantic icons and accessible labels.
   - Reduce over-rounded card corners if inconsistent with brand.
   - Use high-quality, licensed, relevant images; never invent product screenshots, artworks, or evidence.
4. Show a change plan and obtain approval before modifying real project files when the scope is uncertain.
5. Run actual responsive/browser checks when tools permit, including mobile, desktop, keyboard navigation, contrast, text clipping, image loading, links, and TTS controls where applicable. Distinguish executed tests from untested checks.
6. Report precise modified paths, before/after differences, test evidence, unresolved issues, and rollback steps. Never claim tests passed without running them.
7. Coordinate with existing design-five-workflows, frontend-design, visual-html-explainer-router, and diagram-design-router only when relevant; avoid duplicate workflows.
