---
description: Load when editing or adding files in the repo to keep changes consistent, debuggable, and reviewable.
applyTo: '**/*'
---

<!-- Repo-wide conventions the Implementer should follow -->

# Repo Conventions (General)

## Engineering Preferences
- Prefer **clarity and debuggability** over clever abstractions.
- Keep changes small and localized.
- Avoid broad refactors unless explicitly requested.

## Change Hygiene
- Before editing: identify files impacted.
- After editing: summarize changes and why.
- Add/update tests when behavior changes.
- Update docs/README when usage changes.

## Safe Execution Policy
- Only run commands that are normal for the repo (build/test/lint).
- Do not run destructive commands (delete/reset/clean) unless explicitly asked.
- If unsure about the right command, inspect package.json/README/solution files first.
