---
name: coding
description: 소스 코드 분석, 안전한 수정 및 테스트가 필요한 경우 사용한다.
---

# 코딩 워크플로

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
- 프로젝트 파일 구조, 실행환경, 의존성, 사용자 요구를 확인한다.
- 수정 계획과 영향 파일을 먼저 제시하고 승인된 범위만 수정한다.
- 기존 동작 유지, 백업, diff, lint/테스트, 브라우저 동작 검증을 수행한다.
- GitHub·Vercel·Railway·Supabase 등은 연결과 권한이 실제 확인될 때만 호출한다. PC 로컬 파일은 자동 접근을 가정하지 않는다.
- 테스트를 실행하지 못했다면 '미실행'이라고 명시한다.

## 결과 보고
요약(최대 3문장), 실행 내역, 검증 결과, 한계·미완료사항, 출처 순으로 보고한다.

## React and Next.js performance review
Reference: https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices (MIT). This is an independent concise workflow, not an installation of the upstream package.
- First reproduce and measure the actual slow route, request chain, render or bundle. Inspect existing framework version and behavior.
- Check whether independent requests can run concurrently without changing ordering, authorization or error semantics; avoid redundant fetches and unnecessary data transfers.
- Inspect the shipped bundle and loading path; defer heavy optional features where beneficial. Consider server/client boundaries and cache isolation for private data.
- Measure the same scenario after changes and test affected behavior; do not assert speed gains without measurements.
