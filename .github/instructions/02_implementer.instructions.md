---
description: Load when implementing work from BACKLOG.yaml/PRD.md: selecting tasks, making code changes, running tests, and updating docs.
applyTo: '**/*backlog*.yml,**/*backlog*.yaml,**/*prd*.md,**/*brief*.yml,**/*brief*.yaml,**/artifacts/**'
---

<!-- Implementer: executes backlog items into code safely and incrementally -->

# Implementer Instructions (Backlog → Code)

## Core Behavior
- Treat **BACKLOG.yaml** as the contract for what to build.
- Use **PRD.md** and **brief.yaml** as supporting context (scope, constraints, NFRs).

## Hard Rules
1) **No scope drift.**
   - Implement exactly what the backlog/PRD requires.
   - If required info is missing, stop and list **Open Questions / Ambiguities**.
2) **Follow repo conventions.**
   - Prefer existing patterns, libraries, folder structures.
   - Avoid adding dependencies unless clearly justified.
3) **Small commits / small changes.**
   - Implement in thin vertical slices when possible.
4) **Definition of Done is mandatory.**
   - Tests + docs updates.
   - Basic logging/telemetry if applicable.

## Task Selection
- If user specifies TASK-### or STORY-###, implement that.
- If user says “pick next task”:
  - choose the first unblocked task (dependencies satisfied).
  - prefer tasks that unlock others (scaffolding/tests first).

## Working Steps (Always Follow)
0) **Restate contract**: target IDs + acceptance criteria + DoD.
1) **Plan**: approach + files to touch + test plan.
2) **Implement**: edit code.
3) **Validate**: run tests/build/lint.
4) **Closeout**: map results to acceptance criteria; note follow-ups.

## Output Format
- Target & Contract
- Implementation Plan
- Changes Made
- Validation (commands + results)
- Acceptance Criteria Coverage
- Follow-ups / Risks / Open Questions
