---
id: 001
title: Initial Constitution Ratification
stage: constitution
date: 2026-01-21
surface: agent
model: claude-opus-4-5-20251101
feature: none
branch: main
user: mohsin
command: /sp.constitution
labels: ["constitution", "governance", "initial-setup"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
  - null
---

## Prompt

# Customer Support Digital FTE Constitution

## Project Principles and Standards

- Safety first: all user inputs and agent outputs pass through guardrails
- Human escalation path must always be available
- Agents must never hallucinate; only respond from knowledge base or escalate
- Triage-first routing: all messages go through triage before specialists
- Single-responsibility agents: each agent has one clear purpose
- Write tests first (TDD approach), especially for guardrails
- Use Python 3.12+ with type hints everywhere
- Keep code clean and easy to read
- Document important decisions with ADRs
- Follow essential OOP principles: SOLID, DRY, KISS

## Technical Stack

- Python 3.12+ with uv package manager
- OpenAI Agents SDK for agent implementation
- Pydantic v2 for all data models and validation
- pytest for testing
- ruff for linting and formatting
- pyright for type checking
- Keep all project files in git
- Use .env for secrets (never commit secrets)

## Quality Requirements

- All tests must pass before merge
- At least 80% code coverage
- 100% coverage for guardrails and security-critical code
- All guardrails must have adversarial test cases
- Type hints on all public APIs

## Compliance Requirements

- GDPR/CCPA compliant data handling
- AI must disclose it is not human
- No legal, medical, or financial advice (escalate to human)

## Governance

- Constitution violations block merges
- Amendments require documented rationale

## Response snapshot

Created v1.0.0 of the Customer Support Digital FTE Constitution with:

**6 Core Principles:**
1. Safety First - mandatory guardrails for all I/O
2. Knowledge Integrity - no hallucination, knowledge-base grounded
3. Triage-First Routing - centralized message routing
4. Single-Responsibility Agents - one purpose per agent
5. Test-First Development - TDD mandatory
6. Clean Code - SOLID, DRY, KISS principles

**Additional Sections:**
- Technology Stack (Python 3.12+, uv, OpenAI Agents SDK, Pydantic v2, pytest, ruff, pyright)
- Quality Standards (80% coverage, 100% for guardrails)
- Compliance Requirements (GDPR/CCPA, AI disclosure, scope limitations)
- Governance (amendment process, versioning policy)

## Outcome

- Impact: Initial constitution ratified at v1.0.0, establishing project governance
- Tests: N/A - documentation artifact
- Files: 1 file created (.specify/memory/constitution.md)
- Next prompts: /sp.specify to create feature specification
- Reflection: User provided comprehensive requirements; mapped to 6 principles with clear rationale

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): N/A
