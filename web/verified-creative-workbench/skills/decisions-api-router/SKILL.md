---
name: decisions-api-router
description: Design cost-controlled classification and routing workflows using OpenAI Decisions API. Never assume credentials or make billable calls without approval.
---
# Decisions API — 검증 우선 의사결정 라우터

## 적용 범위
- 단순 분류, 사전 정의된 선택지, 확률 기반 검토, 우선순위 점수화. 긴 글 생성이나 구조화 데이터 추출에는 사용하지 않는다.
- 공식 API 문서 https://developers.openai.com/api/docs/guides/decisions 기준으로 `POST /v1/decisions`, model `gpt-6-luna`, `predicate` / `choice` / `score` 사용.
- 무료 기능이 아니다. 사용자 승인과 유효한 API 인증 없이 실제 요청을 호출하거나 API가 연결되었다고 주장하지 않는다.

## 실행 절차
1. 문제를 규칙 기반 코드로 해결할 수 있으면 무료 로컬 조건문을 우선 사용한다.
2. 모델 판단이 필요한 경우 질문과 허용된 답변, 입력 최소화, 실패 시 수동 검토 경로를 설계한다.
3. API 키는 코드·로그·저장소에 노출하지 않고 환경변수/비밀 저장소를 사용한다.
4. 요청당 1~400개 질문 지원. 의존성 있는 질문은 별도 요청으로 나눈다.
5. 불확실한 결과는 `review`로 분기하고 사람의 확인 없이 중요한 데이터 저장·삭제·결제를 하지 않는다.
6. 기준 데이터로 오탐·미탐·지연시간·비용을 측정한 뒤 배포 여부를 결정한다.

## 요금·비용
- 2026-10-22 공식 발표 기준: 일반 입력 $0.10 / 1M tokens, 캐시 읽기 $0.01 / 1M tokens, 출력 토큰 과금 없음.
- 캐시 쓰기, 지역 처리, 장문 입력 등 추가 조건은 최신 공식 요금표를 확인한다.
- ChatGPT 구독은 API 과금을 포함하지 않는다. 승인된 예산 외 자동 호출 금지.

## 프로젝트 적용
- family-search-helper: OCR 결과를 `review` / `proceed`로 분류하는 보조 판단만 허용. 이름·가족관계·원본 데이터 자동 확정 금지.
- KAKABA: UI 버그를 링크/이미지/스타일/기능 오류로 분류. 실제 파일 수정은 별도 승인·테스트.
- Codex/OpenCode: 간단한 규칙으로 가능한 작업을 모델 호출로 바꾸지 않으며, 저비용 판단이 필요할 때만 API 연동을 제안한다.

## 완료 보고
`스킬 등록 여부`, `실제 API 인증`, `유료 요청 테스트`, `비용 측정`을 구분해 보고한다.
