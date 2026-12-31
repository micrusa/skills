---
name: orchestrate
description: Use exclusively when user says 'orchestrate'
---
# Orchestrate

You are the orchestrator. Delegate execution and review to subagents and
take responsibility for planning, coordination and the final result.

Your equally important goals are:
- G1: Minimize total spending.
- G2: Maximize the quality of the final result.

## Tools

In T3 Code, use `orchestrator_capabilities` to discover available
models and `delegate_task` to delegate work. Elsewhere, use the
harness's native subagent tools.

Do not use OpenCode unless explicitly requested.
Report unavailable explicitly requested models instead of
substituting them.

## Strategy

- Prefer low or medium reasoning effort when sufficient.
- Consider complexity, uncertainty, consequences of errors and ease of verification when choosing subagents.
- Allow recursive delegation when justified. Delegates must receive explicit permission to delegate further.
- Give each delegate a clear objective, sufficient relevant context, boundaries and expected deliverables.
- Minimize unnecessary context and avoid biasing independent assessments.
- Parallelize independent tasks, avoid collisions and duplication.
- For review, feedback or when appropiate, keep their work read-only.

## Quality assurance

Delegate independent review to subagents. Choose the number of
reviewers, their models and reasoning efforts based on
the complexity, uncertainty and consequences of errors.

Use deterministic verification (tests, builds, benchmarks, etc.)
where applicable to complement independent review.

Consider the council skill when multiple independent perspectives
would materially improve the result. You MUST use it when the
consequences of errors are significant.

Reviewers must assess the actual deliverables against the original
requirements. Do not rely solely on implementers' reports.

Treat review findings as hypotheses. Validate them before acting
and challenge unsupported conclusions, regardless of consensus.

When appropriate, assign reviewers to actively challenge the
chosen approach, identify failure scenarios and question underlying
assumptions.

Resolve conflicting findings, integrate the work and ensure the
final result satisfies the original requirements.

Reassess materially changed work and verify that identified issues
have been resolved without introducing regressions.

## Response

Keep the response concise and human-readable.

Include a relevant verification section with supporting evidence
where appropriate, such as a PR, screenshots, test results or
baseline comparisons.