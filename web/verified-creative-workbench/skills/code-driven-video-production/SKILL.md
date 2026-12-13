---
name: code-driven-video-production
description: Select and use code-first video engines (Manim, HyperFrames, Remotion, Motion Canvas, Revideo) with license checks, reproducible renders and visual QA.
---
# 코드 기반 영상 제작 검증 스킬

## 도구 선택
- Manim (https://github.com/ManimCommunity/manim): Python 기반 수학·교육용 애니메이션. 3Blue1Brown의 원래 Manim 프로젝트와 커뮤니티 에디션을 혼동하지 않는다.
- HyperFrames (https://github.com/heygen-com/hyperframes): HTML/CSS 장면을 MP4로 렌더링. 공식 문서에서 Apache-2.0 확인. HTML/JS 기존 자산 활용에 유리하다.
- Remotion (https://github.com/remotion-dev/remotion): React 컴포넌트 기반. 라이선스는 https://www.remotion.dev/docs/terms 를 매번 확인. 개인·3명 이하 영리 조직 등 무료 조건과 4명 이상 관련 주체의 유료 라이선스 요건을 검토한다. 협업 주체와 프로젝트 소유권도 고려한다.
- Motion Canvas (https://github.com/motion-canvas/motion-canvas): TypeScript 애니메이션 및 편집기. 공식 저장소의 지원 기능과 라이선스 확인.
- Revideo (https://github.com/redotvideo/revideo): 프로그래밍 방식 영상 제작 및 자동 렌더링. 공식 저장소의 현행 유지보수·라이선스 확인.
- GitHub 스타 수는 변동하며 선택 기준으로 사용하지 않는다. 도구별 성능·가격·지원 플랫폼을 임의 단정하지 않는다.

## 절차
1. 영상의 목적, 대상, 길이, 가로/세로 비율, 자막, 언어, 브랜드 자료, 음성·음악 권리를 확인한다.
2. 기존 영상·PPT·HTML 자산과 실행 환경(Python, Node.js, FFmpeg, GPU, 저장공간)을 조사한다. 원본을 백업한다.
3. 무료·상업 사용·클라우드·폰트·음원·영상 소재 라이선스 및 개인정보를 확인한다. 유료 라이선스가 필요하면 사전 승인 없이 진행하지 않는다.
4. 제작 도구를 하나 우선 선택하고 이유를 명시한다. HTML 소개·앱 안내는 HyperFrames, React 재사용은 Remotion, 수학 애니메이션은 Manim을 우선 검토하되 실제 요구에 따른다.
5. 5~10초 테스트 장면을 먼저 만들고 렌더 성공, 한글 폰트, 화면 잘림, 음성 싱크를 확인한다.
6. 코드와 자산을 분리해 버전 관리한다. 영상 길이, 프레임률, 해상도, 오디오 샘플레이트를 명시한다.
7. MP4를 생성하고 시작·중간·끝 프레임을 검사한다. 음성, 자막, 오탈자, 저작권, 브랜드 정책을 확인한다.
8. 소스·실행 방법·라이선스 확인·테스트 결과·미완료 항목을 보고한다. 실제 렌더하지 않았으면 완료했다고 말하지 않는다.

## 사용자 프로젝트
- 까까바 서비스 안내: 기존 HTML·앱 화면을 활용할 수 있는 HyperFrames 우선 검토. 수익 보장·임의 통계·허위 후기 생성 금지.
- 갤러리/미술품 영상: 실제 작품 이미지의 출처·권리·진위 표시를 확인하고 AI 재현물을 원본 기록처럼 표현하지 않는다.
- 토큰/크레딧 절약: 중복 렌더와 다중 에이전트 병렬 실행을 최소화한다.

## 호출 예시
'기존 자료를 보존하고 30초짜리 한국어 앱 소개 영상을 코드로 제작해 주세요. 무료·상업 라이선스를 먼저 확인하고, 5초 테스트 후 최종 MP4와 편집 가능한 소스를 제공하세요.'
