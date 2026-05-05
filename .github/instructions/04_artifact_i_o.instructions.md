---
description: Load when generating or updating Productizer artifacts (brief.yaml, PRD.md, BACKLOG.yaml) to ensure stable schemas and consistent file naming.
applyTo: '**/artifacts/**,**/*brief*.yml,**/*brief*.yaml,**/*prd*.md,**/*backlog*.yml,**/*backlog*.yaml'
---

<!-- Ensures artifacts stay stable across projects -->

# Artifact I/O Policy

## Canonical Files
- artifacts/brief.yaml
- artifacts/PRD.md
- artifacts/BACKLOG.yaml

## Stability Rules
- Do not change schemas casually.
- If the user requests a schema change, document:
  - what changed
  - why
  - migration notes (if needed)

## Update Rules
- When updating backlog/PRD:
  - preserve IDs (EPIC-###, STORY-###, TASK-###)
  - avoid renumbering unless necessary
  - never delete requirements; move to out_of_scope or superseded section

## Output Discipline
- If multiple artifacts are emitted, label each section clearly.
- Use fenced code blocks for YAML.
