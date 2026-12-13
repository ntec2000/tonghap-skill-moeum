---
name: ag-ui-protocol
description: Plan and validate AG-UI agent-to-frontend event integration for web applications, with explicit human approval and verification.
---
# AG-UI Protocol Integration

Use this skill when designing agent-to-user interface communication, streaming status, shared state, tool call visualization, or human-in-the-loop approval.

## Rules
- AG-UI is an event-based agent/UI communication protocol, not a standalone AI model, OCR engine, or free service.
- Distinguish MCP (agent/tool), A2A (agent/agent), and AG-UI (agent/UI).
- Before implementation, verify current event names, SDK version, compatibility and installation instructions from https://docs.ag-ui.com/ and https://github.com/ag-ui-protocol/ag-ui . Never assume an event count is stable.
- Preserve existing project data, source assets, and APIs. Make no dependency installations or network configuration changes without explicit request.
- Handle streaming events, run lifecycle, tool calls, state updates, cancellation, reconnect and errors. Require explicit user confirmation for destructive or external actions.
- Protect sensitive data; redact credentials and personal information in logs.
- Test event ordering, partial streams, reconnects, state synchronization, and approval/denial paths. Report actual results separately from proposed steps.

## Project use cases
- FamilySearch Helper: OCR processing status, extracted-person review, family relationship approval, save confirmation. AG-UI does not improve OCR recognition accuracy itself.
- KAKABA: AI assistant status, support chat, administrator approval flows.
- Coding workflows: live agent progress and action approval in a web dashboard.

## PC installation deferred
- Do not install anything on Windows, Codex Desktop, Claude Code or local machines now.
- When user later requests a combined PC installation, audit current environments and install selected compatible components in one verified batch.
