---
name: agent-skills-compatibility
description: Validate Agent Skills SKILL.md format and plan safe, non-destructive installation across Codex, Claude Code, Gemini CLI and other agents.
---
# Agent Skills compatibility and safe installation

1. Verify skill provenance, license, version, and whether the requested target supports Agent Skills; do not equate ChatGPT plugin installation with installation on a local CLI.
2. Require a skill folder containing SKILL.md with YAML frontmatter including nonempty name and description. Check syntax and path collisions before changes.
3. Check agent-specific paths against current official documentation. Common conventions include `.agents/skills` for several agents and `.claude/skills` for Claude Code; never assume every agent uses identical discovery paths.
4. Preserve existing skills and original files. Back up before overwrite; add only missing files. Ask before executing downloaded scripts or modifying global configuration.
5. Verify files and discovery by the target runtime; if runtime is inaccessible, label verification as file-only and installation as unconfirmed.
6. Avoid installing entire repositories when only a focused skill is needed; avoid duplicate skills and needless token usage.

Source: user-supplied devdesign.kr shorts59 skill-format article (2026-11-07); https://agentskills.io/specification
