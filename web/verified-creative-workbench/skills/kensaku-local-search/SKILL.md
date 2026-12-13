---
name: kensaku-local-search
description: Guide safe installation, validation and use of Kensaku local desktop file search and optional AI-agent integration for filename, document text and image OCR search.
---
# Kensaku local search integration

Upstream project: https://github.com/yjid/kensaku

## Trigger
When the user requests Kensaku, fast local file search, document full-text search, screenshot OCR search, or AI-agent search of a local file index.

## Rules
1. Kensaku is an external desktop application, NOT an executable tool supplied by this skill. Never claim it is installed, connected, or indexing until independently checked on the user's computer.
2. Check official repository README, releases, license, supported OS, installation instructions, and any agent/MCP interface before issuing commands. Do not invent executable names, CLI flags, APIs, or performance numbers.
3. For Windows, macOS, Linux, choose the official release matching the platform and architecture. Review downloaded binary provenance and OS warnings before execution. Never bypass security controls without user understanding.
4. Ask before scanning private folders or granting agent access. Prefer local-only processing, minimal filesystem permissions, and excluded sensitive directories.
5. Validate functionality with separate tests: filename, PDF text, DOCX text, image screenshot OCR, Korean/CJK query, natural-language filters, and (only if documented) agent integration. Report pass/fail and actual test evidence.
6. Distinguish search metadata/index from source documents; do not delete or modify original files. Explain indexing time and OCR limitations.
7. If no authorized desktop connection is available, provide verified setup instructions and an integration prompt, but do not claim an installation.
8. Preserve existing plugins and skills. This skill only routes/assists external Kensaku setup; it does not embed Kensaku's binaries or provide filesystem search inside ChatGPT.

## Verification checklist
- Official release and checksum/signature if supplied
- Correct OS/CPU package
- Local indexing scope and privacy settings
- Korean filename and document search
- OCR screenshot query
- Document open action
- Agent bridge tested only if upstream officially documents one
