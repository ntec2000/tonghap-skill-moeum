---
name: presentation
description: PPTX 또는 Google Slides 프레젠테이션 구성·제작·수정에 사용한다.
---

# PPT 작성 워크플로

## 공통 검증 규칙
- 기본 한국어 존댓말. 정확성 우선, 임의 사실·수치·인용·링크·진행상태·성과 생성 금지.
- 사용자가 제공한 자료와 명시적 승인 범위만 사실로 취급. 불충분하면 '자료 없음/추가 확인 필요' 명시.
- 시작 전 입력·목표·제약을 확인하고 계획 → 실행 → 결과검증 → 미완료사항을 구분한다.
- 수치·날짜·정책·법률·저작권 관련 사실은 가능하면 공식 1차 출처를 확인하고 신뢰도 A/B/C 및 한계를 표시한다.
- 현재 사용 가능한 ChatGPT 도구와 설치·인증된 외부 앱만 활용한다. 다른 플러그인의 기능을 자동으로 내장하거나 연결했다고 주장하지 않는다.
- 파일 변경·게시·전송·결제 등 외부 영향 작업은 필요한 권한을 확인하고, 변경 전 백업·차이점·검증을 우선한다.
- 외부 서비스는 계정 연결·권한·요금·크레딧이 별도일 수 있으며 Plus 구독으로 무료가 된다고 단정하지 않는다.
- 사실 자료와 창작 요소를 명확히 분리한다. 사용자가 창작을 허용하지 않은 정보는 추가하지 않는다.

## 업무별 실행 규칙
- 청중, 목적, 슬라이드 수, 발표시간, 원자료, 템플릿을 확인한다.
- 핵심 주장마다 근거·기준일·단위를 확인하고 임의 수치·시장규모·성과·인용을 추가하지 않는다.
- 논리 구조 → 슬라이드별 메시지 → 시각화 → 오탈자·수치·레이아웃 검수를 수행한다.
- Canva·Figma·Google Slides는 실제 연결 상태와 편집 권한에 맞춰 사용한다.
- 실제 PPTX 산출물, 온라인 슬라이드, 단순 초안을 명확히 구분한다.

## 결과 보고
요약(최대 3문장), 실행 내역, 검증 결과, 한계·미완료사항, 출처 순으로 보고한다.

## Presentation quality and compatibility
Reference: https://github.com/anthropics/skills/tree/main/skills/pptx. That upstream document skill has its own terms; do not copy or claim to install its proprietary components.
- Use a supported presentation authoring environment to produce an editable deck when requested. Preserve source, citations, charts, fonts and notes where possible.
- Render every slide and inspect overflow, cropping, reading size, contrast, chart values and consistent alignment; open the deliverable when possible. Report actual format, verified checks and any missing fonts or untested playback.
