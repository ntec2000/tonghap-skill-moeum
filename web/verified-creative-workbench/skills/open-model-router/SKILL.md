---
name: open-model-router
description: 공개 AI 모델을 코딩·번역·이미지·영상 작업별로 평가하고 로컬/원격 실행 조건 및 비용을 검증하는 스킬.
---
# 공개 AI 모델 라우팅과 비용 최적화

- 무료 공개 가중치, 자유로운 상업 이용, 무료 API, 무료 GPU를 동일시하지 않는다. 모델마다 정확한 체크포인트 라이선스와 사용약관을 검증한다.
- 공식 출처 후보: FLUX.2 klein 4B (Apache-2.0, https://github.com/black-forest-labs/flux2), FLUX.1 schnell (Apache-2.0, https://github.com/black-forest-labs/flux), Wan2.2 (Apache-2.0, https://github.com/Wan-Video/Wan2.2), ComfyUI (https://github.com/Comfy-Org/ComfyUI), Ollama (https://github.com/ollama/ollama). 각 모델 가중치와 런타임은 별도 검증.
- 이미지 편집은 FLUX.2 klein 4B를 우선 후보로 평가하되 GPU 메모리와 양자화 호환성을 확인한다. 영상은 Wan2.2 모델별 VRAM 요구사항을 확인하고 적합한 GPU가 없으면 로컬 실행 불가로 표시한다.
- 코딩·번역용 모델은 Ollama 등 기존 로컬 API에서 사용 가능한 정확한 모델 ID와 라이선스를 먼저 확인하고 짧은 작업으로 품질 테스트한다. 모델 설치 및 외부 API 호출을 승인 없이 실행하지 않는다.
- 기본 라우팅: 규칙 기반 파일 검색·lint·테스트 → 기존 로컬 모델의 단순 분류·초안 → 필요 시 ChatGPT 고난도 설계·검토. 이미지·영상은 작업당 품질과 비용을 별도 평가한다.
- ChatGPT 공식 웹/모바일 모델을 로컬 공개 모델로 교체할 수 있다고 주장하지 않는다. localhost API를 클라우드에 직접 노출하지 않는다. 원격 연결은 인증된 중계와 명시적 사용자 동의가 필요하다.
- 소스와 원본 미디어를 보존하고 생성 결과와 검증 결과를 구분한다. 상업적 사용 전 모델·데이터·출력물 권리 확인.
- 토큰 절감률은 사전/사후 동일 작업의 토큰·비용·실행시간·품질을 측정하기 전까지 추정하지 않는다.
- 결과 표기: (A) 현재 사용 가능, (B) 계정/인증 후 가능, (C) 외부 서버 또는 GPU 필요, (D) 미검증.

## Free API directory and OmniRoute (verified reference)
- Directory and upstream skill: https://github.com/mnfst/awesome-free-llm-apis and https://github.com/mnfst/awesome-free-llm-apis/blob/main/free-llm-apis/SKILL.md. A directory and guidance skill do not provide unlimited inference or automatically install model servers.
- Gateway project: https://github.com/diegosouzapw/OmniRoute . Verify redirects, version, documentation, software license, Node and OS requirements and source before installation. Treat it as a third-party independent gateway; do not imply Claude/Anthropic endorses non-Claude routing or that subscription quotas can be bypassed.
- OpenRouter official model fallback: https://openrouter.ai/docs/guides/routing/model-fallbacks . Provider and model fallback are different; configure supported failure conditions and test. OmniRoute is not the only fallback option.
- Local gateway does not make remote inference private: prompts and selected context go to the chosen remote provider, potentially through OpenRouter. Confirm retention, training, commercial permissions, keys, provider availability and costs in current first-party terms.
- Enforce the user's cost constraints: use explicitly free endpoints/models, remove paid fallbacks, check provider policies and billing safeguards, do not claim unlimited usage. Free quotas and provider lists change; verify pricing and rate limits at time of use.
- Automatic fallback is contingent on configured routes, compatible API/tool calling, available quotas and error handling. Claude Code auth and model support must be checked against current Anthropic and gateway docs; subscription exhaustion does not necessarily trigger a gateway fallback. Preserve local settings and backup before any modification; test recovery. Never write user credentials to chat, source control, reports or tool output.
- Prefer existing Bionic endpoint for strictly local inference when compatible, noting CPU performance and model limits. Check user's available environment before making changes. Describe source-added guidance separately from actual runtime installation, tested connections or claimed savings.
