---
name: complexity
description: Interactive cyclomatic complexity reduction using xenon. Use this skill when the user wants to reduce complexity, fix xenon violations, simplify functions with high cyclomatic complexity, or mentions `make complexity`. Also applies when the user references function grades (A/B/C/D), xenon errors, or wants to clean up deeply nested or branchy code. This is a human-in-the-loop workflow — the model analyzes decision points and the human directs what to simplify.
---

# Complexity Reduction

Reduce cyclomatic complexity interactively. You analyze decision points in flagged functions, the user decides what to simplify, and you execute the changes.

The goal is removing decisions that don't need to exist — not gaming the score. Never extract functions just to lower a number, never reformat code (flip if/else, rename operators) to shave points. If every decision in a function is genuinely necessary, say so.

## Prerequisites

### make complexity (auto-injected)

A `make complexity` target must exist (runs xenon).

!`make complexity || true`

This is run so it will not fail, so you get context of the problem areas.

### make test (auto-injected)

`make test` must pass before starting — run it to confirm:

!`make test`

Note that if this fails the skill will not execute.  So if you read this, it was successful.

## Workflow

### 1. Review `make complexity`

Review the xenon output from the "make complexity (auto-injected)" section. Each ERROR line is a violation. If the output is a make error (missing target, xenon not installed) rather than xenon output, the check did not run: tell the user and stop. If xenon ran and reports no violations, tell the user and stop — there's nothing to do.

Present violations sorted by grade (D first, then C), showing file, function name, and grade.

Recommend the highest-grade (worst) function as the starting candidate. Wait for the user to confirm or pick a different one.

### 2. Analyze the chosen function

Read the function. For each decision point (`if`, `elif`, `for`, `while`, `except`, `and`, `or`), state:

- The line number
- What it decides
- Whether this decision still needs to exist — and if you can't tell, say so

Present the list as plain output. Do NOT use AskUserQuestion here — state the analysis and wait for the user to respond with direction on what to simplify.

### 3. Apply the user's feedback

The user will say what to do: dead code to remove, logic to collapse, unnecessary decisions, areas that are hard to follow. Apply their feedback as edits.

Then run `make test` to verify nothing broke, and `make complexity` to get the new score.

### 4. Present updated results

Show the new xenon output. If the function dropped a grade, note it. If violations remain, recommend the next candidate.

Use AskUserQuestion with these options (do not ask as plain text):

- "Continue with [recommended next function]"
- "Pick a different function"
- "Done for now"

### 5. Loop

Repeat from step 3 with the next function until the user says done or all violations are resolved.

## Key principles

- **The human directs simplification.** You analyze and execute — you don't decide what's unnecessary on your own.
- **Genuine complexity is OK.** If every branch serves a purpose, say so. Not everything can be simplified.
- **No score gaming.** Extracting helper functions, flipping conditionals, or renaming operators to reduce a number without reducing actual complexity is counterproductive.
- **Complexity is separate from `make check`.** Do not run `make complexity` as part of `make check`. Complexity reduction is an interactive, deliberate activity.
