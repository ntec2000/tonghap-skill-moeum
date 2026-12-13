---
name: egm-design-gate
description: Guide spec-first coding based on Google's Elephant-Goldfish Model, with explicit checks for true independent subagent review.
---
# EGM design-first workflow (guidance integration, not upstream plugin installation)

Authoritative upstream: https://github.com/google/elephant-goldfish-model (Apache-2.0). This skill is a lightweight workflow adapter; it does NOT install the original EGM runtime, bundled personas, standards, or native commands. Do not claim that `/egm-brainstorm`, `/egm-draft`, `/egm-review` work unless the official EGM plugin is separately installed and the current host exposes them.

## When to use
For complex or high-risk code changes, especially OCR identity matching, genealogy family relationships, historical date conversions, data migrations, and FamilySearch mapping. For trivial fixes, prefer small verified edits without heavy design overhead to save tokens.

## Design-first phases
1. Elephant brainstorm: read only necessary repository files, gather requirements, enumerate invariants and unknowns, do not modify code. Record design decisions and tradeoffs.
2. Elephant draft: create a self-contained Markdown design covering problem, current behavior with evidence, architecture, data models, touched paths, interface contracts, edge cases, rollout, tests, and rollback. Distinguish verified facts from assumptions.
3. Goldfish review: inspect native subagent tool availability and isolation. Only if fresh-context subagents can be spawned, give each only the design and permitted source paths; run comprehension, adversarial critique, and Go/No-Go readiness. Wait for actual tool outputs. If fresh-context isolation is unavailable, STOP and report '독립 Goldfish 리뷰 미실행'; offer a non-independent editorial checklist separately, never pass it off as EGM review.
4. Human approval: do not implement high-risk changes before user approval of reviewed spec.
5. Implement: work on a branch, back up original files/data, apply narrowly scoped changes, run relevant tests, compare outcomes with spec, report changed paths and unverified steps.

## User project safety
- family-search-helper: preserve original scans, source data, identity boundaries and family relationships; don't merge persons on uncertain OCR. Convert cyclical years to CE only with confidence levels and 'about' estimates; never invent precise years.
- KAKABA: preserve existing text, assets, and behavior unless change requested; verify links and real app screens before claiming they work.
- Cost: free-first, no automatic paid model calls, minimize repository reads and redundant agents.

## Official Codex install (requires user's Codex host and confirmation)
`codex plugin marketplace add google/elephant-goldfish-model`
`codex plugin add egm@egm`
After installation, restart session, confirm installed plugin and actual isolated review tools. Full upstream plugin requires `skills/`, `agents/`, `resources/` and docs; copying only `skills/` breaks its reviews.

References:
- https://github.com/google/elephant-goldfish-model/blob/main/docs/codex.md
- https://github.com/google/elephant-goldfish-model/blob/main/docs/harnesses.md
