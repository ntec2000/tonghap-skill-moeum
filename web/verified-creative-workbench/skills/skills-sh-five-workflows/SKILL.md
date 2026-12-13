---
name: skills-sh-five-workflows
description: "Use when finding/installing skills or applying find-skills, grill-me, grill-with-docs, hyperframes-cli, or agent-browser workflows from skills.sh."
---

# skills.sh 다섯 도구 선택 및 연결

독립 작성한 통합 안내 스킬이다. 원본 다섯 스킬이나 실행 바이너리를 포함하지 않는다. 실제 설치·도구 실행·검증 결과와 안내만 추가한 상태를 구분한다. 기존 사용자 지시와 호스트의 도구/브라우저 정책을 우선한다.
공식 확인 출처:
- https://skills.sh/vercel-labs/skills/find-skills
- https://skills.sh/mattpocock/skills/grill-me
- https://skills.sh/mattpocock/skills/grill-with-docs
- https://skills.sh/heygen-com/hyperframes/hyperframes-cli
- https://skills.sh/vercel-labs/agent-browser/agent-browser

## 선택
- find-skills: 먼저 이미 설치된 스킬을 확인하여 중복을 피한다. 부족한 기능만 공식 배포처/원본 저장소에서 검색한다. 인기 순위는 품질 보증이 아니다.
- grill-me: 사용자가 기획을 검토하거나 질문으로 구체화해 달라고 할 때 사용한다. 기존 코드/자료로 답할 수 있는 항목은 먼저 읽고 핵심 미결정사항만 질문한다. 무한 인터뷰나 불필요한 승인 절차를 만들지 않는다.
- grill-with-docs: 위 방식에 용어 정의·결정 이유·미해결 항목을 기록한다. 기존 CONTEXT.md/ADR을 먼저 읽고 필요한 부분만 갱신한다. 사용자 원본·데이터를 보존한다. 독립 문서는 호스트의 지속 저장 규칙에 따른다.
- hyperframes-cli: 코드 기반 영상 제작·검증·렌더링 요청에 연결한다. 원본 스킬/실행환경이 없으면 먼저 설치 가능성과 요구조건을 확인한다. 전용 영상 스킬을 함께 적용하고, 실제 MP4 생성 전에는 완성이라고 하지 않는다.
- agent-browser: 웹 UI를 직접 조작·검증할 때 사용한다. 호스트에서 지원하는 전용 연결 도구와 브라우저 스킬을 먼저 사용한다. 이 스킬만으로 브라우저 권한이 생기지 않는다. 공개 정보 검색은 검색 도구를 사용한다.

## 원본 설치
사용자 PC에 접근할 수 없으면 아래 명령을 안내하고 PC에 설치 완료했다고 하지 않는다.
터미널에서 Node/npm 사용 가능 여부와 기존 설치를 먼저 확인한다. 명령은 각각 대상 스킬을 선택하는 형식이다. 실제 CLI 옵션은 npx skills --help로 확인한다.
```bash
npx skills add https://github.com/vercel-labs/skills --skill find-skills
npx skills add https://github.com/mattpocock/skills --skill grill-me
npx skills add https://github.com/heygen-com/hyperframes --skill hyperframes-cli
npx skills add https://github.com/vercel-labs/agent-browser --skill agent-browser
npx skills add https://github.com/mattpocock/skills --skill grill-with-docs
```
배포처의 현재 SKILL.md와 의존 파일·라이선스를 읽고 실행코드/네트워크/자격증명 접근을 검토한다. 원본 문구를 재배포할 때 저작권 고지를 보존한다.
grill-me는 grilling, grill-with-docs는 grilling 및 domain-modeling을 호출하는 stub인 것이 확인되었다. 설치기가 의존성을 함께 설치했는지 확인하고 없으면 같은 원본 저장소의 해당 스킬도 설치한다. 호출 대상이 없는데 정상 동작한다고 주장하지 않는다.
hyperframes-cli의 현재 안내는 Node.js 22+와 FFmpeg를 요구한다. 정확한 명령/요금은 실행 시 공식 README와 --help를 재확인한다. 클라우드 렌더링·유료 미디어 생성은 별도 서비스일 수 있다.
agent-browser는 스킬과 별도로 CLI/브라우저가 필요하다. 공식 안내의 npm i -g agent-browser 및 agent-browser install을 실행 전 기존 환경과 범위를 확인한다. 실행 지침은 agent-browser skills get core로 설치 버전에 맞게 읽는다.
스킬 자체의 공개 배포와 LLM 사용료·API·클라우드 요금은 구분한다. 게시물의 특정 날짜 순위·설치 수·모두 무료라는 문구를 검증 없이 재사용하지 않는다.

## 검증 및 보고
설치된 스킬 목록/파일과 의존 스킬을 확인한다. 런타임 명령은 --help/doctor 등 공식 확인법으로 검증한다.
영상은 검사 명령을 실행하고 대표 프레임·재생시간·해상도·오디오를 실제 결과로 검증한다.
브라우저는 현재 화면 snapshot에서 관찰한 요소만 조작하고 이동/DOM 변경 뒤 다시 확인한다. 결제·메시지 발송 등은 사용자 요청 범위를 준수한다.
최종 보고는 추가된 기능, 실제 실행 여부, 미설치 의존성, 비용·권한 한계를 짧게 구분한다.
