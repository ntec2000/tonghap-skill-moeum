---
name: video-three-tools
description: Remotion, HyperFrames, OpenMontage 영상 제작 도구를 중복 없이 비교하고 검증된 환경에서 선택·실행하는 워크플로.
---
# 영상 제작 오픈소스 3종 선택 워크플로

## 기본 규칙
- 기존 code-driven-video-production 스킬을 재사용한다. Remotion 및 HyperFrames를 재설치했다고 주장하지 않는다.
- OpenMontage의 정확한 공식 저장소, 기능, 라이선스, 설치 방법은 검증 전까지 미확인으로 표시한다. 이름만으로 설치 명령이나 URL을 추측하지 않는다.
- 오픈소스라는 이유로 모든 기업·상업적 사용이 무료라고 단정하지 않는다. Remotion의 공식 라이선스 약관을 확인한다.
- 사용자의 기존 영상, HTML, PPT, 이미지 및 자막 원본을 보존한다. 비밀 키나 사적 영상은 승인 없이 외부 전송하지 않는다.

## 단계
1. 목표 영상, 길이, 비율, 한국어 자막, 소스 종류, PC 환경 및 라이선스 요구사항을 확인한다.
2. HTML/CSS 중심이면 HyperFrames, React 기반의 세밀한 타임라인·컴포넌트 제어가 필요하면 Remotion을 우선 검토한다.
3. OpenMontage는 공식 출처 확인 후 실제 기능에 따라 비교에 포함한다. 미확인 상태에서는 설치·실행 대상에서 제외한다.
4. Node.js, FFmpeg, 관련 런타임 설치 여부를 실제 명령으로 확인한다. 명령 실행을 하지 않았으면 미설치/미확인으로 기록한다.
5. 5초 테스트 영상을 렌더하고 한글 폰트, 오디오 동기화, 프레임 잘림, 출력 코덱을 검증한 뒤 전체 영상을 제작한다.
6. 편집 가능한 소스와 최종 MP4, 라이선스 및 실제 테스트 결과를 구분하여 전달한다.

## 예시 프롬프트
'기존 HTML을 보존하고 30초짜리 까까바 소개 영상을 만들어 주세요. HyperFrames와 Remotion 중 적합한 것을 고르고, 5초 시험 렌더 후 자막·음성·화면을 검수하세요. OpenMontage는 공식 저장소와 라이선스가 확인될 때만 사용하세요.'

## 참고 공식 출처
- Remotion: https://github.com/remotion-dev/remotion
- Remotion terms: https://www.remotion.dev/docs/terms
- HyperFrames: https://github.com/heygen-com/hyperframes
