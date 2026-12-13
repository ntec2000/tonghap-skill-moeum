---
name: claude-skills-plugin-mcp-router
description: Select and verify document skills, Claude Code plugins, and MCP app connectors for a concrete user task without claiming unavailable installation or access.
---
# Claude skills, plugins and MCP: task-based routing

Skill = workflow instructions, plugin = packaged capability, MCP = protocol for accessing authorized tools/data. Availability in ChatGPT is not proof of installation in Claude Code, and Claude Code installation is not proof of access in ChatGPT.

## Document workflow
- PDF, Word, Excel, PowerPoint: use the appropriate available native document/spreadsheet/presentation/PDF skill and installed tools. Inspect source files before generating. Verify final artifact, formulas, layout and downloadability.
- Skill Creator: only if authoring or modifying a skill. Do not assume the user has enabled Claude Code execution or the same features in Claude web.
- File creation and code execution depend on runtime, account, permissions and actual tools.

## Code and design workflow
- Context7: fetch up-to-date library documentation if connected; do not invent APIs.
- Playwright: run website E2E tests only in a reachable browser/runtime; report actual results, not hypothetical passes.
- Code Review: review focused diffs and risks; do not conflate review with tests.
- Security Guidance: protect secrets, scan changes where authorized, avoid untrusted commands.
- Frontend Design: review responsive layout, accessible colors, usability, consistency, and actual screenshots when available.

## MCP connector workflow
- GitHub: repository issues, diffs and branches only with granted permissions.
- Filesystem: local file access only where a runtime grants it; never claim ChatGPT cloud can see user's PC.
- Notion/Slack: read or modify only after explicit connection, scope and access are verified.
- PostgreSQL: read-only by default; require approval for migrations/writes, use safe queries and do not reveal credentials.
- Prefer installed connectors over asking for screenshots or exporting data when accessible.
- Before using a connector verify provider, authorization, scope, freshness, side effects, and cost.
- Do not install every tool automatically. Pick the smallest toolset for the task and reuse existing skills.

## Output
For each task: goal, selected skill/plugin/MCP, actual connection state, steps performed, verified evidence, missing permissions/dependencies, and recommended next step. Preserve originals and do not fabricate outcomes.
