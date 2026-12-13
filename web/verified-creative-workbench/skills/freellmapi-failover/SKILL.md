---
name: freellmapi-failover
description: FreeLLMAPI 무료 API 모델 자동 장애 전환, Claude Code/Codex CLI 연결, 맥락 인계 및 비용·보안 검증 안내. 설치 여부를 검증하며 기존 설정과 원본을 보존한다.
---
# FreeLLMAPI 모델 장애 전환 — 검증 우선

## 범위
- 공식 저장소: https://github.com/tashfeenahmed/freellmapi
- 문서: https://github.com/tashfeenahmed/freellmapi/tree/main/docs
- 이 스킬은 연결·설정·검증 절차를 안내한다. 설치 자체, 로컬 PC 접속, API 키 생성, ChatGPT 모델 교체를 수행했다고 주장하지 않는다.
- 시작 전 운영체제, 도구(Claude Code / Codex CLI / Codex Desktop), 설치 상태, 현재 설정 백업, API 키 보유 여부를 확인한다. 키 값을 대화에 요청하거나 출력하지 않는다.

## 권장 Windows 절차
1. 공식 GitHub Releases 또는 README에 명시된 Microsoft Store 앱의 서명과 최신 배포를 검증한다. 무검토 원격 install.sh 실행 금지.
2. 데스크톱 앱을 설치한 뒤 트레이 메뉴에서 대시보드를 열어 실제 로컬 포트 확인. Docker 설치의 기본 포트 3001과 데스크톱 앱의 포트는 다를 수 있다.
3. Keys에 사용자가 직접 발급한 무료 제공처 키를 등록한다. 무료 조건, 지역 제한, 상업 이용 허용, 과금 가능성을 공식 약관에서 확인한다.
4. 기존 Claude Code/Codex CLI 설정을 백업한다. `npx freellmapi setup-claude --url http://localhost:3001 --api-key <unified-key> --dry-run` 같은 예시는 서버가 3001에서 실제 실행 중일 때만 적용. 실제 적용 전 현재 공식 CLI 도움말로 옵션 재확인. 키를 명령 기록에 남기지 않는 `npx freellmapi launch` 등도 검토.
5. Claude Code Anthropic 형식과 Codex CLI OpenAI `/v1` 및 Responses API 호환성을 각각 테스트한다. Codex Desktop의 임의 base URL 지원을 추정하지 않는다.
6. 맥락 인계는 공식 문서에서 환경 변수와 재시작 방법을 확인한 후 선택적으로 활성화한다. 인계는 이 게이트웨이를 통과한 내용에 한하며 완전한 세션 복구를 보장하지 않는다.
7. 제공처 1개 정상 호출 → 제한 응답 모의/재현 → 다른 제공처로 failover → 도구 호출/파일 편집/테스트 성공 여부를 검증한다. 요청별 실제 제공처, 지연시간, 실패율, 토큰을 기록한다.

## 안전 장치
- 무료 API는 무제한이 아니며 자동 전환도 가용 모델·키·한도·API 호환성이 있어야 작동한다.
- 원격 제공처로 소스 코드·프롬프트가 전송될 수 있으므로 비밀키·개인정보·고객 데이터는 제거하고 제공처 정책을 검토한다.
- 무료 티어는 실험·개발용으로 취급하고 서비스 운영의 SLA로 가정하지 않는다.
- 기존 Bionic localhost:1235/v1은 별도 로컬 엔드포인트다. 직접 합치기 전 모델/호환성 확인. ChatGPT 웹/모바일 기본 모델을 FreeLLMAPI로 바꾸지 않는다.
- 실제 PC 설치 및 연결 검증이 없는 경우 결과는 '스킬 추가 완료 / 런타임 미설치·미검증'으로 명시한다.
