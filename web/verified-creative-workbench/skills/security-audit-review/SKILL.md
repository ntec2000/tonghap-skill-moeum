---
name: security-audit-review
description: 웹앱·API·AI 앱의 배포 전 보안 감사를 수행하고 발견사항을 독립 검증하여 분류할 때 사용한다.
---
# 보안 감사 검증 워크플로

이 문서는 사용자가 제공한 Cloudflare security-audit 소개 자료에 기반한 **재구성 가이드**이며, Cloudflare 원본 스킬 설치 또는 동일 기능을 보장하지 않는다.
원본 참고: https://github.com/cloudflare/security-audit-skill

1. 감사 범위, 소스 접근 권한, 위협 모델을 먼저 확인한다. 비밀 키나 개인정보를 보고서에 복제하지 않는다.
2. 인증/인가 및 IDOR, 비밀정보 노출, 파일 업로드, SQL 삽입, XSS, 관리자 API, 결제 금액 서버 검증, DB RLS, 의존성, AI 프롬프트 인젝션과 사용량 제한을 점검한다.
3. 가능한 경우 발견 담당과 검증 담당을 분리한다. 독립 검증이 불가능하면 그 한계를 명시한다.
4. 각 결과를 confirmed / needs_validation / rejected로 분류하고 파일·행·재현조건·영향·완화책을 기록한다. 검증되지 않은 취약점은 confirmed로 표시하지 않는다.
5. 취약한 코드를 임의로 실행하거나 외부 서비스에 공격을 수행하지 않는다. 동적 재현은 허가된 격리 환경에서만 한다. 격리 환경이 없으면 needs_validation으로 둔다.
6. 기존 파일과 데이터를 보존하고 수정은 승인된 범위만 한다. 수정 후 회귀 테스트를 수행한다.
7. 보고서: REPORT.md(확인됨), NEEDS-VALIDATION.md(추가 검증), REJECTED.md(기각), 수정 우선순위.
8. 프로젝트의 실제 테스트 수행 여부와 미실행 항목을 구분한다. 보안 보장이나 완전무결을 주장하지 않는다.

## Evidence-led review
- For each potential finding, trace the entry point, trust boundary, authorization and data path to the affected operation; note assumptions and evidence for and against exploitability. Review changed code in context of the existing threat model.
- Where independent review is unavailable, state that explicitly rather than asserting a second reviewer. Never transmit repository content, package inventories or secrets to outside services without appropriate authorization.
