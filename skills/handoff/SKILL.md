---
name: handoff
description: Trigger when the user says 'handoff' or explicitly requests continuing the current work in a fresh thread
---
# Handoff

Transfer the current task to a fresh T3 Code thread with a compact,
self-contained summary of everything needed to continue.

## Prepare

Inspect the current workspace and relevant state. Identify what
has been completed, what remains, and which decisions must survive
the context reset.

Preserve the user's original objective, subsequent corrections,
preferences, constraints and explicit authorizations.

If the user provides additional instructions alongside the handoff,
incorporate them into the new task.

## Transfer

Use t3_thread_launch to create a new top-level thread in the same
project, inheriting the current model and settings unless the user
specifies otherwise.

Preserve the current checkout. If working in a worktree, bind the
new thread to that existing worktree. Ensure uncommitted changes
remain accessible.

Give the thread a descriptive title reflecting the remaining work.

Use the following structure for its initial message, omitting
irrelevant sections.

### Objective
The user's desired outcome and acceptance criteria.

### Decisions and constraints
Important decisions, their rationale, rejected approaches, user
preferences and compatibility requirements.

### Current state
Completed work, relevant repositories, branches, commits, PRs,
uncommitted changes and running operations.

### Relevant files
Key file paths and their responsibilities. Include line references
when helpful.

### Verification
Checks already performed, their results, outstanding failures and
anything still unverified.

### Remaining work
Concrete next steps in dependency order, including known blockers
and unresolved questions.

### Continuation instructions
Continue autonomously from the current state. Verify assumptions
against the workspace. Avoid repeating completed investigations,
reviews or checks unless their inputs have changed or their
results are unreliable.

### Source
Include the original thread's T3 link for reference. Consult it
only if essential information is missing.

## Efficiency

- Be concise, expand only when necessary.
- Summarize findings instead of copying conversations.
- Reference files instead of embedding their contents.
- Include failed approaches that would otherwise be repeated.
- Preserve important user corrections verbatim when useful.
- Exclude secrets, verbose logs, redundant background and
  intermediate reasoning.
- Never invent requirements or expand existing permissions.

## Finish

Confirm the new thread launched successfully and return its link.

Stop working on the transferred task in the original thread to
avoid concurrent edits. Leave the original thread available for
reference.

Do not create another handoff automatically.