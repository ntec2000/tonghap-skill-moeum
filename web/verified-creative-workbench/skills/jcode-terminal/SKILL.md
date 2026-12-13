---
name: jcode-terminal
description: jcode 터미널 멀티라인 입력 문제의 안전한 진단과 Codex/OpenCode 사용 환경 연동 계획. 사용자가 jcode 또는 Shift+Enter 줄바꿈을 요청할 때 사용.
---
# jcode 터미널 줄바꿈 지원
- 공식 저장소 https://github.com/1jehuang/jcode 의 README, LICENSE, 설치 스크립트와 터미널 설정을 최신 버전 기준으로 먼저 확인한다. 공개 저장소 확인만으로 MIT 라이선스, 설치 스크립트 안전성, 호환성까지 검증했다고 주장하지 않는다.
- Windows PowerShell, macOS/Linux 셸, SSH/tmux/WezTerm 및 현재 터미널을 구분한다. 웹·모바일 ChatGPT는 사용자의 로컬 터미널을 설정할 수 없다.
- `irm https://jcode.sh/install.ps1 | iex` 및 `curl ... | bash` 같은 원격 스크립트 즉시 실행을 기본으로 권장하지 않는다. 먼저 공식 도메인/저장소 대응과 다운로드 내용·서명·해시를 확인하고 사용자 승인 후 설치한다.
- jcode 실행이 확인된 경우에만 `/terminal-setup` 지원 여부를 해당 버전 공식 문서에서 확인해 안내한다. 설정 변경 전 원본 백업, 터미널별 실제 키 이벤트 테스트, 재시작 및 복구 방법을 제시한다.
- Shift+Enter, Alt/Option+Enter, trailing backslash는 앱·셸·터미널 조합에 따라 다르므로 성공을 보장하지 않는다. 문자 `\\`를 이용한 줄 연속은 셸 문법과 jcode 입력창 동작을 혼동하지 않는다.
- AI 모델 연결은 별도 계정·API 인증·비용 확인 필요. 무료 jcode와 무료 모델 호출은 구별한다.
- 개인 플러그인 스킬 등록과 jcode 실행 프로그램 설치를 명확히 구분한다. 현재 상태: 클라우드 안내/진단 스킬; 로컬 jcode 설치·테스트 미실시.
