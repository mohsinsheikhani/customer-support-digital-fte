<!--
Sync Impact Report
==================
Version change: 1.0.0 → 1.1.0 (MINOR - new requirement added, constraint removed)

Modified principles: None

Added sections:
  - Development Workflow (scaffolding-openai-agents skill as pattern reference)

Removed sections:
  - CI/CD constraint removed from Technology Stack & Environment

Clarifications (v1.1.0):
  - scaffolding-openai-agents skill is a pattern reference, not a command
  - Claude uses the skill during implementation to prevent hallucination of incorrect SDK syntax

Templates requiring updates:
  - .specify/templates/plan-template.md: ✅ Compatible
  - .specify/templates/spec-template.md: ✅ Compatible
  - .specify/templates/tasks-template.md: ✅ Compatible

Follow-up TODOs: None
-->

# Customer Support Digital FTE Constitution

## Core Principles

### I. Safety First

All user inputs and agent outputs MUST pass through guardrails before processing or delivery.

- Input guardrails MUST validate for PII exposure and prompt injection attacks
- Output guardrails MUST prevent sensitive data leakage
- Human escalation path MUST always be available and clearly accessible
- No response may be delivered without passing output validation

**Rationale**: Customer support handles sensitive data; safety failures cause legal liability, reputational damage, and customer harm.

### II. Knowledge Integrity

Agents MUST NOT hallucinate. All responses MUST be grounded in the knowledge base or explicitly escalate to human support.

- Agents respond ONLY from verified knowledge base content
- When knowledge base lacks answer, agent MUST escalate (not fabricate)
- All responses SHOULD cite source when possible
- Speculative or uncertain answers are prohibited

**Rationale**: Incorrect information in customer support destroys trust and may create legal exposure.

### III. Triage-First Routing

All messages MUST flow through the triage agent before reaching specialist agents.

- Triage agent performs intent analysis on every incoming message
- No direct routing to specialists; triage is mandatory gateway
- Triage MUST log routing decisions for observability
- Misrouted messages trigger re-triage, not specialist guessing

**Rationale**: Centralized triage ensures consistent routing logic, enables monitoring, and prevents specialist agents from handling out-of-scope queries.

### IV. Single-Responsibility Agents

Each agent has exactly one clear purpose. No agent may combine responsibilities.

- FAQAgent: policies, pricing, features ONLY
- BillingAgent: payments, refunds ONLY
- TechnicalAgent: product issues ONLY
- EscalationAgent: human handoff ONLY
- New capabilities require new agents, not expanded scope

**Rationale**: Single responsibility enables independent testing, clear ownership, and prevents complexity creep.

### V. Test-First Development

TDD is mandatory. Tests MUST be written and fail before implementation begins.

- Red-Green-Refactor cycle strictly enforced
- Guardrails require adversarial test cases (injection attempts, PII leakage)
- No code merges without passing tests
- Test coverage requirements per Quality Standards section

**Rationale**: Customer support systems handle sensitive operations; untested code risks customer data and financial transactions.

### VI. Clean Code

Code MUST be readable, maintainable, and follow established principles.

- SOLID principles required for all class design
- DRY: no duplicated logic; extract shared functionality
- KISS: simplest solution that meets requirements
- Type hints required on all public APIs (Python 3.12+)
- Self-documenting code preferred; comments for non-obvious logic only

**Rationale**: Maintainable code enables rapid iteration and reduces defect rates in production.

## Technology Stack & Environment

All implementations MUST use the following stack:

| Category | Technology | Version/Notes |
|----------|------------|---------------|
| Language | Python | 3.12+ required |
| Package Manager | uv | For dependency management |
| Agent Framework | OpenAI Agents SDK | Primary agent implementation |
| Data Validation | Pydantic | v2 for all models |
| Testing | pytest | Test runner |
| Linting | ruff | Code quality |
| Type Checking | pyright | Static analysis |
| Version Control | git | All project files tracked |
| Secrets | .env files | NEVER commit secrets |

**Constraints**:
- Dependencies MUST be pinned to specific versions
- Virtual environments required for all development

## Development Workflow

### Scaffolding Skill Requirement

All code implementation MUST reference the `scaffolding-openai-agents` skill for correct patterns.

- The skill contains verified OpenAI Agents SDK code patterns and syntax
- Claude MUST use this skill when generating any agent-related code
- Using the skill prevents hallucination of incorrect API syntax
- All agent code, models, tools, and guardrails MUST follow patterns from the skill

**Usage**: Claude references the skill automatically during implementation to ensure correct OpenAI Agents SDK syntax.

**Rationale**: The OpenAI Agents SDK has specific patterns and APIs. Using the scaffolding skill as a reference ensures generated code matches actual SDK syntax, eliminating hallucination of non-existent methods or incorrect patterns.

## Quality Standards

### Coverage Requirements

| Scope | Minimum Coverage |
|-------|------------------|
| Overall codebase | 80% |
| Guardrails (input/output) | 100% |
| Security-critical code | 100% |
| Agent routing logic | 100% |

### Testing Requirements

- All guardrails MUST have adversarial test cases
- Contract tests for all agent interfaces
- Integration tests for agent-to-agent handoffs
- Unit tests for business logic

### Code Quality Gates

- All tests MUST pass before merge
- No type errors (pyright strict mode)
- No linting errors (ruff)
- Code review required for all changes

## Compliance Requirements

### Data Protection

- GDPR compliant data handling required
- CCPA compliant data handling required
- PII MUST be detected and handled per guardrail rules
- Data retention policies MUST be documented and enforced

### AI Disclosure

- AI MUST disclose it is not human when asked or when contextually appropriate
- No deceptive practices implying human interaction

### Scope Limitations

The following topics MUST escalate to human support immediately:

- Legal advice or interpretation
- Medical advice or diagnosis
- Financial advice (investment, tax, etc.)
- Any topic outside defined agent scope

**Rationale**: Professional advice requires licensed humans; AI providing such advice creates liability.

## Governance

### Amendment Process

1. Proposed amendments MUST include documented rationale
2. Changes require review and approval
3. Migration plan required for breaking changes
4. All amendments tracked in version history

### Compliance Verification

- All PRs MUST verify constitution compliance
- Constitution violations block merges
- Complexity additions MUST be justified against KISS principle
- Regular audits of agent behavior against principles

### Versioning Policy

- MAJOR: Backward-incompatible principle changes or removals
- MINOR: New principles or materially expanded guidance
- PATCH: Clarifications, typos, non-semantic refinements

### Runtime Guidance

See `CLAUDE.md` for agent-specific development guidance and workflow instructions.

**Version**: 1.1.0 | **Ratified**: 2026-01-21 | **Last Amended**: 2026-01-21
