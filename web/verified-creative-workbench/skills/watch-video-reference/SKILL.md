---
name: watch-video-reference
description: Verify and route Watch (bradautomates/claude-video) video analysis in Claude Code or Codex without pretending local dependencies are installed.
---
# Watch video analysis: verified integration guide

Upstream: https://github.com/bradautomates/claude-video
This is a routing/reference skill, NOT the upstream Watch implementation or a local installation. Watch requires its own bundled scripts and host runtime. Never claim a video was watched unless actual frames or transcripts were obtained.

## Installation routes
- Claude Code terminal session: `/plugin marketplace add bradautomates/claude-video` then `/plugin install watch@claude-video`; restart session; `/watch:watch`.
- Codex: ask `$skill-installer` to install from `https://github.com/bradautomates/claude-video/tree/main/skills/watch`, then restart. Do not mistake ChatGPT plugin registration for a local Codex install.
- Claude Chat/Cowork are not supported as full Watch runtimes.
- Windows local engine: Python 3.10+, FFmpeg and ffprobe, current yt-dlp, and Deno/EJS for YouTube. Commands: `winget install --id Gyan.FFmpeg --exact`; `winget install --id yt-dlp.yt-dlp --exact`; `winget install --id DenoLand.Deno --exact`. Verify versions and active PATH, restart terminal and agent.
- On first run use Watch's bundled `setup.py --json` to check dependencies. No tool is considered installed merely because instructions exist.
- Gemini engine can handle some YouTube URLs without local media tooling but requires an API key and applicable quota; local video may be uploaded to Google. Use local engine for private material if feasible and approved.
- Captions first. WhisperX is optional and requires extra runtime, RAM, disk and models; cloud transcription may incur charges. No provider keys in prompts, logs, repositories or reports.

## Verification and privacy
Preserve original video, use timestamped frames/transcript evidence, label gaps and missing captions, never invent speech or visuals. Request permission before transmitting private videos to cloud services. Respect access rights and source restrictions.
For KAKABA training videos, only state features confirmed by current product source. For genealogy videos, preserve originals and never infer names from unrelated frames.
Output: installation status, runtime, source video, engine, captions/transcript availability, timestamped observations, uncertainties, cost/privacy implications.
