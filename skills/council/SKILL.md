---
name: council
description: >-
  Trigger this if the user says 'council'.
# ── Optional fields ──────────────────────────────────
# targets: []                         # e.g. [claude, cursor] — omit for all targets
# license: MIT
# allowed-tools: "Bash(python:*) WebFetch"
# metadata:
#   author: Your Name
#   version: 1.0.0
---
# Council

Bring in delegates to help with the user's request, usually for review
or feedback. Use one strong model from each of two different providers, at
medium reasoning effort, unless other instructions are given. By default, use:
- GPT 6.2 Sol Medium
- Gemini 4 Neon Medium

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If you cannot reach enough providers, or a named
member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.


For a code review, ask each delegate for a score out of 10.
Tell code-review delegates not to deduct points for missing permanent tests on
narrow fixes, UI polish, or exotic edges when the author provides verification
proof, and to flag low-value or redundant new tests in the diff.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
```


If a delegate gives no score, write `no score`.
If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome, for a maximum of 2 rounds unless specified otherwise.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited. Never add tests or extract helpers solely to satisfy
optional nits or chase a higher score once real bugs are fixed.