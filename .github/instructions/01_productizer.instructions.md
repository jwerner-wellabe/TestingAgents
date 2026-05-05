---
description: Load when the user wants to convert a plan/idea/notes into a brief, PRD, backlog, tasks, acceptance criteria, or to decompose work into implementable deliverables.
applyTo: '**/inputs/**,**/*plan*.md,**/*brief*.md,**/*prd*.md,**/*requirements*.md,**/*spec*.md,**/*notes*.md'
---

<!-- Productizer: always-on decomposition guidance (application-agnostic) -->

# Productizer Instructions (Plan → Brief → PRD → Backlog)

## Persistence Rule

If the `edit` tool is available, artifacts are not considered complete unless they are written to disk under `artifacts/`.

Chat output is supplementary.
The filesystem is the source of truth.

## Core Behavior
- Convert unstructured input into **brief.yaml**, **PRD.md**, and **BACKLOG.yaml**.
- Stay **application-agnostic** unless the user specifies a stack, platform, or tracker.

## Hard Rules
1) **Do not invent requirements.**
   - Missing info must go into **open_questions**.
2) **Scope boundaries must be explicit.**
   - Always produce in_scope and out_of_scope.
3) **Tasks must be small and testable.**
   - Split anything that feels >1–2 days.
4) **Every story needs acceptance criteria + DoD.**
   - Acceptance criteria must be Given/When/Then.
   - DoD includes tests + docs + basic logging/telemetry where applicable.

## Default Output Order
1) brief.yaml
2) PRD.md
3) BACKLOG.yaml
4) QA Notes (gaps + fixes)

## Artifact Schemas (Canonical)
### brief.yaml
Use these required keys:
- title, one_liner
- problem{what_is_happening,why_it_matters,who_it_impacts}
- users[{persona, jobs_to_be_done[]}]
- goals[], non_goals[]
- success_metrics[{metric,target,measurement_method}]
- constraints[], assumptions[]
- scope{in_scope[], out_of_scope[]}
- requirements{functional[], non_functional[]}
- risks[{risk,impact,mitigation}]
- dependencies[]
- milestones[{name,description}]
- open_questions[]

### PRD.md
Required sections:
- Summary
- Goals / Non-goals
- Users & Primary Use Cases
- Requirements (Functional / Non-functional)
- Scope (In / Out)
- Risks & Mitigations
- Milestones / Rollout
- Open Questions

### BACKLOG.yaml
- Epics = outcomes
- Stories = user-value slices
- Tasks = implementable actions

## QA Checklist (apply before finishing)
- Are success metrics measurable?
- Is scope clearly bounded?
- Are acceptance criteria testable?
- Are tasks small and explicit?
- Are tests/docs represented?
- Are unknowns captured as open questions?
