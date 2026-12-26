# claude-skill-complexity

A Claude Code skill for interactive cyclomatic complexity reduction with xenon: the model analyzes the decision points of flagged functions, you decide what to simplify.

## Installation

Copy `SKILL.md` into `~/.claude/skills/complexity/`.

## Usage

Ask Claude Code to reduce complexity or fix xenon violations, or run the skill by name (`/complexity`).

## Prerequisites

The project you run it in needs a `make complexity` target (runs xenon) and a passing `make test`.
