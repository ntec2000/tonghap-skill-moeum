---
name: ecc-verified-development
description: ECC-inspired verification-first software workflow: plan, failing tests, implement, independent review, verify, record lessons, improve. Use for coding, debugging, security review and family-search-helper development.
---
# ECC-inspired verified development workflow

This is an independent workflow skill based on user-supplied ECC overview; it is NOT an installation or bundled copy of affaan-m/ECC, and does not install ECC hooks, agents, AgentShield or commands.

## Workflow
1. PLAN: Inspect actual repository, branch, constraints, existing tests and artifacts. Preserve source data and originals. Define acceptance criteria and minimal changes.
2. TEST FIRST: Write a reproducible failing test or documented reproduction before modifying production code where feasible. Do not claim tests were executed without execution logs.
3. IMPLEMENT: Make minimal, reversible edits. Avoid duplicate dependencies and tools. No secrets in code.
4. INDEPENDENT REVIEW: Re-read diff as if unfamiliar; inspect regression, security, performance, provenance, data loss, and false-positive risks. If independent agent unavailable, say self-review rather than claiming separate agent.
5. VERIFY: Run relevant automated tests and, where possible, real input end-to-end tests. Report exact commands, results, failed cases, environment and remaining gaps. Never claim 90% OCR accuracy without labeled benchmark and calculation.
6. REMEMBER: Record decisions, tests, known issues and reproducible lessons in repository documentation only when write access and user authorization exist. Never claim ChatGPT memory or external system changes without tool confirmation.
7. IMPROVE: Fix discovered failures and rerun tests with a bounded scope; no infinite loop or fabricated progress.

## family-search-helper specific
- On each new image/PDF upload clear previous extracted entities and force fresh OCR; never display canned sample data as OCR.
- Preserve original files, source text and prior confirmed family records; distinguish OCR candidates from verified people and relationships.
- Evaluate traditional Chinese character recognition using real images, transcription ground truth, character error rate (CER), and person/relationship precision-recall; keep ambiguous cyclical years unresolved.
- Keep web/mobile browser primary and card-list output; do not reintroduce removed controls without request.

## Korean request template
"현재 저장소를 먼저 확인하고 계획 → 실패 테스트 → 최소 수정 → 독립적 관점의 코드 검토 → 실제 테스트 → 변경 기록 → 재검증 순서로 진행하세요. 기존 원본과 데이터는 보존하고, 테스트하지 않은 기능을 성공했다고 보고하지 마세요."

## Security
- Inspect secret leaks and unsafe shell hooks before enabling any third-party extension.
- Never run remote install scripts blindly; validate upstream origin and version, license, and required permissions.

## Provenance
User-provided 'ECC 설치 방법 · 클로드 코드가 계획부터 검토까지 순서대로 일하게 하는 한국어 요청 문장' (2026-11-15). Upstream named by user: https://github.com/affaan-m/ECC . Upstream version, counts and license not independently validated here.
