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
