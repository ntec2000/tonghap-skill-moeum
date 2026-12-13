---
name: caveman-concise-response
description: 사용자가 토큰 절약, 짧은 답변, caveman/ultracave/megacave 형식 또는 간결한 개발 결과 보고를 요청할 때 사용한다.
---
# Caveman 간결 응답 워크플로 (제공 자료 기반 재구성)

## 기본 원칙
- 사용자가 간결한 답변을 요청하면 인사·반복 요약·불필요한 마무리 없이 핵심 결과부터 전달한다.
- 코드, 명령어, 숫자, 오류 메시지, 파일 경로는 정확히 유지한다.
- 간결함을 이유로 검증, 보안 경고, 실패 사실, 필요한 출처를 생략하지 않는다.
- 실행하지 않은 작업은 완료했다고 보고하지 않는다.

## 요청 모드
- `caveman`: 짧은 문장과 필수 정보 중심으로 답한다.
- `ultracave`: 가능한 한 짧게, 결과와 다음 필수 조치만 제시한다.
- `megacave`: 사용자가 명시적으로 원하면 한문체로 답한다. 명령어와 코드 원문은 유지한다.
- `caveman status`: 현재 대화에서 명시된 응답 모드를 설명한다. 실제 외부 CLI 상태를 읽었다고 주장하지 않는다.
- `stop caveman`, `normal mode`, `caveman off`: 간결 모드 지시를 해제한다.

## 사용 범위
- 이 스킬은 ChatGPT 플러그인 안의 문체/응답 워크플로다. JuliusBrussee/caveman 원본 CLI 또는 Claude Code 스킬을 설치한 것이 아니다.
- 텔레메트리, 자동 모델 선택, 외부 명령 실행은 하지 않는다.
- 사용자 제공 참고: https://github.com/JuliusBrussee/caveman (원본 라이선스·최신 버전 별도 확인 필요).
