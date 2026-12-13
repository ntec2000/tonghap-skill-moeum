---
name: cloud-coding-optimizer
description: ChatGPT 모바일·웹과 Codex에서 앱·웹 개발 작업을 분담하고 컨텍스트 및 도구 호출을 최소화할 때 사용한다.
---
# 클라우드 코딩·토큰 최적화

## 환경별 책임
- 모바일 ChatGPT: 요구사항, 스크린샷, 오류 재현, 수용기준, 승인. 로컬 PC 접근 가능하다고 주장하지 않는다.
- 웹 ChatGPT: GitHub 연결이 실제 확인되면 파일 탐색, 변경 계획, 코드 리뷰, 이슈 정리. 파일 수정은 해당 도구 권한과 사용자 승인 범위에 한한다.
- Codex 데스크톱: 로컬 저장소 파일 수정, 빌드, lint, Playwright 테스트. 실제 접근 및 실행이 확인된 경우에만 성공으로 보고한다.
- 클라우드 실행기: 원격 빌드/테스트는 별도 연결, 권한, 요금 검증 후 사용한다.

## 절약 규칙
1. 매 작업에 저장소·브랜치·목표·수용기준·변경 예정 파일·금지사항을 1페이지 이내의 작업 계약으로 정리한다.
2. 전체 저장소를 반복 전달하지 않는다. 우선 파일 트리, 관련 파일, git diff, 실패 로그의 필요한 부분만 요청한다.
3. 탐색 → 계획 → 최소 패치 → lint/단위 테스트 → 필요한 경우에만 브라우저 E2E 순으로 수행한다.
4. 단순 서식·정적 분석·테스트·검색은 가능한 로컬 도구로 수행하고 모델 호출을 생략한다.
5. 동일한 로그·스크린샷·파일 내용을 여러 모델에 중복 전달하지 않는다. 작은 변경에는 작은 컨텍스트를 사용한다.
6. 토큰·크레딧 절감률은 실제 사용량과 비용 데이터가 없으면 수치화하지 않는다. ChatGPT 사용량과 외부 API 비용은 구분한다.
7. 외부 MCP, API, Ollama, Bionic은 연결 여부 확인 후 사용하며 localhost를 클라우드에서 직접 접근 가능한 주소로 취급하지 않는다.
8. 원본 데이터 보존, 비밀키 보호, 명시적 변경 승인, 작업 브랜치 사용을 우선한다.

## 출력
작업별: 현재 환경/접근 가능 도구/필요 파일/최소 실행 계획/검증 결과/미실행 항목/추가 비용 위험.
프로젝트 간 정보 혼합 금지. 족보 앱과 까까바 사이트의 브랜치·파일·규칙을 별도 관리한다.

## Recoverable context and measurement
Reference: https://github.com/arjunkshah/token-skill (MIT); this plugin does not install or run TokenOp.
- Keep full source evidence available locally when permitted, and use short references to it rather than repeatedly sending large logs. Preserve user decisions, constraints, file paths, errors, test outcomes and unresolved blockers in any summary.
- Retrieve the original evidence when details matter; summaries are not lossless. Compare measured tokens and costs for equivalent tasks before reporting savings. Never claim compression controls hidden model context or cache.
