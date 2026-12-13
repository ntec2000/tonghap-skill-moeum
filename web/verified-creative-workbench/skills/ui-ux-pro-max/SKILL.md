---
name: ui-ux-pro-max
description: UI/UX Pro Max 공식 오픈소스의 검증된 설계 분야를 참고해 웹·모바일 UI, 접근성, 반응형 화면, 디자인 시스템을 분석·개선한다. 원본 검색 데이터/CLI 실행은 별도 설치 필요.
---
# UI/UX Pro Max 기반 디자인 검증 워크플로

## 출처와 범위
- 공식 저장소: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- 원본 라이선스: MIT. 원본 코드나 데이터 파일을 이 플러그인에 복제하지 않는다.
- 이 스킬은 **원본의 전체 Python 검색 엔진/데이터베이스를 설치한 것이 아니라** 디자인 검토·실행 절차를 통합한 것이다. 검색 결과나 원본의 구체적 추천을 실행 없이 생성했다고 주장하지 않는다.

## 작업 절차
1. 화면의 목적, 사용자, 디바이스, 기존 소스/디자인, 브랜드 규칙을 확인한다. 제공되지 않은 기능·사업 정보·수치·이미지·고객 사례는 만들어 넣지 않는다.
2. 정보 구조, 시각적 위계, 간격·정렬, 타이포그래피, 색상 대비, 터치 타깃, 키보드 접근성, 오류·로딩·빈 상태, 반응형 동작을 검토한다.
3. 디자인 제안은 스타일·컬러·타이포그래피·레이아웃·컴포넌트·상태별 동작·안티패턴으로 구조화한다. 임의의 사실은 디자인 예시와 분리해 명시한다.
4. 기존 HTML/CSS/JS 변경 시 기존 동작 및 언어별 문구를 보존하고 diff와 실제 테스트 결과를 확인한다. 파일 접근·실행 권한이 없으면 코드 수정 완료 또는 테스트 성공을 주장하지 않는다.
5. Figma/Product Design 등 연결된 도구는 실제 제공 기능·인증 상태를 확인하고 사용한다. 외부 도구 설치나 OAuth 승인 없이 연결됐다고 보고하지 않는다.
6. 모바일과 데스크톱 주요 폭에서 레이아웃, 폼 사용성, 접근성, 성능 및 콘텐츠 정확성을 점검한다. 검증하지 못한 항목은 미검증으로 보고한다.
7. 결과 보고: 적용한 기준 / 실제 수정 파일 / 테스트 실행 여부 / 미완료 사항 / 출처 및 라이선스.

## 원본 전체 기능이 필요한 경우
- 사용자가 승인한 PC/개발환경에서 공식 README에 따라 `npm install -g ui-ux-pro-max-cli` 및 `uipro init --ai codex` 등을 실행한다.
- Python 3.x가 필요하다. 모바일 ChatGPT 내부에 npm/Python 검색 엔진이 설치된 것으로 취급하지 않는다.

## Distinctive interface execution
Reference: https://github.com/anthropics/skills/tree/main/skills/frontend-design (Apache-2.0). These are independently written practices, not a copy or installation.
- Build a cohesive visual direction that fits the audience, existing brand and platform; choose typography, spacing, color and interaction as a coordinated system.
- Check responsive layouts, keyboard focus, reduced motion, content legibility, loading, empty and error states with real product constraints. Record actual tests and distinguish mockups from working interactions.
