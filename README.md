# 통합스킬모음

개인 스킬을 모아 보관하는 공개 저장소입니다.

- `web/`: 확인된 개인 플러그인 두 개의 스킬과 설정 백업입니다.
- `pc-agents-1.zip`, `pc-agents-2.zip`, `pc-codex-and-plugins.zip`: PC에서 2026-12-14에 찾은 스킬 지침 파일 7,215개를 원래 폴더 구조로 보관합니다. 플러그인 캐시에는 이전 버전과 중복이 포함될 수 있습니다.
- PC 압축 파일에는 `SKILL.md` 지침만 들어 있습니다. 별도의 스크립트, 참고자료, 이미지, 실행 환경과 계정 연결은 포함되지 않으므로 모든 스킬이 압축 해제만으로 동작하는 것은 아닙니다.

## Codex 보조 파일

`codex.zip.part001`부터 `part004`까지 모두 내려받아 순서대로 이어 붙이면 `codex.zip`이 됩니다. 압축 파일 SHA-256: `4b6e566547f494ed4b8a5950a11840544a04db76c6b82bbd10e666abf6e4370b`. Windows 명령 프롬프트에서 같은 폴더에 내려받은 후 `copy /b codex.zip.part001+codex.zip.part002+codex.zip.part003+codex.zip.part004 codex.zip`을 실행하세요. 복원 전 파일과 라이선스를 확인하세요.

일부 캐시·가상환경과 자격증명으로 탐지된 항목은 보조 파일 압축에서 제외했습니다. 다른 PC 스킬의 보조 파일은 아직 등록되지 않았습니다.

## English — Integrated Skill Collection

This public repository contains a collection of personal AI skill backups.

- `web/` contains the skills and configuration of two personal plugins.
- `pc-agents-1.zip`, `pc-agents-2.zip`, and `pc-codex-and-plugins.zip` contain 7,215 skill instruction files found on the PC on December 14, 2026, preserving their directory structure. The plugin cache may include duplicates and older versions.
- These three archives contain `SKILL.md` instructions only. Other scripts, references, images, runtime dependencies, and account connections are not included, so extracting them alone may not make every skill operational.

### Codex supporting files

Download `codex.zip.part001` through `codex.zip.part004` and join them in order to recreate `codex.zip`. In Windows Command Prompt, run this in the folder containing the downloaded files:

```cmd
copy /b codex.zip.part001+codex.zip.part002+codex.zip.part003+codex.zip.part004 codex.zip
```

Expected SHA-256: `4b6e566547f494ed4b8a5950a11840544a04db76c6b82bbd10e666abf6e4370b`. Review files and licenses before restoring them. Some caches, virtual environments, and items detected as possible credentials were excluded from the supporting-files archive. Supporting files for other PC skills have not yet been uploaded.

## 스킬 종류 / Skill categories

아래는 보관된 스킬의 대표 분야와 예시입니다. 하나의 스킬이 여러 분야에 속할 수 있으며, 예시는 전체 목록이 아닙니다.

The table summarizes representative categories and examples from the collection. Categories can overlap; the examples are not an exhaustive list.

| 분야 / Category | 하는 일 / What it does | 스킬 예시 / Examples |
| --- | --- | --- |
| 디자인·UI/UX / Design & UI/UX | 화면 디자인, 반응형 구성과 접근성 검토 / Design interfaces and review responsiveness and accessibility | `frontend-design`, `ui-ux-pro-max` |
| 웹·앱·데스크톱 / Web, mobile & desktop | 웹사이트와 애플리케이션의 개발·수정·검증 / Build, modify and verify websites and applications | `application-delivery-workflow`, `coding` |
| Python·Cython / Python & performance | Python 개발과 실제 병목의 성능 측정·개선 / Develop Python and optimize measured bottlenecks | `modern-python`, `cython-performance-optimizer` |
| 게임 / Game development | 2D·3D 게임의 구조와 제작 작업 / Plan and develop 2D and 3D games | `2d-games`, `3d-games` |
| 번역·한국어 / Translation & Korean | 번역, 용어 일관성, 한국어 문장 다듬기 / Translate, maintain terminology and edit Korean prose | `translation`, `humanize-korean-editor` |
| 발표자료 / Presentations | 발표 흐름과 슬라이드 제작·검수 / Plan, create and review presentations | `presentation`, `github-ppt-toolkit` |
| 이미지·영상 / Images & video | 이미지 및 영상 제작 워크플로 / Support image and video production workflows | `image`, `video` |
| 보안 / Security | 보안 위험 검토와 발견 사항 검증 / Review security risks and validate findings | `security-audit-review`, `api-security-testing` |
| 검색·검증 / Search & verification | 스킬과 자료 검색, 출처 확인 / Find skills and verify information and sources | `find-skills-verified`, `hallucination-verification` |
| 토큰·성능 최적화 / Token & performance optimization | 필요한 맥락을 선별하고 비용·성능을 측정 / Select relevant context and measure costs and performance | `cloud-coding-optimizer`, `cython-performance-optimizer` |
| 공개 AI 모델·자동화 / Open models & automation | 공개 모델 활용과 서비스 연결·업무 자동화 설계 / Select open models and design integrations and automation | `open-model-router`, `automation-connection-workflow` |
| 스킬 통합 관리 / Skill coordination | 요청에 맞는 사용 가능한 스킬을 선택하고 함께 적용 / Select and coordinate available skills for a task | `unified-skill-orchestrator` |

스킬은 작업 지침입니다. 특정 프로그램 설치, AI 모델 실행, 계정 연결 또는 자동화가 완료됐다는 뜻은 아닙니다. 외부 자료의 라이선스와 사용 권한을 확인하세요.

Skills are instructions, not proof that software, AI models, accounts, or automation are installed or connected. Check licenses and permissions for third-party material.
