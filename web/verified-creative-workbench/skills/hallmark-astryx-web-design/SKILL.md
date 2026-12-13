---
name: hallmark-astryx-web-design
description: Hallmark 디자인 워크플로와 Astryx React 컴포넌트를 조건부 활용하여 기존 HTML 또는 React 웹사이트를 원본 보존 방식으로 제작·검증한다.
---
# Hallmark + Astryx verified website workflow

## Source and verification
- Upstream: https://github.com/nutlope/hallmark and https://github.com/meta/astryx ; user-provided guide https://howzero.ai/g/16/ . Treat version, author, license, theme count, component count, CLI commands and React requirements as claims requiring fresh official verification before installation.
- This skill is guidance only: it does not install either upstream package on the user's computer or create a live API connection.
- Before running remote `npx` or `npm` commands inspect package provenance, dependency scripts, official docs and permissions. Never run arbitrary install scripts without explicit user approval.

## Route by project type
1. Inspect real files, package.json, source, dependencies, screenshots, and current behavior. Back up before edits. Never replace an existing working site with a newly generated one without approval.
2. For static HTML/CSS/JS pages, use Hallmark as a design ideation/audit candidate. If official repository instructions confirm, optional command `npx skills add nutlope/hallmark -g`; first assess whether global installation is appropriate. Never pretend this ChatGPT skill is the upstream Hallmark executable.
3. For React projects, consider Astryx only after verifying official docs, React version, dependencies and compatibility. Never inject React components into plain HTML pages or force a React migration.
4. If requested, offer 3 distinct brand-appropriate design directions, select with user, then implement the approved direction. Preserve existing wording, links, form behavior, business rules, images and accessibility unless specifically requested.
5. Avoid generic AI-looking design patterns without treating stylistic preferences as rigid bans. Never fabricate business numbers, testimonials, logos or user reviews.
6. Audit 360, 390, 768, 834, 1024, 1280, 1440 and 1920 CSS px widths when browser tooling is available. Check keyboard use, contrast, reduced motion, images, overflow, buttons, form actions, TTS and mobile responsiveness. Clearly mark unexecuted tests.
7. For existing projects prefer audit-only first; separate redesign from functionality changes. Report exact files changed, tests run, regressions, and rollback steps.

## KAKABA project guardrails
- Preserve the user's existing HTML/CSS/JavaScript structure and page behavior unless explicitly changed.
- Verify consumer, affiliate store and freelancer roles against the user's approved policy; do not invent financial or reward guarantees.
- Prefer a minimal diff, working interactive ad previews, correct Korean copy and mobile layout.

## Source reference commands (not automatically executed)
- Hallmark: `npx skills add nutlope/hallmark -g` (verify before running).
- Astryx: inspect https://github.com/meta/astryx for current installation instructions and package compatibility.
