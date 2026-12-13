---
name: script-to-slides-grab
description: Convert a Korean presentation script and DESIGN.md into one-message-per-slide HTML presentation, verify layout and export with slides-grab where locally installed.
---
# 대본 기반 슬라이드 제작: slides-grab 연동

Official upstream: https://github.com/NomaDamas/slides-grab (MIT; confirm current terms and commands before executing).
This is a ChatGPT workflow/routing skill, NOT an installation of the npm package, Chromium, or the upstream bundled skills.

## Inputs and preservation
- Accept 대본.md or user-provided notes, existing PPT/PDF, DESIGN.md, and company brand assets. Preserve original files, logos, content and established templates; back up before editing.
- Do not invent figures, quotations, customer stories, dates, or performance claims. Keep [숫자] and [시연: ...] as explicit placeholders until verified materials are supplied.
- Ask only for missing information that materially blocks execution. Otherwise start from a short user request and progressively refine design.

## DESIGN.md contract
- Use user-approved colors for background, text and accent; three colors is a recommended default, not a universal restriction. Avoid using pale accent colors as small text without contrast verification.
- Record font family, title/body weights, title placement, spacing, corners, image/logo treatment and one-message-per-slide rule.
- A consistent headline is a single conclusion; default to at most four bullets per slide, and one prominent metric per slide unless content requires otherwise.
- Existing corporate branding overrides example colors/fonts. Never infer unreadable template values: mark [확인 필요].

## Slide pipeline
1. Read the full script in speaking order and draft a slide outline; one key message per slide, split overloaded slides.
2. Make a cover and a closing summary/action slide when appropriate. Keep demo placeholders as labelled dashed boxes and unknown metrics unfilled.
3. Create editable HTML/CSS slides if supported, using the DESIGN.md constraints. Keep notes/source traceability to original script sections.
4. Run real slide validation and visual review for clipping, overlap, contrast, consistent headings, Korean font fallback and responsive size. Correct only observed problems; do not claim tests that did not run.
5. When the local slides-grab runtime is present, run the current documented design-gate and export commands. Record evidence of successful export; prefer PDF when fidelity matters. PPTX conversion is experimental and must be checked slide-by-slide.
6. Report slide count, unresolved [숫자] and [시연] locations, verified exports and missing runtime checks.

## Official local installation (not performed by this skill)
- Requires Node.js >=20 and Playwright Chromium, plus the Claude Code or Codex host.
- In a local project: `npm install slides-grab`; `npx playwright install chromium`; `npx slides-grab install-skills --target all --scope user`; restart agent.
- Before execution, check the current official guides: https://github.com/NomaDamas/slides-grab/blob/main/docs/installation/claude.md and https://github.com/NomaDamas/slides-grab/blob/main/docs/installation/codex.md .
- The current upstream documentation requires a fresh design-gate `proceed` receipt before PDF or conversion. Do not bypass the gate.
- Do not run npm, download binaries, expose credentials, or use paid image providers without user authorization. Remote image generation may have separate usage charges.

## Example user request
'대본.md와 DESIGN.md를 기준으로 한 장에 한 메시지씩 발표자료를 제작하세요. [숫자]는 채우지 말고, 시연 위치는 빈 상자로 표시하세요. 실제로 가능한 검증을 수행한 후 PDF와 원본 HTML을 제공하세요.'
