# Product specification — Comitium

**Comitium** is the Radixia product for agentic corporate governance.

Individual stories live in [`spec/stories`](spec/stories/README.md). That folder is the source of truth.

The product is an AI-native finance and governance app: organization structure, budgets (one legal entity per version), mastrini/fatture ingest, and a two-agent review graph. Agents propose. People apply.

Inspired by [OpenAI’s AI-native finance function essay](https://openai.com/index/building-an-ai-native-finance-function/).

## 1. Vision

Finance teams still assemble decisions from spreadsheets, ledgers, and email. Phase 1 ships the path from source document to a human-owned write: ingest → extract → plan → apply.

Agents only create proposals. People apply. Approved and locked budgets are immutable.

## 2. Roles

| Role | Can |
|---|---|
| `owner` | Org admin, invites, entities, senders |
| `finance_admin` | Chart of accounts, periods, approve/lock, apply plans, senders |
| `budget_owner` | Draft lines for assigned cost centers; upload docs in scope |
| `viewer` | Read approved budgets and applied documents |

## 3. Epics

| Epic | Covers |
|---|---|
| EPIC-1 Corporate management | Clerk, org, hierarchy, members, chart of accounts |
| EPIC-2 Budgets | Periods, versions, lines, submit/approve/lock, revisions |
| EPIC-3 Document ingest | Mastrini, fatture, mittenti, inbound email |
| EPIC-4 Agent pipeline | Extractor, planner, human apply, AI write ban |
| EPIC-5 Access, audit, metrics | RBAC, audit log, AI cost/quality |

## 4. Priority

### Must have

- [US-001](spec/stories/US-001-sign-in-with-clerk.md) through [US-008](spec/stories/US-008-enter-budget-lines.md)
- [US-010](spec/stories/US-010-submit-approve-lock-budget.md), [US-011](spec/stories/US-011-revise-approved-budget.md)
- [US-012](spec/stories/US-012-upload-mastrini.md) through [US-022](spec/stories/US-022-record-audit-events.md)

### Should have

- [US-009](spec/stories/US-009-import-budget-lines-from-csv.md) CSV budget import
- [US-023](spec/stories/US-023-record-ai-run-metrics.md) AI run metrics

### Not in Phase 1

- Live GL / bank feeds / payroll / payments
- FatturaPA XML
- Forecasting and capital allocation
- Autonomous posting

## 5. Locked stack (from the design spec)

- Auth: Clerk
- App: Next.js 16.3.x on Node 24.x, hosted on Vercel
- DB: Neon Postgres (not Mongo)
- Files: Vercel Blob
- Email: Resend inbound
- Agents: Strands TypeScript `@strands-agents/sdk@^1.13.0` over OpenRouter
- Extractor: `openai/gpt-5.6-luna` (reasoning high)
- Planner: `x-ai/grok-4.6`
