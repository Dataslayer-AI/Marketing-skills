# Contributing to Dataslayer Skills

## How to add a skill

1. Create a folder under `skills/` with the skill name (e.g. `skills/ds-my-skill/`)
2. Add a `SKILL.md` file inside it following the structure below
3. Open a pull request with a short description of what the skill does

## SKILL.md structure

```markdown
---
name: skill-name
description: >
  One or two sentences explaining when this skill activates.
  Include the exact phrases a user might say.
version: 1.0.0
---

# Skill title

Role paragraph — who Claude is when using this skill.

## Step 1 — Read context
## Step 2 — Fetch data via Dataslayer MCP
## Step 3 — Analysis logic
## Step 4 — Output format

## Tone and output rules

## Related skills
```

## Rules

- Keep SKILL.md under 500 lines
- Every data fetch must go through Dataslayer MCP — never ask the user to paste data
- Output format must include specific numbers, never generic observations
- Related skills must only reference other skills in this repository
