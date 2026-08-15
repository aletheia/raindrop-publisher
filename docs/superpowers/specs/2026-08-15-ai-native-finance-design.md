# AI-Native Finance App — Design Spec

**Date:** 2026-08-15  
**Status:** Draft for review  
**Source inspiration:** [What building an AI-native finance function taught me](https://openai.com/index/building-an-ai-native-finance-function/) (Sarah Friar / OpenAI, Aug 10, 2026)  
**Repo:** greenfield (`raindrop-publisher`)

## 1. Problem

Finance teams still assemble decisions from disconnected artifacts: budgets in spreadsheets, actuals in a ledger, purchase orders elsewhere, and variance explanations in email. The OpenAI essay argues for redesigning the full path from source data to decision—not automating isolated steps—toward a **zero-day close** (real-time, reconciled, traceable financial position) and **continuous forecasting**.

This product applies that blueprint as software, starting with the two workflows the user explicitly requested:

1. **Corporate management** — model the company and who owns which budgets.
2. **Budget create / enter** — approved spending plans that later connect to actuals.

## 2. Goals

### Product goals (MVP)

- Create and manage a corporate hierarchy (company → legal entities → departments → cost centers).
- Create fiscal periods and budget versions (draft → submitted → approved → locked).
- Enter budget line items by account and cost center for a period/version.
- Enforce role-based access and human approval before a budget becomes the approved baseline.
- Provide AI-assisted drafts (line-item suggestions, narrative notes) with full human ownership and source traceability.
- Persist an audit trail for every material change.

### North-star goals (post-MVP, architecture must not block)

- Continuously reconcile **approved spending plans ↔ GL actuals ↔ POs ↔ accruals ↔ transactions**.
- AI drafts variance explanations and flags exceptions; finance validates and signs off.
- Continuous / scenario forecasting on the reconciled base.
- Capital-allocation views (where the next dollar should go).

### Non-goals (MVP)

- Full ERP / general ledger replacement.
- Bank feeds, payroll, AP/AR processing.
- Multi-currency FX engines beyond a single reporting currency + optional original currency fields.
- Autonomous agents that change approved baselines without human authorization.

## 3. Design principles (from the essay)

| Principle | Product implication |
| --- | --- |
| Redesign the full workflow around the decision | Budget → approval → (later) actuals/variance is one path, not separate tools |
| AI accelerates; people own the result | AI never auto-approves budgets or locks baselines |
| Every output connects to a reliable source | Citations / provenance on AI drafts; immutable audit log |
| Every change to an approved baseline requires finance authorization | Explicit approval roles and state machine |
| Measure value per unit of intelligence | Instrument AI assists: useful?, cost, quality, decision speed |

## 4. Approaches considered

### A — Spreadsheet-shaped budget tool

Fast grid UI, light structure. Weak governance, weak path to reconciliation. **Rejected** for the AI-native ambition.

### B — Full finance suite (close + forecast + procurement) in one release

Matches the essay’s end state but is too large for a first shippable product and mixes unvalidated subsystems. **Deferred** as phased roadmap.

### C — Decision-centric MVP: corporate structure + budgets, with reconciliation-ready schema *(recommended)*

Ship org + budget workflows with approval controls and AI assist. Model data so actuals, POs, and variance reviews can plug in without rewriting the core. Aligns with “begin with a consequential decision and work backward.”

**Recommendation:** Approach C.

## 5. Users and roles

| Role | Capabilities |
| --- | --- |
| `owner` | Full org admin, invite users, manage entities |
| `finance_admin` | Chart of accounts, periods, approve/lock budgets |
| `budget_owner` | Create/edit draft budgets for assigned cost centers |
| `viewer` | Read approved budgets and reports |

A user belongs to one organization (tenant). Assignment scopes `budget_owner` to specific cost centers.

## 6. Domain model

```
Organization (tenant)
  └── LegalEntity[]
        └── Department[]
              └── CostCenter[]
  └── UserMembership[] (role + optional costCenterIds)
  └── ChartOfAccount (Account[])
  └── FiscalYear → FiscalPeriod[]
  └── BudgetVersion
        ├── status: draft | submitted | approved | locked | archived
        ├── periodId, entity/department scope
        └── BudgetLine[]
              ├── accountId, costCenterId
              ├── amount (minor units / decimal)
              ├── notes
              └── provenance (manual | import | ai_draft)
  └── AuditEvent[]
  └── AiAssistRun[] (prompt, model, cost, outcome metrics)
```

**Money:** store as integer minor units (cents) + ISO currency on the organization (`reportingCurrency`). Display formatted in UI.

**Budget versioning:** never mutate an `approved`/`locked` version in place. Revisions clone to a new `draft` version linked via `supersedesVersionId`.

## 7. Core workflows

### 7.1 Corporate management

1. Create organization (name, reporting currency).
2. Add legal entities, departments, cost centers.
3. Invite members and assign roles / cost-center scope.
4. Maintain chart of accounts (code, name, type: expense | revenue | other).

### 7.2 Budget create & enter

1. Ensure fiscal year/periods exist.
2. Create budget version for a period + scope (entity or department).
3. Enter lines (manual grid, CSV import, or AI-assisted draft from prior year / brief).
4. Submit → finance review → approve (sets baseline) or return with comments.
5. Lock period budgets when ready; further changes require a new version.

### 7.3 AI assist (MVP scope)

- **Budget draft from brief:** user describes intent (“Marketing Q3: events 40%, digital 60%, total $250k”); model proposes lines mapped to accounts/cost centers; user edits before save.
- **Narrative note:** AI drafts explanation text for a line or version; stored with model id + prompt hash; not auto-published.
- Guardrails: role-based access to AI; usage logged; no write to approved baselines.

## 8. System architecture

```
┌─────────────────────────────────────────────┐
│  Next.js App Router (TypeScript)            │
│  UI: org admin, budget grid, approval inbox │
└───────────────┬─────────────────────────────┘
                │ Server Actions / Route Handlers
┌───────────────▼─────────────────────────────┐
│  Domain services                            │
│  OrgService, BudgetService, ApprovalService │
│  AiBudgetAssist, AuditService               │
└───────────────┬─────────────────────────────┘
                │
     ┌──────────┼──────────┐
     ▼          ▼          ▼
 PostgreSQL   Auth       OpenAI API
 (Prisma)   (Clerk)    (AI SDK)
```

**Why this stack**

- Next.js + TS: one codebase for UI and server, strong fit for interactive finance UIs.
- PostgreSQL + Prisma: relational integrity for hierarchies, versions, and audit.
- Clerk: org memberships and roles without building auth from scratch.
- Vercel AI SDK + OpenAI: structured outputs for line proposals; easy to swap models later (essay: cheapest ≠ most economical).

## 9. UI information architecture

| Route | Purpose |
| --- | --- |
| `/` | Redirect to org home or onboarding |
| `/onboarding` | Create first organization |
| `/org` | Corporate overview (entities tree) |
| `/org/accounts` | Chart of accounts |
| `/org/members` | Users and roles |
| `/budgets` | List versions by period |
| `/budgets/new` | Create version |
| `/budgets/[id]` | Line-item grid + AI assist + submit |
| `/approvals` | Finance inbox |
| `/settings` | Currency, AI usage limits |

**UI notes:** Prefer dense, readable finance tables over card dashboards. One primary action per page. AI assist lives as a side panel on the budget editor—not floating badges on charts.

## 10. Controls & compliance (MVP)

- RBAC on every mutation.
- Soft-delete for org structure; hard constraints prevent deleting cost centers with budget lines.
- Audit events: actor, action, entity type/id, before/after snapshot (JSON), timestamp.
- AI runs: model, tokens/cost estimate, latency, accepted/rejected/edited outcome.
- Approval required to move `submitted` → `approved`.
- Only `finance_admin` / `owner` can lock or unlock process (unlock creates new draft version).

## 11. Phased roadmap

| Phase | Deliverable | Essay alignment |
| --- | --- | --- |
| **1 — MVP** | Org + CoA + budgets + approval + AI draft assist | Approved spending plans; human ownership |
| **2 — Actuals bridge** | Import/connect GL actuals; budget-vs-actual view | Continuous reconciliation foundation |
| **3 — Exceptions** | AI variance explanations + exception queue + sign-off | Zero-day close operating model |
| **4 — Forecast** | Scenarios on reconciled base; refresh cadence | Continuous forecasting |
| **5 — Allocation** | Reallocation suggestions with ROI curves | Capital allocation |

This spec and the companion implementation plan cover **Phase 1 only**.

## 12. Success metrics (MVP)

- Time to create org tree + first approved budget (target: < 30 minutes for a demo company).
- Share of budget lines originating from AI draft that are accepted with ≤ minor edits.
- Approval cycle time (submit → approve/reject).
- Zero unauthorized mutations of approved/locked versions (hard invariant + tests).

## 13. Assumptions (made for cloud planning; revise if wrong)

1. Single-tenant-per-login org model is enough initially (Clerk organizations OK).
2. English UI; USD default, multi-currency field reserved.
3. Web app first; no native mobile.
4. OpenAI API available via env (`OPENAI_API_KEY`) for assist features; app remains usable if AI is disabled.
5. Product name working title: **Raindrop Finance** (repo is `raindrop-publisher`); rename later if desired.

## 14. Open questions for product owner

1. Prefer Clerk vs. a simpler email/password MVP auth?
2. Should CSV import ship in Phase 1 or Phase 1.1?
3. Is multi-entity consolidation required in Phase 1, or single-entity budgets only?

Until answered, the implementation plan defaults to: **Clerk**, **CSV import in Phase 1**, **budgets scoped to one legal entity per version** (multi-entity list supported structurally).
