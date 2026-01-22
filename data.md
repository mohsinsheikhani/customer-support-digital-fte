Capstone: Building a Customer Support Digital FTE

  Overview

  A production-ready customer support system using OpenAI Agents SDK patterns. The project provides architectural guidance rather than step-by-step code.

  Business Context

  - Customer support market: $15+ billion annually
  - Labor costs: 60-70% of budgets
  - Digital FTE cost: $500-2,000/month vs $4,000-8,000 for human reps

  System Architecture

  Input Guardrails → Triage Agent → Specialist Agents → Output Guardrails → Session Storage

  Components:

  | Component         | Purpose                                |
  |-------------------|----------------------------------------|
  | Input Guardrails  | Validates for PII and prompt injection |
  | Triage Agent      | Routes messages via intent analysis    |
  | Specialist Agents | FAQ, Billing, Technical, Escalation    |
  | Output Guardrails | Prevents sensitive data leakage        |
  | Session Storage   | Persists conversations                 |

  Specialist Agents

  - FAQAgent - policies, pricing, features
  - BillingAgent - payments, refunds
  - TechnicalAgent - product issues
  - EscalationAgent - human handoff

  Required Tools

  - Customer lookup
  - Billing history
  - Refund processing
  - Ticket management

  Validation Checklist

  - Routing accuracy across question types
  - Guardrail effectiveness blocking sensitive data
  - Tool functionality for business operations
  - Session persistence across conversations
  - RAG knowledge base integration with source citation
  - Observability logging for all lifecycle events

  Monetization Models

  - Subscription: $500-3,000/month (73% gross margins)
  - Success Fee: $0.50-15.00 per conversation/resolution
  - Hybrid: Base fees + performance incentives

  Safety Requirements

  - Legal/compliance review (GDPR, CCPA)
  - Human escalation paths
  - Continuous monitoring
  - Load testing & rollback procedures