---
id: 002
title: Amend Constitution Scaffolding Requirement
stage: constitution
date: 2026-01-21
surface: agent
model: claude-opus-4-5-20251101
feature: none
branch: feature/add-constitution
user: mohsin
command: /sp.constitution
labels: ["constitution", "amendment", "scaffolding", "workflow"]
links:
  spec: null
  ticket: null
  adr: null
  pr: https://github.com/mohsinsheikhani/customer-support-digital-fte/pull/1
files:
  - .specify/memory/constitution.md
tests:
  - null
---

## Prompt

remove ci/cd, and include to ensure all code must happen using "scaffolding-openai-agents" skill

## Response snapshot

Amended constitution from v1.0.0 to v1.1.0:

**Changes Made:**

1. **Removed**: CI/CD constraint from Technology Stack & Environment
   - Was: "CI/CD MUST run full test suite before merge"
   - Now: Removed entirely

2. **Added**: New "Development Workflow" section with Scaffolding Requirement
   - All code generation MUST use `scaffolding-openai-agents` skill
   - No manual code scaffolding permitted
   - Modifications to generated code permitted only after initial scaffolding
   - Invocation: `/scaffolding-openai-agents`

**Version Bump Rationale**: MINOR (1.0.0 → 1.1.0) because:
- New guidance section added (Development Workflow)
- Existing constraint removed (CI/CD)
- No backward-incompatible principle changes

## Outcome

- Impact: Constitution amended to enforce scaffolding skill usage, CI/CD constraint removed
- Tests: N/A - documentation artifact
- Files: 1 file modified (.specify/memory/constitution.md)
- Next prompts: Commit amendment, then /sp.specify for feature specification
- Reflection: Clear user intent; straightforward amendment with MINOR version bump

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
