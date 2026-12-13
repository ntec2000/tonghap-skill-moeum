---
name: craft-anything-workflow
description: Craft Anything를 이용해 허가된 웹사이트·앱·게임의 시각적 재구현을 계획하고, 설치 및 검증을 안내할 때 사용한다.
---
# Craft Anything 안전한 재구현 워크플로

## 적용 범위
- Craft Anything은 별도 데스크톱 애플리케이션이다. 이 스킬은 앱 자체를 설치하거나 실행하지 않으며, 앱의 기능이 통합 플러그인에 내장되었다고 주장하지 않는다.
- 공식 저장소: https://github.com/storytold/craft-anything . 설치 전 최신 릴리스, 운영체제, 라이선스, Claude Code 의존성, 보안 경고를 확인한다.
- 사용자가 제공한 2026-11-06 자료에서는 v0.3.0 Early Alpha 및 Windows x64 MSI / macOS universal DMG를 설명한다. 최신 상태로 단정하지 않는다.

## 실행 절차
1. 대상 사이트·게임과 재구현 권한, 목표 기능, 플랫폼을 확인한다.
2. 기존 소스·데이터·브랜드 자산을 백업하고 무관한 파일은 수정하지 않는다.
3. 권한이 확인되지 않은 타사 대상은 Clean room 방식으로 공개 화면의 레이아웃·색·간격 등만 참고한다. 원본 코드·이미지·로고·문구의 무단 복사 금지.
4. DRM, 로그인, 접근 통제, 안티치트 우회 금지. Deep 모드로 원본 파일을 읽기 전에 명시적 권한을 확인한다.
5. 시안 → 사용자 확인 → 최소 범위 구현 → 실제 실행 테스트 → 화면 비교 → 보안 점검 순으로 진행한다.
6. 명령 실행·설치·파일 변경에 추가 권한이 필요하면 사전 승인을 요청한다.
7. 원본과의 유사도 수치는 측정 방법과 결과가 있을 때만 제시한다. README 예시의 96%·91%·93%를 실제 성능으로 일반화하지 않는다.

## 요청 예시
- Recreate this website
- Make the header blue
- Add a contact form
- A snake game in Rust
- Recreate this game's gameplay in Rust
- Make it faster

## 결과 보고
실제로 확인한 설치·실행·테스트 결과와 미실행 항목을 구분한다. 권한·저작권·보안 위험과 남은 검증을 기록한다.
