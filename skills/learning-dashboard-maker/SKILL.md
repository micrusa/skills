---
name: learning-dashboard
description: Use this skill when asked to create or generate a learning dashboard
---
# Learning Dashboard

Build a working study experience that takes the learner from their current knowledge to a task they can perform independently. The learner should be able to start immediately, follow one clear path, inspect a difficult step in place, practice it, and resume later.

## Define the destination

Infer the learner’s goal, prior knowledge, preferred language, time budget, and source constraints from the request and available materials. Ask only when the missing information would materially change the result. Otherwise make a reasonable assumption and disclose it briefly.

Express success as an observable task. Examples include solving an unfamiliar problem by hand, implementing an algorithm, interpreting a figure, or explaining why a paper’s main claim follows from its evidence. Use that task to select content, practice, and the final check.

If the learner knows the foundations but lacks fluency, start with a problem. Keep refreshers available beside the relevant step. If they learned the subject in another language, introduce unfamiliar terminology alongside its familiar equivalent when useful.

## Choose the scope

### Full course or exam preparation

- Inventory the supplied slides, notes, exercises, syllabus, and past exams. Inspect diagrams and equations visually when text extraction loses symbols or layout.
- Map each learning objective to its source, lesson, worked example, and independent practice. Use the map to find omissions, merge repeated material, and order prerequisites.
- Preserve the course’s notation, conventions, and expected methods. Explain differences if sources disagree. Link to the relevant page or section from each lesson.
- Include mixed practice where learners must choose a method without a chapter title giving it away. Label generated questions as original practice. Base exam weighting on available evidence and state any coverage gaps.

### Specific topic

- Bound the topic with one concrete question or capability.
- Introduce the smallest set of prerequisites needed to begin, giving enough background. Offer short expandable reminders at first use.
- Include practical examples. Prefer experimentation.

## Teach in layers

Keep the main path short enough to follow without losing the question. Use the following elements where they help.

1. **Orient.** State what the learner will do and why the method applies.
2. **Demonstrate.** Give the inputs, the decision to make, and one complete worked example. Explain why each important step is valid.
3. **Explore.** Let the learner predict a change, manipulate the example, and compare the result with their prediction.
4. **Practice.** Give a self-contained problem with optional help and a worked solution.
5. **Transfer.** Change the context, remove the method label, or ask the learner to diagnose a mistake. Offer a clear next action.

Write one conceptual move per paragraph. Put the operation beside the prose. Keep intermediate algebra, proofs, long tables, code traces, and background in collapsed panels with specific labels such as “Show the row operations” or “Why does this assumption matter?” Keep the essential reasoning visible.

## Make the visuals teach

Review every lesson and problem for a useful visual. Choose the simplest representation that answers a specific question. A labeled static diagram is appropriate when nothing meaningful varies.

Use the same inputs, notation, units, and conventions as the nearby example. Label any deliberate change. Compute visuals and readouts from shared data. Label axes and provide a textual interpretation. Support keyboard use, small screens, and cues beyond color. Keep answer-revealing diagrams inside the solution.

## Design practice for independent use

- Every exercise must survive being copied into a mixed quiz by itself. Include all inputs, definitions, constraints, initial conditions, units, scoring rules, and necessary figures. Replace “use the matrix above” with the actual matrix.
- Match the activity to the target skill. Use calculations for procedural fluency, implementation for coding, prediction for intuition, and critique for evidence evaluation. Include fresh problems beyond the worked example.
- Let the learner attempt first. Offer a hint when useful, then **Show solution** on demand. Explain method selection, intermediate steps, final answer, and a way to check it. Address a likely wrong turn when it helps.
- Accept equivalent valid answers and sensible numerical tolerances. For open-ended work, provide a rubric or self-check. Keep revealed solutions distinct from demonstrated mastery.
- When coding matters, provide editable examples, starter code, meaningful tests, and an explained reference implementation. Keep the learner’s attempt separate. Offer in-browser execution when feasible and label any runtime limitations.

## Build the experience

Use the existing project stack where practical. In a new project, favor a lightweight app that runs locally. Separate lesson content from rendering and use stable identifiers for progress.

Open directly into learning or resume the last activity. Give larger courses a collapsible outline, progress, search, and bookmarks. Use a simpler layout for a short topic. Keep one primary next action and put theory, practice, and optional labs within the same lesson. Preserve the learner’s place when opening help.

Use readable line lengths, clear hierarchy, consistent notation, and accessible math rendering. Avoid duplicated equations on copy. Save progress and drafts locally by default. Keep supplied documents private unless publishing is authorized.

## Verify and deliver

- Check source coverage and references. Independently recompute worked examples, scores, dimensions, and numerical results. Check units, signs, edge cases, and assumptions.
- Read each exercise in isolation. Confirm its solution follows from the prompt, its diagram matches the numbers, and no answer leaks before reveal.
- Run the build and available tests. Exercise real controls in a browser at desktop and phone widths. Test first and last steps, extreme parameter values, independent controls in mixed sets, solution toggles, keyboard access, and persistence after reload. Run included code and reference tests where supported.
- Deliver the working dashboard with a direct local link or concise launch instructions, the best starting point, and any material assumptions, omissions, or unverified behavior. Report only checks actually performed.
