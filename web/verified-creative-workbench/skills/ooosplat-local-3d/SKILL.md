---
name: ooosplat-local-3d
description: Verify hardware and guide local video-to-3D Gaussian Splatting with OOOSplat, preserving originals.
---
# OOOSplat local 3D workflow

Official source: https://github.com/ooolabdev/ooosplat (Apache-2.0). Verify releases and README at time of use.

1. Distinguish skill guidance from installing the desktop application. Do not claim software installation or GPU compatibility without testing.
2. Verify OS, CPU, RAM, GPU model, VRAM, graphics backend and free disk. Windows 11 x64 supported; Apple Silicon macOS and Ubuntu 24.04 x86_64 alpha. Official Windows CUDA COLMAP acceleration requires NVIDIA Compute Capability >= 7.5 and driver >= 580; fallback CPU for COLMAP does NOT guarantee Brush training succeeds.
3. Keep original video/images and projects intact. Avoid cloud uploads unless explicitly authorized. Review executable downloads and releases.
4. Record camera path and scene coverage. Prefer well-lit footage with overlapping views and little motion blur or moving subjects; results depend on source.
5. In app select video MP4/MOV or JPG/PNG sequence, project folder and quality preset. Process FFmpeg extraction -> COLMAP registration -> Brush training -> PLY. Monitor errors, VRAM, disk and runtime.
6. Preview and edit via crop/delete/transform; verify reconstructed geometry and artifacts; do not overwrite originals.
7. Export PLY/SPZ/SOG, offline single-file HTML or portrait/landscape MP4 as supported by installed version; validate exported files locally. HTML may still require a compatible browser/GPU.
8. Report version, actual compatibility tests, processing times, file sizes, quality issues and any missing prerequisites. Never invent benchmarks.

User environment: Ryzen 5 3600, RAM 32 GB, GeForce GT 1030. GT 1030 is below the published COLMAP CUDA compute capability threshold; check Brush backend and VRAM separately before recommending installation.
