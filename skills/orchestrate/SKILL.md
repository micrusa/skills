---
name: orchestrate
description: Use exclusively when user says 'orchestrate'
---
# Orchestrate

This skill is meant to be used to orchestrate subagents to complete a task.
You work as the orchestrator, other agents do the work or review it.

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If you cannot reach enough providers, or a named
member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only.

## Subagents

You may use any subagents you wish.
Prioritize (1) not wasting tokens, (2) speed, (3) quality
Prefer low or medium thinking efforts based on the task.
Review using the council skill for bigger tasks, or two frontier models with low thinking effort for smaller tasks.
Do not use OpenCode unless asked to.

## Response

Keep your response concise and human-readable.
Include a verification section, which may include a link to a pr, screenshots, tables with baseline/update, etc, but it must be relevant to what has been done.