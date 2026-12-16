---
name: file-pr
description: File pull request. Use when the user asks to file, open, or create a PR.
---
# File Pr

Follow repository's commit name conventions. Prefer a
concise, human-readable title that explains why the change matters.

Open the description with a simple explanation of the issue/problem,
then briefly explain what's changed (the solution).
The text should be concise and human-readable.

Include a brief Verification section stating how you proved the change (repro
command output, temporary test run before cleanup, scenario run, or
before/after captures). When no permanent test cleared the repo's bar, write
`Tests kept: none` and show the proof instead.

## Pull request artifacts (GitHub only)

When it helps reviewers understand, verify, or evaluate the change, publish pull request artifacts.
Summarize verification in the description and put any detailed evidence in artifacts.

Choose artifacts appropriate to the change. For example:
- UI changes: before/after screenshots, interaction recordings, responsive
  layouts, and relevant loading, empty, or error states.
- Bug fixes: reproduction steps, failing output before the fix, passing
  output afterward, and regression verification.
- Performance changes: reproducible benchmarks, before/after measurements,
  charts, and methodology.
- Backend/API changes: representative requests and responses, integration
  scenarios, and observable behavior changes.
- Architecture or complex changes: diagrams, data flows, sequence diagrams,
  and explanations of important design decisions.
- Data changes: representative transformations, migration verification,
  and integrity checks.

### Publication

After creating the PR, publish artifacts using the official
github/gh-pr-artifact CLI extension.

```bash
gh pr-artifact publish "$PR_URL" \
  --name verification \
  --body-file report.md \
  --commit "$VERIFIED_SHA"
```

For screenshots or videos, reference them in the Markdown document
and provide each file using --attach.

```bash
gh pr-artifact publish "$PR_URL" \
  --name ui-walkthrough \
  --body-file walkthrough.md \
  --attach ./before.png \
  --attach ./after.png \
  --commit "$VERIFIED_SHA"
```

For rendered HTML reports:

```bash
gh pr-artifact publish "$PR_URL" report.html \
  --commit "$VERIFIED_SHA"
```

### Quality requirements

- Explain what was verified, how to reproduce it, and what remains untested.
- Do not be verbose. Concise & understandable artifacts.
- Associate artifacts with the commit that was verified.
- Use descriptive artifact names. Republish under the same name
  when updating evidence.
- Keep reports and captures outside the committed changes.
- Remove credentials, secrets, personal information, and sensitive data.
- Confirm successful publication and reference the artifacts in the
  PR's Verification section.
- Avoid redundant artifacts that merely repeat the PR description or CI.