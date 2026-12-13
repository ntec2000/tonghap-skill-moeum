---
name: translation
description: 영한 번역, 교회 문서 및 출처 대조가 필요한 경우 사용한다.
---

# 번역 워크플로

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
- 문단·제목·표·주석의 1:1 누락 없는 번역을 우선한다. 원문에 없는 내용을 보충하지 않는다.
- 교회·경전 인용은 임의 번역하지 않고 공식 한국어 판본을 직접 확인한 뒤 사용한다. 확인 불가 시 미확인 표시.
- 인명은 한국어 이름에 조사를 붙이고 영어 이름을 괄호에 병기한다. 자연스럽고 격식 있는 '습니다'체를 쓴다.
- 사용자 지정 용어 및 표제·주석·성구 표기 규칙을 우선하며, 확인할 수 없는 기존 규칙은 요청한다.
- 번역 완료 후 원문과 문단별 대조 및 누락 검사 결과를 제시한다.

## 결과 보고
요약(최대 3문장), 실행 내역, 검증 결과, 한계·미완료사항, 출처 순으로 보고한다.

## Software localization checks
Reference: https://github.com/chrisye96/localize-skill . Its redistribution license was not established here; no upstream text or scripts are included.
- When translating software rather than prose, preserve keys, placeholders, format specifiers, links, markup and interpolation syntax exactly. Keep a project glossary and retain existing behavior.
- Check plural and locale rules, right-to-left layout where relevant, and clipping or truncation in actual screens. Compare source and target keys and report missing, extra or untranslated strings. Use available project tests and do not claim scripts or checks ran when unavailable.
