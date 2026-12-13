---
name: application-delivery-workflow
description: Build, modify, test and package web, mobile, Windows desktop and game applications; coordinate coding, UI UX, Python and Cython skills according to available tools and platform.
---
# Application delivery across platforms

1. Inspect existing project, working tree and platform requirements; preserve user changes. Identify deliverable, target OS/device, persistence, access and real acceptance criteria. Choose an existing stack unless a change is warranted.
2. For web: verify responsive layout, behavior, accessibility, errors, security, and appropriate tests. For mobile: identify Flutter/native stack, device permissions, platform toolchains and actual install/run targets. For Windows: assess WinUI/.NET, Flutter, Tauri or existing stack; check packaging, signing, updates, file access and target Windows version. Avoid claiming an installer works without running it.
3. For games: define a minimal playable loop, input, scenes, state, assets and target FPS; use the existing engine. For Godot consult https://github.com/godotengine/godot (MIT); verify asset and export-template licenses separately. Test controls, save/load, failures, frame behavior and platform exports where available.
4. For Python inspect dependency and environment constraints, test functionality and profile real bottlenecks; route measured CPU bottlenecks to cython-performance-optimizer. Do not promise Cython speedups. Prefer reproducible builds and original-code fallback.
5. Review data boundaries, auth, secrets, dependency provenance and permission scope. Use applicable host skills and current vendor docs. Deliver source/artifact with tests actually run, platform and environment limits, and unresolved work.

Reference only: https://github.com/microsoft/WindowsAppSDK (MIT), https://github.com/godotengine/godot (MIT), https://github.com/cython/cython (verify per-component license). Listing these does not install a toolchain.
