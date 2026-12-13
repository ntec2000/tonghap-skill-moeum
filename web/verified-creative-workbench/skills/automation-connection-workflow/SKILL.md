---
name: automation-connection-workflow
description: Design and implement authorized task automation, API and model connections, secure token handling, workflow coordination and provider fallback for apps, web or desktop projects.
---
# Automation, integrations and safe credential handling

1. Determine the concrete trigger, inputs, expected result, target service, authorization, execution environment, cost, data retention and failure behavior. Reuse an available connector or scheduler; a skill is not an active automation.
2. Prefer narrowly scoped credentials via the host's supported secret store or environment. Never request keys in chat, echo them in logs, hard-code, commit, or include them in reports. Verify provider, endpoint and permission before connecting; avoid exposing local services publicly. Check actual authentication and a minimal non-destructive operation before claiming a working integration.
3. Set idempotency, retry/backoff, failure handling, visibility and recovery appropriate to the task; test using safe sample data and control external side effects. Obtain required consent for messages, charges, data transfers and consequential operations. Do not schedule or deploy merely because a workflow is designed.
4. Divide independent work only when user and host permit; define inputs, outputs and ownership, avoid conflicting edits and merge evidence. Otherwise do it sequentially. Never claim dispatch without execution.
5. When choosing open models or fallback services, verify model and weight licenses separately from runtime license, privacy, hardware, price, quotas and provider terms. Test the precise configured endpoint and error cases. Do not imply a local model is connected to a ChatGPT subscription or that quota rules can be bypassed.
6. Report what is registered, what is actually connected and tested, and any missing authorization or runtime. Measure token usage and quality on comparable tasks before asserting savings.

References: https://github.com/ollama/ollama (runtime MIT; models have separate terms); https://github.com/huggingface/skills (Apache-2.0 repository; check each model); https://github.com/obra/superpowers (MIT). Links are references; no package, model, key, scheduled job or service is installed by this skill.
