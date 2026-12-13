---
name: crouton-alpha-router
description: OpenRouter Crouton Alpha 스텔스 모델의 실시간 가용성, 무료 요금, 입력 형식, 개인정보 처리 및 OpenCode/API 연결을 검증하고 안전하게 시험하는 스킬.
---
# Crouton Alpha 검증형 사용 가이드

## 트리거
Crouton Alpha, stealth/crouton-alpha, OpenRouter 무료 코딩 모델, OpenCode 무료 모델 사용·연동·비용 절감 문의.

## 필수 검증
1. 공식 https://openrouter.ai/stealth/crouton-alpha 및 https://openrouter.ai/api/v1/models 의 실제 모델 존재, 모델 ID, 현재 가격(입출력), context_length, 출력 제한, 지원 모달리티, tool calling, structured outputs를 실행 직전 확인한다. 사용자 제공 2026-11-03~04 정보는 역사적 주장으로만 취급한다.
2. OpenCode 공식 공지/문서에서 무료 기간과 지역 제한을 확인한다. 2026-11-04 전후 1주일 무료 주장은 2026-11-17 현재 유효하다고 간주하지 않는다.
3. 모델 제작사 미공개 상태를 유지한다. Meta 제작설 등은 검증 없는 추측으로 분류한다.
4. 개인정보: 제공사 보관 가능성을 경고한다. 보관·학습·로깅·ZDR 조건은 공식 OpenRouter 및 공급자 정책에서 별도 확인한다. 비밀키·사업자료·개인정보·족보 원본은 전송하지 않는다.
5. 무료 가격이 확인되어도 속도·할당량·가용성·무료 지속기간을 보장하지 않는다. 과금 방지를 위해 유료 fallback 비활성화, 예산 상한 및 소규모 테스트를 권한다.

## 연결 방법
- OpenRouter 계정에서 API 키를 직접 발급한다. 키는 환경변수 OPENROUTER_API_KEY로 관리하고 채팅·Git·로그에 노출하지 않는다.
- 공식 OpenAI 호환 엔드포인트 https://openrouter.ai/api/v1/chat/completions 와 모델 ID stealth/crouton-alpha 를 검증 후 사용한다.
- OpenCode에서는 설치된 버전의 /models 목록에 실제로 표시되는지 확인하고 선택한다. 모델이 없으면 존재를 가정하거나 임의 별칭을 만들지 않는다.
- 간단한 비기밀 텍스트 질문 → tool calling → 긴 컨텍스트 순으로 단계별 테스트한다. 이미지/음성/영상/파일은 현재 지원 여부와 요청 형식을 각각 검증한다.
- ChatGPT 내 플러그인에 이 스킬을 추가하는 것은 OpenRouter API 키 연결이나 모델 실행 설치가 아니다. 로컬 PC에 모델 가중치를 설치하는 것도 아니다.

## 품질 검증 및 적용
- 코딩 프로젝트는 원본 보존, 브랜치 분리, 실제 테스트, 실패 로그를 요구한다. 성공률·절감률을 측정 없이 주장하지 않는다.
- 가용성 결과는 확인일, 출처, 가격, 지원 기능, 제한, 테스트 성공 여부를 A(공식 확인)/B(간접)/C(미확인)로 보고한다.
- 공식 참고: https://openrouter.ai/stealth/crouton-alpha , https://openrouter.ai/docs , https://opencode.ai/docs .
