# AI-Native Finance App — Design Spec

**Date:** 2026-08-15  
**Status:** Draft for review (rev 6)  
**Source inspiration:** [What building an AI-native finance function taught me](https://openai.com/index/building-an-ai-native-finance-function/) (Sarah Friar / OpenAI, Aug 10, 2026)  
**Repo:** greenfield (`raindrop-publisher`)

## 1. Problem

Finance teams still assemble decisions from disconnected artifacts: budgets in spreadsheets, actuals in a ledger, purchase orders elsewhere, and variance explanations in email. The OpenAI essay argues for redesigning the full path from source data to decision—not automating isolated steps—toward a **zero-day close** (real-time, reconciled, traceable financial position) and **continuous forecasting**.

This product applies that blueprint as software. Phase 1 starts with the workflows the product owner requested:

1. **Corporate management** — model the company and who owns which budgets.
2. **Budget create / enter** — approved spending plans that later connect to actuals.
3. **Document ingest** — CSV/PDF *mastrini* (ledger account cards) and *fatture* (invoices), uploaded or emailed from registered senders.
4. **Two-agent pipeline** — a cheap extractor reads documents; a structured planner proposes actions. Humans own every write to finance records.

## 2. Decisions locked

| Topic | Decision |
| --- | --- |
| Auth | **Clerk** |
| Budget scope | **One legal entity per budget version** (org can still have many entities) |
| CSV import | **Phase 1** — budgets, mastrini, and invoice line tables |
| PDF import | **Phase 1** — mastrini and fatture |
| Invoice intake | Upload **or** inbound email from **censiti** (registered) addresses |
| Agent framework | **Amazon Strands TypeScript** `@strands-agents/sdk@^1.13.0` (no Python sidecar) |
| LLM gateway | **OpenRouter** (see §9 evaluation vs Vercel AI Gateway) |
| Extractor model | **GPT-5.6 Luna, reasoning high** → OpenRouter `openai/gpt-5.6-luna` + `reasoning.effort: high` |
| Planner model | **Grok 4.6** via OpenRouter → `x-ai/grok-4.6` |
| Hosting | **Vercel** (Next.js App Router, preview deploys) |
| App framework | **Next.js 16.3.x** (16.3.1) + React 19 |
| Node.js | **24.x LTS** (latest LTS 24.19.0 as of 2026-08-15). Not 20 (EOL). Not 26 Current (see §18.2b). |
| Database | **Neon** (serverless Postgres) — not MongoDB (see §18) |
| Email | **Resend** inbound + later transactional send |
| Blobs | **Vercel Blob** (PDF/CSV originals) |

## 3. Goals

### Product goals (Phase 1)

- Create and manage a corporate hierarchy (company → legal entities → departments → cost centers).
- Create fiscal periods and budget versions (draft → submitted → approved → locked).
- Enter budget line items by account and cost center for a period/version; one legal entity per version.
- Import **mastrini** as CSV or PDF (account movements: date, account, description, debit/credit).
- Import **fatture** as CSV/PDF upload, or receive them by email from allowlisted senders.
- **Censimento mittenti:** register, activate, and revoke inbound email addresses per organization.
- Run a Strands **Graph**: extractor agent → planner agent → human review queue.
- Enforce role-based access; AI never writes approved baselines.
- Persist an audit trail and per-run AI cost/quality metrics.

### North-star goals (post-Phase 1, architecture must not block)

- Continuously reconcile **approved spending plans ↔ GL actuals (from mastrini) ↔ POs ↔ accruals ↔ fatture**.
- AI drafts variance explanations and flags exceptions; finance validates and signs off.
- Continuous / scenario forecasting on the reconciled base.
- Capital-allocation views.

### Non-goals (Phase 1)

- Full ERP / general ledger replacement (mastrini are imported facts, not a live book).
- Bank feeds, payroll, payment execution.
- Multi-currency FX engines beyond reporting currency + optional original-currency fields.
- Autonomous agents that change approved baselines or post invoices without human authorization.
- Sending outbound invoice emails (inbound only).

## 4. Design principles (from the essay)

| Principle | Product implication |
| --- | --- |
| Redesign the full workflow around the decision | Ingest → extract → plan → human apply → budget/actuals is one path |
| AI accelerates; people own the result | Extractor and planner only create **proposals**; finance applies |
| Every output connects to a reliable source | Document blob + page/line citations on every extracted field |
| Every change to an approved baseline requires finance authorization | Explicit approval roles and state machine |
| Measure value per unit of intelligence | Instrument each Strands run: useful?, cost, quality, decision speed |

## 5. Approaches considered

### A — Spreadsheet-shaped budget tool

Fast grid UI, light structure. Weak governance, weak path to reconciliation. **Rejected.**

### B — Full finance suite (close + forecast + procurement) in one release

Matches the essay’s end state but mixes unvalidated subsystems. **Deferred** as later phases.

### C — Decision-centric Phase 1: org + budgets + document ingest + two-agent Graph *(recommended)*

Ship corporate structure, budgets, and the source-document path that later powers actuals. Agents propose; humans apply. Aligns with “begin with a consequential decision and work backward.”

**Recommendation:** Approach C.

## 6. Users and roles

| Role | Capabilities |
| --- | --- |
| `owner` | Full org admin, invite users, manage entities, manage sender allowlist |
| `finance_admin` | Chart of accounts, periods, approve/lock budgets, apply agent proposals, manage senders |
| `budget_owner` | Create/edit draft budgets for assigned cost centers; upload docs for those scopes |
| `viewer` | Read approved budgets, applied documents, and reports |

A user belongs to one organization (tenant). Assignment scopes `budget_owner` to specific cost centers.

## 7. Domain model

```
Organization (tenant)
  └── LegalEntity[]
        └── Department[]
              └── CostCenter[]
  └── Membership[] (role + optional costCenterIds)
  └── Account[]                    // piano dei conti
  └── FiscalYear → FiscalPeriod[]
  └── BudgetVersion                // exactly one legalEntityId
        ├── status: draft | submitted | approved | locked | archived
        └── BudgetLine[]
  └── InboundSender[]              // censimento mittenti
        ├── email (unique per org, lowercase)
        ├── status: pending | active | revoked
        ├── allowedKinds: invoice | mastrino | any
        └── legalEntityId?         // optional default entity
  └── SourceDocument[]
        ├── kind: mastrino | invoice | unknown
        ├── source: upload | email
        ├── mime, sha256, storageKey
        ├── fromEmail?, messageId?
        └── status: received | extracting | extracted | planned
                    | needs_review | applied | rejected | failed
  └── Extraction[]                 // output of extractor agent
        ├── schemaVersion, payloadJson, citations[]
        └── model, cost, latency
  └── ActionPlan[]                 // output of planner agent
        └── actions[] (typed, not yet applied)
  └── Invoice[]                    // applied fatture (after human confirm)
  └── LedgerEntry[]                // applied mastrino movements
  └── AuditEvent[]
  └── AiAssistRun[]
```

**Money:** integer minor units + org `reportingCurrency`. Display via `formatMoney`.

**Budget versioning:** never mutate `approved`/`locked` in place. Revisions clone to a new `draft` via `supersedesVersionId`.

**Document immutability:** original bytes are write-once. Re-runs create new Extraction / ActionPlan rows; they do not overwrite the file.

## 8. Core workflows

### 8.1 Corporate management

1. Create organization (name, reporting currency).
2. Add legal entities, departments, cost centers.
3. Invite members and assign roles / cost-center scope.
4. Maintain chart of accounts (code, name, type: expense | revenue | other).

### 8.2 Budget create & enter

1. Ensure fiscal year/periods exist.
2. Create budget version for a period + **one** legal entity.
3. Enter lines (manual grid, CSV, or planner-proposed lines from a brief/document).
4. Submit → finance review → approve (baseline) or return with comments.
5. Lock when ready; further changes require a new version.

### 8.3 Import mastrini (CSV / PDF)

A *mastrino* is an Italian ledger account card: movements on one or more accounts (date, description, dare/avere, running balance).

1. User uploads `.csv` or `.pdf` (or email attachment from a censito sender).
2. System stores the file, classifies `kind=mastrino`.
3. Extractor agent emits structured movements mapped to account codes when possible.
4. Planner proposes: create `LedgerEntry` rows, optionally seed/update a draft budget, flag unmapped accounts.
5. Finance reviews the proposal and applies or rejects.

**CSV headers accepted** (Italian or English, case-insensitive):

`conto|account_code`, `descrizione_conto|account_name`, `data|date`, `protocollo|ref`, `descrizione|description`, `dare|debit`, `avere|credit`, `saldo|balance`

### 8.4 Import or email fatture

1. **Upload:** PDF (typical Italian e-fattura print or scanned invoice) or CSV of invoice lines.
2. **Email:** sender must be on the org allowlist (`InboundSender.status = active`). Attachments become `SourceDocument` rows with `source=email`.
3. Extractor reads supplier/customer, number, dates, VAT, lines, totals.
4. Planner proposes an `Invoice` draft + suggested cost-center/account mapping + “create budget impact?” action.
5. Human applies. No AP payment is executed.

### 8.5 Censimento mittenti (sender registry)

- `owner` / `finance_admin` add an email (normalized lowercase).
- Optional: bind to a legal entity and allowed document kinds.
- Status: `pending` (added, not yet trusted) → `active` → `revoked`.
- Inbound mail from unknown or revoked addresses is **rejected** (stored as a rejected receipt for audit, attachments not processed by agents).
- Each org has one inbound address, e.g. `inbox+{orgSlug}@inbound.<domain>`.

### 8.6 Two-agent pipeline (never auto-posts)

```
SourceDocument (received)
        │
        ▼
  [Graph] extractor ──structured Extraction──► planner ──ActionPlan──► needs_review
        │                                         │
        │                                         └── tools: propose_* only
        ▼
  Human apply / reject ──► Invoice | LedgerEntry | BudgetLine (draft only)
```

## 9. LLM gateway: OpenRouter vs Vercel AI Gateway

Both are hosted, OpenAI-compatible aggregators. Choice is locked to **OpenRouter** because it matches the agent design (cheap Luna extractor + swappable planner) and stays independent of the deploy target. Vercel AI Gateway remains a documented fallback.

| Criterion | OpenRouter *(chosen)* | Vercel AI Gateway |
| --- | --- | --- |
| Catalog | 300+ models / 60+ providers; `openai/gpt-5.6-luna` available today | Curated set; strong on majors, thinner on long-tail |
| Strands fit | OpenAI-compatible `baseURL` via `OpenAIModel.clientConfig` ([Strands OpenAI provider](https://strandsagents.com/docs/user-guide/concepts/model-providers/openai/)) | Native **Vercel** provider exists on Strands **TypeScript only**; Python has no Vercel provider |
| Pricing | Provider list + ~5.5% on credit purchase; BYOK has a usage fee above a threshold | **Zero markup**; BYOK free; $5/mo free credits |
| Observability | Activity + spend per API key; bring your own traces | Native Vercel project dashboard, tags, OIDC |
| Failover | Provider routing / fallbacks in OpenRouter config | Declarative `order` / `models` in app code |
| Lock-in | Any host (Vercel, AWS, local) | Best when the app lives on Vercel + AI SDK |
| Agent runtime | No hard timeout unique to gateway | Reported 300s-class limits on some Vercel plans — risky for multi-agent graphs |

**Why OpenRouter for this app**

1. Extractor must be **Luna** (`openai/gpt-5.6-luna`) at high volume; catalog + slug are confirmed on OpenRouter.
2. Planner model should be swappable (`x-ai/grok-4.6` default) without rewriting the Strands graph.
3. Strands is model-driven and already speaks OpenAI chat; pointing `clientConfig.baseURL` at `https://openrouter.ai/api/v1` is the supported custom-endpoint path.
4. The app may later run workers on AWS (SES inbound, S3 blobs) while the Next.js UI stays on Vercel — OpenRouter does not couple inference to the UI host.

**When we would switch to Vercel AI Gateway**

- Deploy is Vercel-only, we want zero markup + OIDC (`vercel env pull`), and Luna (or equivalent) is listed on the gateway.
- Abstraction: `createLlmModel({ role: "extractor" | "planner" })` hides the vendor. Switching gateways is a constructor change, not an agent rewrite.

**Adapter contract**

```typescript
type AgentRole = "extractor" | "planner";

function createOpenRouterModel(role: AgentRole): OpenAIModel {
  const modelId =
    role === "extractor"
      ? process.env.EXTRACTOR_MODEL_ID ?? "openai/gpt-5.6-luna"
      : process.env.PLANNER_MODEL_ID ?? "x-ai/grok-4.6";
  return new OpenAIModel({
    api: "chat",
    apiKey: process.env.OPENROUTER_API_KEY,
    clientConfig: { baseURL: "https://openrouter.ai/api/v1" },
    modelId,
    params:
      role === "extractor"
        ? { reasoning: { effort: "high" } }
        : { reasoning: { effort: "high" } },
  });
}
```

Fallback if `OPENROUTER_API_KEY` is missing: deterministic fixtures for local demo (no network). The UI stays usable.

## 10. Agent architecture (Amazon Strands)

Use **Strands TypeScript only** (`@strands-agents/sdk@^1.13.0` from the [harness-sdk](https://github.com/strands-agents/harness-sdk) `strands-ts/` tree). Run in-process with the Next.js server. Do **not** add the Python `strands-agents` package or a sidecar.

Pattern: **Graph** (deterministic), not Swarm. The product owner asked for a simple reader plus a **structured** planner — Graph encodes that order. Swarm would let models choose the path; finance ingest should not.

```
nodes: [classifier?, extractor, planner]
edges: extractor → planner
```

Classification can be a cheap first node or a rule (CSV headers / MIME / sender `allowedKinds`). Default: rules first, extractor confirms `kind`.

### 10.1 Extractor agent (simple model)

- Model: `openai/gpt-5.6-luna`, reasoning **high**.
- Job: read text (and images if PDF has little text) and emit **Zod-validated** structured data.
- No tools that write to the database.
- Schemas: `MastrinoExtraction`, `InvoiceExtraction`, `UnknownDocumentExtraction`.
- Every field may carry `citation: { page?, row?, quote? }`.
- Confidence < threshold → `needs_review` even before planning.

### 10.2 Planner agent (structured)

- Model: `x-ai/grok-4.6` (Grok 4.6; override via `PLANNER_MODEL_ID`). 500K context, tool calling, suited to multi-step action planning.
- Job: turn an Extraction + org context (accounts, cost centers, open draft budgets) into an `ActionPlan`.
- Tools (propose-only; each tool writes a proposal row, never a posted document):
  - `propose_ledger_entries`
  - `propose_invoice`
  - `propose_budget_lines` (target must be `draft`)
  - `propose_new_account` (unmapped mastrino code)
  - `flag_exception`
  - `request_human_review`
- `structuredOutputSchema`: `ActionPlanSchema` (list of typed actions + rationale + risk).
- Illegal: tools that call `approveBudget`, `lockBudget`, or set document status to `applied`.

### 10.3 Human apply

Finance sees a review screen: source preview, extracted table, planned actions. Apply runs domain services (`invoice-service`, `ledger-service`, `budget-service`) under RBAC. This is the only path that mutates finance tables.

## 11. System architecture

```
┌──────────────────────────────────────────────────────────┐
│  Next.js App Router (TypeScript)                         │
│  org · budgets · documents · senders · review inbox      │
└──────────────────────────┬───────────────────────────────┘
                           │ Server Actions / Route Handlers
┌──────────────────────────▼───────────────────────────────┐
│  Domain services                                         │
│  Org · Budget · Approval · Document · InboundEmail       │
│  Invoice · Ledger · Allowlist · Audit                    │
└─────────────┬─────────────────────────────┬──────────────┘
              │                             │
              ▼                             ▼
     Neon Postgres + Vercel Blob      Strands Graph
     (Prisma, pooled)                extractor → planner
                                          │
                                          ▼
                                   OpenRouter
                            openai/gpt-5.6-luna (high)
                            x-ai/grok-4.6
              ▲
              │
     Resend email.received → verify → fetch attachments → enqueue
     From ∈ InboundSender.active
```

**Stack**

- Host: **Vercel** (Next.js **16.3.x** App Router, React 19)
- DB: **Neon** Postgres + Prisma (`DATABASE_URL` pooled, `DIRECT_URL` for migrations)
- Auth: Clerk
- Blobs: Vercel Blob
- Agents: Amazon Strands TypeScript `@strands-agents/sdk@^1.13.0` over OpenRouter (Luna extractor, Grok 4.6 planner)
- Email: **Resend** Receiving (`email.received` is metadata-only; fetch body/attachments via SDK)

Vercel hosting does **not** imply Vercel AI Gateway. Inference stays on OpenRouter (§9).

## 12. UI information architecture

| Route | Purpose |
| --- | --- |
| `/` | Redirect to org home or onboarding |
| `/onboarding` | Create first organization |
| `/org` | Corporate overview (entities tree) |
| `/org/accounts` | Chart of accounts |
| `/org/members` | Users and roles |
| `/budgets` | List versions by period |
| `/budgets/new` | Create version (pick one legal entity) |
| `/budgets/[id]` | Line-item grid + submit |
| `/documents` | Upload mastrini/fatture; list ingest jobs |
| `/documents/[id]` | Preview + extraction + action plan + apply |
| `/settings/senders` | Censimento mittenti |
| `/approvals` | Budget approvals **and** document proposals |
| `/settings` | Currency, model IDs, inbound address |

**UI notes:** Dense finance tables. Italian labels for document types (*Mastrini*, *Fatture*, *Mittenti*). AI review is a full page (source | extract | plan), not a toast. Email inbound address is copy-to-clipboard on the senders page.

## 13. Controls & compliance (Phase 1)

- RBAC on every mutation.
- Soft-delete for org structure; cannot delete cost centers with budget lines or applied ledger rows.
- Audit events: actor, action, entity, before/after JSON, timestamp. Email ingest uses `actor=system:inbound` plus `fromEmail`.
- AI runs: role, model, tokens/cost, latency, accepted/rejected/edited.
- Approval required `submitted` → `approved`.
- Only `finance_admin` / `owner` lock budgets or apply document plans.
- Inbound: DKIM/SPF not required in Phase 1; allowlist + webhook signing secret are required.
- PII: invoices may contain addresses/tax IDs — store in DB, do not log raw PDF text to third-party analytics.

## 14. Phased roadmap

| Phase | Deliverable | Essay alignment |
| --- | --- | --- |
| **1 — this spec** | Org + CoA + budgets + CSV/PDF mastrini + fatture upload/email + Strands Graph + human apply | Approved plans + source-to-decision path |
| **2 — Actuals bridge** | Applied mastrini as GL actuals; budget-vs-actual | Continuous reconciliation foundation |
| **3 — Exceptions** | Variance narratives + exception queue + sign-off | Zero-day close operating model |
| **4 — Forecast** | Scenarios on reconciled base | Continuous forecasting |
| **5 — Allocation** | Reallocation suggestions | Capital allocation |

## 15. Success metrics (Phase 1)

- Time to create org tree + first approved budget (< 30 minutes for a demo company).
- Share of extracted invoice/mastrino fields accepted with ≤ minor edits.
- Share of inbound emails rejected for allowlist (should be 100% of unknown senders).
- Approval / apply cycle time.
- Zero unauthorized mutations of approved/locked versions (hard invariant + tests).
- Extractor vs planner unit cost (OpenRouter usage) per document.

## 16. Assumptions

1. Clerk organizations for tenancy.
2. UI copy: English chrome, Italian document-domain terms (mastrino, fattura, mittente).
3. EUR is an allowed reporting currency (default **EUR** for this Italian-document MVP; USD still supported).
4. Web app first.
5. OpenRouter key required for live agents; fixtures if absent.
6. Working title: **Raindrop Finance**.
7. “gpt luna high” = OpenRouter `openai/gpt-5.6-luna` with `reasoning.effort: "high"`.
8. Inbound: **Resend**. Host: **Vercel**. Database: **Neon**.
9. Agent graph does not run inside the inbound webhook (verify + persist + 202, then process).

## 17. Open questions (non-blocking)

1. Fattura elettronica XML (FatturaPA) in Phase 1.1, or PDF/CSV only for now?

Default until answered: **PDF/CSV only**. Planner is **Grok 4.6**.

## 18. Infrastructure: Resend, Vercel, Neon vs Mongo

These are three different layers. They compose; they are not alternatives to each other. The only real fork is **Neon vs Mongo**.

```
Vercel (host) ── Clerk (auth)
     │
     ├── Neon (system of record)
     ├── Vercel Blob (files)
     ├── Resend (inbound fatture + later outbound mail)
     └── OpenRouter (LLM) via Strands
```

### 18.1 Resend — keep

Resend is the inbound (and later outbound) mail plane, not a database.

| Pros | Cons |
| --- | --- |
| First-class Next.js/Vercel webhooks; Svix-signed | `email.received` payload is **metadata only** — must `resend.emails.receiving.get()` for body and attachments |
| Receiving addresses (`@*.resend.app` or custom domain) | Public HTTPS required (Vercel prod URL; ngrok/CLI listen in dev) |
| Same vendor later for “budget approved” mail | Not an ESP for marketing blasts |
| TypeScript SDK; allowlist stays in *our* DB | Attachment size/type limits — enforce 15MB / pdf+csv in app |

**Inbound sequence (required):**

1. Resend POSTs `email.received` to `/api/inbound/email`.
2. Verify signature. Map `to` → org via `inboundSlug`.
3. If From ∉ active `InboundSender`, persist a rejected receipt, return 202. No fetch of attachments for unknown senders if we can avoid it; if we already fetched, do not run agents.
4. Fetch attachments, store in Vercel Blob, create `SourceDocument`.
5. Return **202 immediately**. Enqueue Strands Graph (`after()` / queue). Do not run Luna+Grok inside the webhook — Vercel timeouts + Resend retries would double-charge tokens.

SES remains a later swap behind `InboundEmailService`. Not needed while Resend + Vercel is the host.

### 18.2a Next.js version — use latest (16.3.x), not 15

Checked 2026-08-15 on npm: `next@latest` = **16.3.1**; `create-next-app@latest` = **16.3.1**. Next 15 is on the `backport` / `next-15-*` tags only.

| | Next 15 | Next 16.3.1 *(chosen)* |
| --- | --- | --- |
| Status | Maintenance / backport | Current `latest` (GA since Oct 2025) |
| Node | 18.18+ | **20.9+** |
| Bundler | Webpack default; Turbopack opt-in | **Turbopack default** |
| Auth intercept | `middleware.ts` (Edge or Node) | **`proxy.ts`** (Node only; `middleware` deprecated) |
| `cookies()` / `headers()` / `params` | Sync still warned | **Must `await`** |
| `next lint` | Built-in | Removed — use ESLint CLI |
| Clerk `@clerk/nextjs@7.7.6` | Supported | Supported (`^16.0.10`) |

This repo is greenfield, so there is no migration cost. Staying on 15 would mean scaffolding an already-backported line and renaming `middleware` later. Clerk, Vercel, and `create-next-app` all default to 16.

**Plan implications:** scaffold with `create-next-app@16.3.1`; put Clerk in `src/proxy.ts` via `clerkMiddleware()`; always `await cookies()` / `headers()` / `params`; lint with `eslint`; Node **24.x** on Vercel.

### 18.2b Node.js version — latest LTS (24.x), not 20 and not Current 26

Checked 2026-08-15:

| Line | Version | Status | Use here? |
| --- | --- | --- | --- |
| Current | **26.7.0** | Current (LTS planned Oct 2026) | No — Vercel Functions list 20 / 22 / **24** only; 26 is Sandbox-only |
| **LTS** | **24.19.0** (Krypton) | Active LTS; Vercel **default** | **Yes** |
| Previous LTS | 22.x (Jod) | LTS | Fine fallback, not latest |
| Next 16 floor | 20.9+ | **EOL** (Mar 2026) | Do not pin |

“Latest Node” for this stack means the newest **production** runtime: **24.x**. Pin `engines.node` to `24.x` so Vercel deploys the latest 24 patch (today 24.19.0). Do not pin `>=20.9.0` — that can still resolve to EOL 20.

Local: `.nvmrc` / `.node-version` = `24`. CI and Cloud Agent images should use Node 24.

### 18.2 Vercel — keep as host

Vercel is the application runtime, not the LLM gateway and not the ledger.

| Pros | Cons |
| --- | --- |
| Native Next.js, preview URLs per PR | Serverless timeouts — long Strands graphs need `maxDuration` + async enqueue |
| Neon marketplace + branch-per-preview | Cold starts; use Neon pooled URL |
| Clerk, Resend, Blob, env (`vercel env pull`) | Not ideal as a long-running worker farm |
| Region pin next to Neon (e.g. `fra1` + Neon eu-central) for Italian data | Fluid/background still cheaper than standing up ECS for Phase 1 |

**Do not** move inference to Vercel AI Gateway just because we host here (§9).  
**Do** set `maxDuration` on `/api/documents/process` (e.g. 60–300s) and keep the webhook thin.

### 18.3 Neon vs Mongo — choose Neon

The product is a **relational finance system**: hierarchies, unique budget lines, immutable versions, multi-table apply, foreign keys, audit. That is Postgres’s home turf. Mongo can store JSON well; it is the wrong system of record for money.

| Need in this app | Neon (Postgres) | MongoDB Atlas |
| --- | --- | --- |
| Org → entity → dept → cost center | Foreign keys, `ON DELETE` guards | Manual refs; easy to orphan |
| Unique `(budgetId, accountId, costCenterId)` | Native unique index | Unique index possible; no relational join to validate ids |
| Apply plan = invoice + ledger + audit **or nothing** | `BEGIN`/`COMMIT` is the default | Multi-doc transactions exist but are heavier and easy to skip |
| Budget status machine | `CHECK` / app + row lock | App-only; easier to get torn writes |
| Extraction / ActionPlan JSON | `JSONB` + GIN if needed | Natural documents |
| Unbounded lines per budget / mastrino | Child tables | Must **reference**, not embed (16MB / unbounded-array anti-pattern) |
| Prisma / migrations | First-class | Prisma Mongo is a subset (no joins, weaker migrate) |
| Vercel serverless connections | Pooled `-pooler.neon.tech` + `DIRECT_URL` | Driver pooling; still watch connection storms |
| Preview isolation | **Database branching** per Vercel preview | Separate cluster/DB per env (clumsier) |
| Scale-to-zero / idle cost | Neon compute scales to zero | Atlas M0 is free but does not scale compute the same way |
| Portability | Any Postgres later (RDS, Cloud SQL) | Rewrite data layer to leave Atlas |
| Compliance story for finance | Rows, constraints, SQL audit queries | Doable with validation + transactions; more app discipline |

**What Mongo would get right:** `Extraction.payloadJson` and `ActionPlan.payloadJson` are document-shaped. Agent output schemas will churn. Atlas Search is nice for “find this fattura text.”

**Why that is not enough:** those payloads are already modeled as `Json`/`JSONB` on Postgres. We do not need a second database in Phase 1 to store JSON. Embedding budget lines or ledger movements inside a parent document would violate Mongo’s own embed-vs-reference rule (unbounded children, independent query, 16MB risk). Referencing them recreates SQL tables without SQL guarantees.

**Hybrid (Neon + Mongo)** — Neon for money, Mongo for documents — adds ops cost and dual transactions for no Phase 1 gain. Revisit only if we add a large unstructured corpus (thousands of PDFs with Atlas Vector Search) that Neon `pgvector` cannot cover.

**Recommendation: Neon only.**

Prisma setup:

```
DATABASE_URL=postgresql://...@ep-xxx-pooler.eu-central-1.aws.neon.tech/neondb?sslmode=require
DIRECT_URL=postgresql://...@ep-xxx.eu-central-1.aws.neon.tech/neondb?sslmode=require
```

`schema.prisma` `datasource.db.url` = `DATABASE_URL`; `directUrl` = `DIRECT_URL`. Prefer the Neon serverless adapter for transactions on Vercel (`@prisma/adapter-neon` + WebSockets). Local Docker Postgres remains valid for offline tests.

### 18.4 Decision

| Layer | Choice | Why |
| --- | --- | --- |
| Email | **Resend** | Inbound fatture + future mail; Vercel-native; thin webhook |
| Host | **Vercel** | Next.js, previews, Blob, Clerk; keep OpenRouter for models |
| Database | **Neon** | Relational integrity for money; branching; JSONB for agent payloads |
| Not chosen | **MongoDB** | Wrong primary model for ledgers/budgets; JSON already fits Neon |
