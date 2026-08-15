# AI-Native Finance MVP (Org + Budgets) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a Next.js app where a finance team can model a corporation, create/enter/approve budgets (one legal entity per version), import CSV/PDF mastrini and fatture, receive invoices from registered senders, and review Strands agent proposals—aligned to `docs/superpowers/specs/2026-08-15-ai-native-finance-design.md`.

**Architecture:** Next.js App Router + Prisma/PostgreSQL + Clerk + Amazon Strands Graph (extractor → planner) over OpenRouter. Agents only write proposals. Humans apply. Approved/locked budgets are immutable.

**Tech Stack:** Next.js **16.3.x** (pin 16.3.1) + React 19 on **Node 24.x LTS** / **Vercel**, TypeScript, Prisma + **Neon** Postgres, Clerk, Zod, Tailwind CSS, Vitest, `@strands-agents/sdk@^1.13.0` (TypeScript only), `openai`, OpenRouter, **Resend** inbound, Vercel Blob.

## Global Constraints

- Follow the design spec Phase 1 only (no live GL, forecasting, or capital allocation UI).
- Money stored as integer minor units; display via shared `formatMoney`.
- Default reporting currency **EUR**; USD allowed.
- One `legalEntityId` per `BudgetVersion`.
- AI never transitions budget status and never sets a document to `applied`.
- Extractor model: `openai/gpt-5.6-luna` with `reasoning.effort: "high"`.
- Planner model: `x-ai/grok-4.6` (Grok 4.6) unless `PLANNER_MODEL_ID` is set.
- Agents: **Strands TypeScript only** (`@strands-agents/sdk@^1.13.0`). No Python `strands-agents`.
- LLM calls go through `createOpenRouterModel`; no direct provider SDKs except Strands `OpenAIModel`.
- Exhaustive `switch` on budget status, document status, document kind, and roles (`never` default).
- No inline imports.
- Host **Vercel**, app **Next.js 16.3.x** (not 15), DB **Neon**, email **Resend**. Do not introduce MongoDB.
- Node.js **24.x** (`engines.node`: `24.x`, `.nvmrc` = `24`). Clerk lives in `src/proxy.ts` (`clerkMiddleware`), not `middleware.ts`.
- Always `await cookies()`, `headers()`, and `params`. Do not use `next lint` (removed in 16); use ESLint.
- Inbound webhook is thin: verify, persist, 202. Run the Strands graph asynchronously.
- Env: `DATABASE_URL` (Neon pooled), `DIRECT_URL` (Neon unpooled), `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `OPENROUTER_API_KEY` (optional), `EXTRACTOR_MODEL_ID`, `PLANNER_MODEL_ID`, `RESEND_API_KEY`, `RESEND_WEBHOOK_SECRET`, `BLOB_READ_WRITE_TOKEN`.

---

## File structure (create)

```
apps/web/                          # or repo root if single package — use repo root
  package.json
  prisma/schema.prisma
  prisma/seed.ts
  src/
    app/
      layout.tsx
      page.tsx
      onboarding/page.tsx
      org/page.tsx
      org/accounts/page.tsx
      org/members/page.tsx
      budgets/page.tsx
      budgets/new/page.tsx
      budgets/[id]/page.tsx
      documents/page.tsx
      documents/[id]/page.tsx
      settings/senders/page.tsx
      approvals/page.tsx
      api/inbound/email/route.ts
      api/documents/upload/route.ts
    components/
      org/EntityTree.tsx
      org/AccountTable.tsx
      budgets/BudgetGrid.tsx
      budgets/BudgetStatusBadge.tsx
      budgets/SubmitBar.tsx
      documents/DocumentDropzone.tsx
      documents/ExtractionReview.tsx
      documents/ActionPlanReview.tsx
      senders/SenderTable.tsx
    lib/
      db.ts
      money.ts
      auth.ts
      audit.ts
      permissions.ts
      budget-state.ts
      document-state.ts
      csv-budget.ts
      csv-mastrino.ts
      pdf-text.ts
    server/
      org-service.ts
      budget-service.ts
      approval-service.ts
      document-service.ts
      allowlist-service.ts
      inbound-email-service.ts
      invoice-service.ts
      ledger-service.ts
      storage.ts
    agents/
      openrouter-model.ts
      schemas.ts
      extractor-agent.ts
      planner-agent.ts
      document-graph.ts
      tools/propose-actions.ts
    types/
      finance.ts
  tests/
    unit/money.test.ts
    unit/budget-state.test.ts
    unit/permissions.test.ts
    unit/csv-mastrino.test.ts
    unit/document-state.test.ts
    unit/allowlist.test.ts
    integration/budget-service.test.ts
    integration/document-graph.test.ts
```

---

### Task 1: Scaffold Next.js app and tooling

**Files:**
- Create: `package.json`, `tsconfig.json`, `next.config.ts`, `tailwind.config.ts`, `postcss.config.mjs`, `vitest.config.ts`, `src/app/layout.tsx`, `src/app/page.tsx`, `.env.example`, `.nvmrc`, `README.md`
- Test: `tests/unit/money.test.ts` (added in Task 2; scaffold must run `npm test` empty or with placeholder)

**Interfaces:**
- Produces: runnable `npm run dev`, `npm test`, TypeScript strict mode

- [ ] **Step 1: Create Next.js TypeScript app in repo root**

```bash
cd /workspace
npx create-next-app@16.3.1 . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --yes
```

If the directory is not empty, scaffold into a temp folder and move files, preserving `docs/` and `.git`.

- [ ] **Step 2: Add dependencies**

```bash
npm install @prisma/client zod @clerk/nextjs @strands-agents/sdk@^1.13.0 openai pdf-parse resend @vercel/blob
npm install -D prisma vitest @vitejs/plugin-react jsdom @testing-library/react tsx
```

- [ ] **Step 3: Add scripts to `package.json`**

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "prisma generate && next build",
    "start": "next start",
    "test": "vitest run",
    "test:watch": "vitest",
    "db:push": "prisma db push",
    "db:seed": "tsx prisma/seed.ts",
    "lint": "eslint ."
  },
  "engines": {
    "node": "24.x"
  }
}
```

Write `.nvmrc` (and `.node-version`) containing:

```
24
```

- [ ] **Step 4: Write `.env.example`**

```bash
# Neon: pooled for the app, unpooled for prisma migrate
DATABASE_URL="postgresql://USER:PASS@ep-xxx-pooler.eu-central-1.aws.neon.tech/neondb?sslmode=require"
DIRECT_URL="postgresql://USER:PASS@ep-xxx.eu-central-1.aws.neon.tech/neondb?sslmode=require"
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
OPENROUTER_API_KEY=
EXTRACTOR_MODEL_ID="openai/gpt-5.6-luna"
PLANNER_MODEL_ID="x-ai/grok-4.6"
RESEND_API_KEY=
RESEND_WEBHOOK_SECRET=
BLOB_READ_WRITE_TOKEN=
```

- [ ] **Step 5: Replace root `README.md` with project overview**

Include: what Phase 1 does, how to run Postgres, env vars, `npm run dev`, link to design spec and this plan.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "chore: scaffold Next.js finance app tooling"
```

---

### Task 2: Money helpers and shared types

**Files:**
- Create: `src/types/finance.ts`, `src/lib/money.ts`, `tests/unit/money.test.ts`

**Interfaces:**
- Produces:
  - `formatMoney(minorUnits: number, currency: string): string`
  - `parseMoneyToMinor(input: string): number` (throws on invalid)
  - types: `BudgetStatus`, `OrgRole`, `AccountType`

- [ ] **Step 1: Write failing tests**

```typescript
// tests/unit/money.test.ts
import { describe, expect, it } from "vitest";
import { formatMoney, parseMoneyToMinor } from "@/lib/money";

describe("money", () => {
  it("formats USD cents", () => {
    expect(formatMoney(250000, "USD")).toBe("$2,500.00");
  });

  it("parses dollar strings to minor units", () => {
    expect(parseMoneyToMinor("2,500.00")).toBe(250000);
    expect(parseMoneyToMinor("10")).toBe(1000);
  });

  it("rejects invalid input", () => {
    expect(() => parseMoneyToMinor("abc")).toThrow();
  });
});
```

- [ ] **Step 2: Run test — expect FAIL (module missing)**

```bash
npm test -- tests/unit/money.test.ts
```

- [ ] **Step 3: Implement types and money**

```typescript
// src/types/finance.ts
export type OrgRole = "owner" | "finance_admin" | "budget_owner" | "viewer";
export type BudgetStatus = "draft" | "submitted" | "approved" | "locked" | "archived";
export type AccountType = "expense" | "revenue" | "other";
export type LineProvenance = "manual" | "import" | "ai_draft";
export type DocumentKind = "mastrino" | "invoice" | "unknown";
export type DocumentSource = "upload" | "email";
export type DocumentStatus =
  | "received"
  | "extracting"
  | "extracted"
  | "planned"
  | "needs_review"
  | "applied"
  | "rejected"
  | "failed";
export type SenderStatus = "pending" | "active" | "revoked";
export type AgentRole = "extractor" | "planner";

export type BudgetStatusEvent =
  | { type: "submit" }
  | { type: "approve" }
  | { type: "reject" }
  | { type: "lock" }
  | { type: "archive" };
```

```typescript
// src/lib/money.ts
export function formatMoney(minorUnits: number, currency: string): string {
  return new Intl.NumberFormat("en-US", { style: "currency", currency }).format(
    minorUnits / 100,
  );
}

export function parseMoneyToMinor(input: string): number {
  const cleaned = input.replace(/,/g, "").trim();
  if (!/^-?\d+(\.\d{1,2})?$/.test(cleaned)) {
    throw new Error(`Invalid money amount: ${input}`);
  }
  const [whole, frac = ""] = cleaned.split(".");
  const fracPadded = (frac + "00").slice(0, 2);
  const sign = whole.startsWith("-") ? -1 : 1;
  const absWhole = whole.replace("-", "");
  return sign * (Number(absWhole) * 100 + Number(fracPadded));
}
```

- [ ] **Step 4: Run tests — expect PASS**

```bash
npm test -- tests/unit/money.test.ts
```

- [ ] **Step 5: Commit**

```bash
git add src/types/finance.ts src/lib/money.ts tests/unit/money.test.ts
git commit -m "feat: add money helpers and finance types"
```

---

### Task 3: Budget state machine

**Files:**
- Create: `src/lib/budget-state.ts`, `tests/unit/budget-state.test.ts`

**Interfaces:**
- Produces: `transitionBudgetStatus(current: BudgetStatus, event: BudgetStatusEvent): BudgetStatus`
- Throws on illegal transitions

- [ ] **Step 1: Write failing tests**

```typescript
import { describe, expect, it } from "vitest";
import { transitionBudgetStatus } from "@/lib/budget-state";

describe("transitionBudgetStatus", () => {
  it("draft -> submitted on submit", () => {
    expect(transitionBudgetStatus("draft", { type: "submit" })).toBe("submitted");
  });

  it("submitted -> approved on approve", () => {
    expect(transitionBudgetStatus("submitted", { type: "approve" })).toBe("approved");
  });

  it("submitted -> draft on reject", () => {
    expect(transitionBudgetStatus("submitted", { type: "reject" })).toBe("draft");
  });

  it("approved -> locked on lock", () => {
    expect(transitionBudgetStatus("approved", { type: "lock" })).toBe("locked");
  });

  it("rejects edits path from locked via submit", () => {
    expect(() => transitionBudgetStatus("locked", { type: "submit" })).toThrow();
  });
});
```

- [ ] **Step 2: Run — expect FAIL**

- [ ] **Step 3: Implement**

```typescript
import type { BudgetStatus, BudgetStatusEvent } from "@/types/finance";

export function transitionBudgetStatus(
  current: BudgetStatus,
  event: BudgetStatusEvent,
): BudgetStatus {
  switch (current) {
    case "draft":
      if (event.type === "submit") return "submitted";
      if (event.type === "archive") return "archived";
      break;
    case "submitted":
      if (event.type === "approve") return "approved";
      if (event.type === "reject") return "draft";
      if (event.type === "archive") return "archived";
      break;
    case "approved":
      if (event.type === "lock") return "locked";
      if (event.type === "archive") return "archived";
      break;
    case "locked":
      if (event.type === "archive") return "archived";
      break;
    case "archived":
      break;
    default: {
      const _exhaustive: never = current;
      return _exhaustive;
    }
  }
  throw new Error(`Illegal transition: ${current} + ${event.type}`);
}
```

- [ ] **Step 4: Run — expect PASS; commit**

```bash
git add src/lib/budget-state.ts tests/unit/budget-state.test.ts
git commit -m "feat: add budget status state machine"
```

---

### Task 4: Prisma schema and database client

**Files:**
- Create: `prisma/schema.prisma`, `src/lib/db.ts`, `prisma/seed.ts`
- Modify: `.env` (local, not committed)

**Interfaces:**
- Produces: Prisma models matching design §6; `db` singleton

- [ ] **Step 1: Write `prisma/schema.prisma`**

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}

enum OrgRole {
  owner
  finance_admin
  budget_owner
  viewer
}

enum BudgetStatus {
  draft
  submitted
  approved
  locked
  archived
}

enum AccountType {
  expense
  revenue
  other
}

enum LineProvenance {
  manual
  import
  ai_draft
}

enum DocumentKind {
  mastrino
  invoice
  unknown
}

enum DocumentSource {
  upload
  email
}

enum DocumentStatus {
  received
  extracting
  extracted
  planned
  needs_review
  applied
  rejected
  failed
}

enum SenderStatus {
  pending
  active
  revoked
}

enum SenderAllowedKind {
  invoice
  mastrino
  any
}

model Organization {
  id                String   @id @default(cuid())
  name              String
  reportingCurrency String   @default("EUR")
  inboundSlug       String   @unique
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt

  legalEntities LegalEntity[]
  memberships   Membership[]
  accounts      Account[]
  fiscalYears   FiscalYear[]
  budgets       BudgetVersion[]
  senders       InboundSender[]
  documents     SourceDocument[]
  invoices      Invoice[]
  ledgerEntries LedgerEntry[]
  auditEvents   AuditEvent[]
  aiRuns        AiAssistRun[]
}

model LegalEntity {
  id             String   @id @default(cuid())
  organizationId String
  name           String
  code           String
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id])
  departments  Department[]
  budgets      BudgetVersion[]
  senders      InboundSender[]
  documents    SourceDocument[]
  invoices     Invoice[]
  ledgerEntries LedgerEntry[]

  @@unique([organizationId, code])
}

model Department {
  id            String @id @default(cuid())
  legalEntityId String
  name          String
  code          String

  legalEntity LegalEntity  @relation(fields: [legalEntityId], references: [id])
  costCenters CostCenter[]

  @@unique([legalEntityId, code])
}

model CostCenter {
  id           String @id @default(cuid())
  departmentId String
  name         String
  code         String

  department Department   @relation(fields: [departmentId], references: [id])
  lines      BudgetLine[]

  @@unique([departmentId, code])
}

model Membership {
  id             String  @id @default(cuid())
  organizationId String
  clerkUserId    String
  email          String
  role           OrgRole
  costCenterIds  String[] @default([])

  organization Organization @relation(fields: [organizationId], references: [id])

  @@unique([organizationId, clerkUserId])
}

model Account {
  id             String      @id @default(cuid())
  organizationId String
  code           String
  name           String
  type           AccountType

  organization Organization @relation(fields: [organizationId], references: [id])
  lines        BudgetLine[]

  @@unique([organizationId, code])
}

model FiscalYear {
  id             String @id @default(cuid())
  organizationId String
  name           String
  startDate      DateTime
  endDate        DateTime

  organization Organization   @relation(fields: [organizationId], references: [id])
  periods      FiscalPeriod[]
}

model FiscalPeriod {
  id           String @id @default(cuid())
  fiscalYearId String
  name         String
  startDate    DateTime
  endDate      DateTime

  fiscalYear FiscalYear      @relation(fields: [fiscalYearId], references: [id])
  budgets    BudgetVersion[]
}

model BudgetVersion {
  id                  String       @id @default(cuid())
  organizationId      String
  legalEntityId       String
  fiscalPeriodId      String
  name                String
  status              BudgetStatus @default(draft)
  supersedesVersionId String?
  createdByUserId     String
  createdAt           DateTime     @default(now())
  updatedAt           DateTime     @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id])
  legalEntity  LegalEntity  @relation(fields: [legalEntityId], references: [id])
  fiscalPeriod FiscalPeriod @relation(fields: [fiscalPeriodId], references: [id])
  lines        BudgetLine[]
}

model BudgetLine {
  id            String         @id @default(cuid())
  budgetId      String
  accountId     String
  costCenterId  String
  amountMinor   Int
  notes         String?
  provenance    LineProvenance @default(manual)

  budget     BudgetVersion @relation(fields: [budgetId], references: [id], onDelete: Cascade)
  account    Account       @relation(fields: [accountId], references: [id])
  costCenter CostCenter    @relation(fields: [costCenterId], references: [id])

  @@unique([budgetId, accountId, costCenterId])
}

model AuditEvent {
  id             String   @id @default(cuid())
  organizationId String
  actorUserId    String
  action         String
  entityType     String
  entityId       String
  beforeJson     Json?
  afterJson      Json?
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id])
}

model AiAssistRun {
  id             String   @id @default(cuid())
  organizationId String
  actorUserId    String
  kind           String
  model          String
  promptHash     String
  outcome        String
  costUsdMicros  Int?
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id])
}

model InboundSender {
  id             String            @id @default(cuid())
  organizationId String
  email          String
  displayName    String?
  status         SenderStatus      @default(pending)
  allowedKind    SenderAllowedKind @default(any)
  legalEntityId  String?
  createdAt      DateTime          @default(now())

  organization Organization @relation(fields: [organizationId], references: [id])
  legalEntity  LegalEntity? @relation(fields: [legalEntityId], references: [id])

  @@unique([organizationId, email])
}

model SourceDocument {
  id             String         @id @default(cuid())
  organizationId String
  legalEntityId  String?
  kind           DocumentKind   @default(unknown)
  source         DocumentSource
  status         DocumentStatus @default(received)
  fileName       String
  mimeType       String
  sha256         String
  storageKey     String
  fromEmail      String?
  messageId      String?
  createdAt      DateTime       @default(now())

  organization Organization @relation(fields: [organizationId], references: [id])
  legalEntity  LegalEntity? @relation(fields: [legalEntityId], references: [id])
  extractions  Extraction[]
  plans        ActionPlan[]
}

model Extraction {
  id             String   @id @default(cuid())
  documentId     String
  schemaVersion  String
  payloadJson    Json
  model          String
  costUsdMicros  Int?
  createdAt      DateTime @default(now())

  document SourceDocument @relation(fields: [documentId], references: [id], onDelete: Cascade)
}

model ActionPlan {
  id            String   @id @default(cuid())
  documentId    String
  payloadJson   Json
  model         String
  status        String   @default("proposed")
  createdAt     DateTime @default(now())

  document SourceDocument @relation(fields: [documentId], references: [id], onDelete: Cascade)
}

model Invoice {
  id             String   @id @default(cuid())
  organizationId String
  legalEntityId  String
  documentId     String?
  number         String
  issuedOn       DateTime
  counterparty   String
  vatNumber      String?
  totalMinor     Int
  taxMinor       Int
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id])
  legalEntity  LegalEntity  @relation(fields: [legalEntityId], references: [id])
}

model LedgerEntry {
  id             String   @id @default(cuid())
  organizationId String
  legalEntityId  String
  documentId     String?
  accountId      String?
  accountCode    String
  bookedOn       DateTime
  description    String
  debitMinor     Int      @default(0)
  creditMinor    Int      @default(0)
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id])
  legalEntity  LegalEntity  @relation(fields: [legalEntityId], references: [id])
}
```

- [ ] **Step 2: Add `src/lib/db.ts`**

```typescript
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const db = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = db;
```

- [ ] **Step 3: Point Prisma at Neon (or local Postgres) and push schema**

Production/preview: Neon console → create project in `eu-central-1` → copy pooled `DATABASE_URL` and unpooled `DIRECT_URL`.

Local fallback if Neon is unavailable:

```bash
docker run -d --name raindrop-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=raindrop_finance -p 5432:5432 postgres:16
```

```bash
npx prisma generate
npx prisma db push
```

- [ ] **Step 4: Seed demo org (entities, accounts, FY periods)** in `prisma/seed.ts` — include at least 2 departments, 3 cost centers, 8 expense accounts, 4 quarterly periods.

- [ ] **Step 5: Commit**

```bash
git add prisma src/lib/db.ts
git commit -m "feat: add Prisma schema for org and budgets"
```

---

### Task 5: Permissions and audit helpers

**Files:**
- Create: `src/lib/permissions.ts`, `src/lib/audit.ts`, `tests/unit/permissions.test.ts`

**Interfaces:**
- Produces:
  - `canManageOrg(role): boolean`
  - `canApproveBudget(role): boolean`
  - `canEditBudget(role, membershipCostCenterIds, lineCostCenterId, status): boolean`
  - `writeAudit(args): Promise<void>`

- [ ] **Step 1: Tests for permissions** — budget_owner can edit draft lines only for assigned cost centers; viewer cannot; finance_admin can approve; locked budgets deny all edits.

- [ ] **Step 2: Implement permissions with exhaustive role switches**

- [ ] **Step 3: Implement `writeAudit` wrapping `db.auditEvent.create`**

- [ ] **Step 4: Commit**

```bash
git commit -m "feat: add RBAC helpers and audit writer"
```

---

### Task 6: Org service + onboarding UI

**Files:**
- Create: `src/server/org-service.ts`, `src/app/onboarding/page.tsx`, `src/app/org/page.tsx`, `src/app/org/accounts/page.tsx`, `src/app/org/members/page.tsx`, `src/components/org/EntityTree.tsx`, `src/components/org/AccountTable.tsx`
- Modify: `src/app/layout.tsx` (ClerkProvider), `src/proxy.ts`

**Interfaces:**
- Produces:
  - `createOrganization({ name, currency, ownerClerkUserId, email })`
  - `addLegalEntity`, `addDepartment`, `addCostCenter`
  - `upsertAccount`, `inviteOrUpdateMembership`

- [ ] **Step 1: Wire Clerk in `src/proxy.ts` (Next 16 Node proxy, not `middleware.ts`)**

```typescript
import { clerkMiddleware } from "@clerk/nextjs/server";

export default clerkMiddleware();

export const config = {
  matcher: [
    "/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)",
    "/(api|trpc)(.*)",
  ],
};
```

- [ ] **Step 2: Implement org-service mutations with Zod input schemas + audit**

- [ ] **Step 3: Onboarding page creates org and redirects to `/org`**

- [ ] **Step 4: `/org` renders entity tree; forms to add entity/department/cost center**

- [ ] **Step 5: `/org/accounts` CRUD table**

- [ ] **Step 6: Manual smoke: create Acme Corp → 1 entity → 2 depts → 3 CCs → 5 accounts**

- [ ] **Step 7: Commit**

```bash
git commit -m "feat: corporate management onboarding and org admin"
```

---

### Task 7: Budget service — create and edit lines

**Files:**
- Create: `src/server/budget-service.ts`, `tests/integration/budget-service.test.ts`
- Create: `src/app/budgets/page.tsx`, `src/app/budgets/new/page.tsx`, `src/app/budgets/[id]/page.tsx`, `src/components/budgets/BudgetGrid.tsx`, `src/components/budgets/BudgetStatusBadge.tsx`, `src/components/budgets/SubmitBar.tsx`

**Interfaces:**
- Produces:
  - `createBudgetVersion(input): BudgetVersion`
  - `upsertBudgetLine(input): BudgetLine` — rejects if status ∉ {draft}
  - `replaceBudgetLinesFromImport(budgetId, rows)`
  - `getBudgetWithLines(budgetId)`

- [ ] **Step 1: Integration test — create draft, upsert line, refuse upsert when approved**

Use Prisma test DB or transactional rollback pattern.

- [ ] **Step 2: Implement service using `transitionBudgetStatus` only via approval-service (this task: create/edit only)**

Enforce immutability:

```typescript
if (budget.status !== "draft") {
  throw new Error("Only draft budgets can be edited");
}
```

- [ ] **Step 3: Build BudgetGrid** — editable amount cells, account/cost-center selectors, totals by cost center and grand total using `formatMoney`.

- [ ] **Step 4: List + create pages wired to fiscal periods and legal entities from seed/org data**

- [ ] **Step 5: Commit**

```bash
git commit -m "feat: create and enter budget line items"
```

---

### Task 8: Approval workflow

**Files:**
- Create: `src/server/approval-service.ts`, `src/app/approvals/page.tsx`
- Modify: `src/components/budgets/SubmitBar.tsx`

**Interfaces:**
- Produces:
  - `submitBudget(budgetId, actor)`
  - `approveBudget(budgetId, actor)`
  - `rejectBudget(budgetId, actor, comment)`
  - `lockBudget(budgetId, actor)`
  - `cloneBudgetAsDraft(approvedBudgetId, actor)` for revisions

- [ ] **Step 1: Tests — submit/approve/reject/lock; clone copies lines and sets `supersedesVersionId`**

- [ ] **Step 2: Implement with permission checks + audit on each transition**

- [ ] **Step 3: Approvals inbox lists `submitted` budgets for finance_admin/owner**

- [ ] **Step 4: Commit**

```bash
git commit -m "feat: budget submit, approve, reject, and lock workflow"
```

---

### Task 9: OpenRouter model factory + Strands extractor/planner stubs

**Files:**
- Create: `src/agents/openrouter-model.ts`, `src/agents/schemas.ts`, `tests/unit/openrouter-model.test.ts`

**Interfaces:**
- Produces:
  - `createOpenRouterModel(role: "extractor" | "planner"): OpenAIModel`
  - Zod schemas: `MastrinoExtractionSchema`, `InvoiceExtractionSchema`, `ActionPlanSchema`
  - If `OPENROUTER_API_KEY` is unset, `isLlmEnabled()` is false (callers use fixtures)

- [ ] **Step 1: Write failing test that extractor model id defaults to `openai/gpt-5.6-luna` and planner to `x-ai/grok-4.6`**

```typescript
import { describe, expect, it } from "vitest";
import { resolveModelConfig } from "@/agents/openrouter-model";

describe("resolveModelConfig", () => {
  it("uses Luna high for extractor", () => {
    const cfg = resolveModelConfig("extractor", {});
    expect(cfg.modelId).toBe("openai/gpt-5.6-luna");
    expect(cfg.params).toEqual({ reasoning: { effort: "high" } });
    expect(cfg.baseURL).toBe("https://openrouter.ai/api/v1");
  });

  it("uses Grok 4.6 for planner", () => {
    const cfg = resolveModelConfig("planner", {});
    expect(cfg.modelId).toBe("x-ai/grok-4.6");
  });
});
```

- [ ] **Step 2: Run — expect FAIL**

- [ ] **Step 3: Implement**

```typescript
import { OpenAIModel } from "@strands-agents/sdk/models/openai";
import type { AgentRole } from "@/types/finance";

export type ModelConfig = {
  modelId: string;
  baseURL: string;
  params: Record<string, unknown>;
};

export function resolveModelConfig(
  role: AgentRole,
  env: NodeJS.Dict<string>,
): ModelConfig {
  switch (role) {
    case "extractor":
      return {
        modelId: env.EXTRACTOR_MODEL_ID ?? "openai/gpt-5.6-luna",
        baseURL: "https://openrouter.ai/api/v1",
        params: { reasoning: { effort: "high" } },
      };
    case "planner":
      return {
        modelId: env.PLANNER_MODEL_ID ?? "x-ai/grok-4.6",
        baseURL: "https://openrouter.ai/api/v1",
        params: { reasoning: { effort: "high" } },
      };
    default: {
      const _exhaustive: never = role;
      return _exhaustive;
    }
  }
}

export function isLlmEnabled(env: NodeJS.Dict<string> = process.env): boolean {
  return Boolean(env.OPENROUTER_API_KEY);
}

export function createOpenRouterModel(role: AgentRole): OpenAIModel {
  const cfg = resolveModelConfig(role, process.env);
  return new OpenAIModel({
    api: "chat",
    apiKey: process.env.OPENROUTER_API_KEY ?? "missing",
    clientConfig: { baseURL: cfg.baseURL },
    modelId: cfg.modelId,
    params: cfg.params,
  });
}
```

Add `export type AgentRole = "extractor" | "planner"` to `src/types/finance.ts`.

- [ ] **Step 4: Add Zod schemas in `src/agents/schemas.ts`** — `MastrinoExtractionSchema` (movements with accountCode, bookedOn, description, debitMinor, creditMinor, citation), `InvoiceExtractionSchema` (number, issuedOn, counterparty, vatNumber, lines, totalMinor, taxMinor), `ActionPlanSchema` (actions discriminated union: `propose_ledger_entries` | `propose_invoice` | `propose_budget_lines` | `propose_new_account` | `flag_exception` | `request_human_review`).

- [ ] **Step 5: Run tests — expect PASS; commit**

```bash
git add src/agents src/types/finance.ts tests/unit/openrouter-model.test.ts
git commit -m "feat: OpenRouter model factory for Strands extractor and planner"
```

---

### Task 10: CSV import for budget lines

**Files:**
- Modify: `src/server/budget-service.ts`, `src/components/budgets/BudgetGrid.tsx`
- Create: `src/lib/csv-budget.ts`, `tests/unit/csv-budget.test.ts`

**Interfaces:**
- CSV columns: `account_code,cost_center_code,amount,notes`
- Produces: `parseBudgetCsv(text): ParsedRow[]`

- [ ] **Step 1: Unit tests for happy path + unknown account code error**

- [ ] **Step 2: Implement parser + import action that maps codes → ids and upserts lines**

- [ ] **Step 3: File input on budget editor**

- [ ] **Step 4: Commit**

```bash
git commit -m "feat: CSV import for budget lines"
```

---

### Task 11: Document state machine + storage + upload

**Files:**
- Create: `src/lib/document-state.ts`, `src/server/storage.ts`, `src/server/document-service.ts`, `src/app/documents/page.tsx`, `src/app/api/documents/upload/route.ts`, `src/components/documents/DocumentDropzone.tsx`, `tests/unit/document-state.test.ts`

**Interfaces:**
- Produces:
  - `transitionDocumentStatus(current, event): DocumentStatus`
  - `putObject({ bytes, mime, fileName }): { storageKey, sha256 }`
  - `createUploadedDocument({ orgId, kind?, file, actor })`

- [ ] **Step 1: Tests — received→extracting→extracted→planned→needs_review; reject from needs_review; apply only from needs_review; illegal apply from received throws**

- [ ] **Step 2: Implement exhaustive switch in `document-state.ts`**

- [ ] **Step 3: `storage.ts` writes to local `tmp/blobs` in test/dev and `@vercel/blob` when `BLOB_READ_WRITE_TOKEN` exists**

- [ ] **Step 4: Upload route accepts `application/pdf`, `text/csv`, `text/plain`; max 15MB; creates `SourceDocument`**

- [ ] **Step 5: `/documents` dropzone labeled Mastrini / Fatture**

- [ ] **Step 6: Commit**

```bash
git commit -m "feat: document upload and status machine"
```

---

### Task 12: CSV/PDF mastrino parsers

**Files:**
- Create: `src/lib/csv-mastrino.ts`, `src/lib/pdf-text.ts`, `tests/unit/csv-mastrino.test.ts`
- Fixture: `tests/fixtures/mastrino-sample.csv`

**Interfaces:**
- Produces:
  - `parseMastrinoCsv(text): MastrinoRow[]`
  - `extractPdfText(bytes): string`
- CSV headers (IT or EN): `conto|account_code`, `data|date`, `descrizione|description`, `dare|debit`, `avere|credit`

- [ ] **Step 1: Write fixture and failing tests**

```csv
conto,data,descrizione,dare,avere
6100,2026-01-15,Cancelleria,120.00,0
```

```typescript
import { parseMastrinoCsv } from "@/lib/csv-mastrino";

it("parses Italian debit/credit columns to minor units", () => {
  const rows = parseMastrinoCsv(sample);
  expect(rows[0]).toMatchObject({
    accountCode: "6100",
    debitMinor: 12000,
    creditMinor: 0,
  });
});
```

- [ ] **Step 2: Implement parser using `parseMoneyToMinor`; reject rows missing both dare and avere**

- [ ] **Step 3: `extractPdfText` wraps `pdf-parse`; empty text is allowed (extractor will use filename + stub)**

- [ ] **Step 4: Commit**

```bash
git commit -m "feat: parse mastrini from CSV and PDF text"
```

---

### Task 13: Censimento mittenti + inbound email

**Files:**
- Create: `src/server/allowlist-service.ts`, `src/server/inbound-email-service.ts`, `src/app/settings/senders/page.tsx`, `src/app/api/inbound/email/route.ts`, `src/components/senders/SenderTable.tsx`, `tests/unit/allowlist.test.ts`

**Interfaces:**
- Produces:
  - `upsertSender({ orgId, email, allowedKind, legalEntityId? })`
  - `activateSender`, `revokeSender`
  - `isAllowedSender(orgId, email): boolean` — true only if status `active`
  - `handleInboundWebhook(request)` — verify Resend/Svix signature; fetch full email; reject unknown From; store attachments as `SourceDocument` with `source=email`; return 202 without running agents

- [ ] **Step 1: Tests — pending sender cannot ingest; active can; revoked cannot; email normalized to lowercase**

- [ ] **Step 2: Implement allowlist service + audit**

- [ ] **Step 3: Implement Resend inbound (metadata webhook + fetch). Do not trust attachments on the webhook body.**

```typescript
import { Resend } from "resend";
import { NextResponse } from "next/server";

export const maxDuration = 30;

export async function POST(request: Request) {
  const payload = await request.text();
  const resend = new Resend(process.env.RESEND_API_KEY);
  const event = resend.webhooks.verify({
    payload,
    headers: {
      id: request.headers.get("svix-id") ?? "",
      timestamp: request.headers.get("svix-timestamp") ?? "",
      signature: request.headers.get("svix-signature") ?? "",
    },
    webhookSecret: process.env.RESEND_WEBHOOK_SECRET ?? "",
  });
  if (event.type !== "email.received") {
    return NextResponse.json({ ok: true });
  }
  // Map event.data.to → Organization.inboundSlug. If From not active: rejected receipt, 202.
  // Else: const email = await resend.emails.receiving.get({ id: event.data.email_id });
  // Store pdf/csv attachments via putObject; create SourceDocument; enqueue graph; 202.
  return NextResponse.json({ accepted: true }, { status: 202 });
}
```

- [ ] **Step 4: Senders UI — add email, activate, revoke, show Resend receiving address (`inbox+{inboundSlug}@<resend-domain>`)**

- [ ] **Step 5: Commit**

```bash
git commit -m "feat: register inbound senders and ingest emailed invoices"
```

---

### Task 14: Strands Graph — extractor then planner

**Files:**
- Create: `src/agents/extractor-agent.ts`, `src/agents/planner-agent.ts`, `src/agents/document-graph.ts`, `src/agents/tools/propose-actions.ts`, `tests/integration/document-graph.test.ts`

**Interfaces:**
- Produces:
  - `runDocumentGraph(documentId): { extractionId, planId }`
  - Extractor: `Agent` with `createOpenRouterModel("extractor")` + `structuredOutputSchema` for mastrino or invoice
  - Planner: `Agent` with `createOpenRouterModel("planner")` + propose-only tools + `ActionPlanSchema`
  - Graph: `new Graph({ nodes: [extractor, planner], edges: [["extractor", "planner"]] })`

- [ ] **Step 1: Integration test with `isLlmEnabled() === false` uses fixture extraction + fixture plan; asserts no Invoice/LedgerEntry/BudgetLine rows are created**

- [ ] **Step 2: Implement propose tools — each tool appends to an in-memory plan array; none call Prisma write models except `Extraction` and `ActionPlan`**

```typescript
import { tool } from "@strands-agents/sdk";
import { z } from "zod";

export const proposeInvoiceTool = tool({
  name: "propose_invoice",
  description: "Propose an invoice record. Does not post it.",
  inputSchema: z.object({
    number: z.string(),
    issuedOn: z.string(),
    counterparty: z.string(),
    totalMinor: z.number().int(),
    taxMinor: z.number().int(),
  }),
  callback: (input) => JSON.stringify({ ok: true, action: "propose_invoice", input }),
});
```

Same pattern for `propose_ledger_entries`, `propose_budget_lines`, `propose_new_account`, `flag_exception`, `request_human_review`.

- [ ] **Step 3: Wire Graph invoke from `src/app/api/documents/process/route.ts` with `export const maxDuration = 300`. Upload and inbound email only enqueue (call this route or `after()`). Never invoke the graph inside the Resend webhook. Transition statuses via `document-state`. Persist `AiAssistRun` for both nodes.**

- [ ] **Step 4: Live path (key present): extractor prompt includes PDF/CSV text + org account codes. Planner prompt includes extraction JSON + open draft budgets + cost centers.**

- [ ] **Step 5: Commit**

```bash
git commit -m "feat: Strands graph extracts documents and plans propose-only actions"
```

---

### Task 15: Human apply — invoices, ledger, budget lines

**Files:**
- Create: `src/server/invoice-service.ts`, `src/server/ledger-service.ts`, `src/app/documents/[id]/page.tsx`, `src/components/documents/ExtractionReview.tsx`, `src/components/documents/ActionPlanReview.tsx`
- Modify: `src/app/approvals/page.tsx`

**Interfaces:**
- Produces:
  - `applyActionPlan(planId, actor)` — only `finance_admin`/`owner`; only from `needs_review`
  - `rejectActionPlan(planId, actor, comment)`
  - Apply of `propose_budget_lines` refuses unless target budget status is `draft`

- [ ] **Step 1: Tests — apply creates Invoice + LedgerEntry; apply budget lines on approved budget throws; reject leaves no finance rows**

- [ ] **Step 2: Implement services + review UI (source | extract | plan)**

- [ ] **Step 3: Approvals page also lists documents in `needs_review`**

- [ ] **Step 4: Commit**

```bash
git commit -m "feat: human apply of invoice and mastrino action plans"
```

---

### Task 16: README, seed, and smoke verification

**Files:**
- Modify: `README.md`, `prisma/seed.ts`

- [ ] **Step 1: Seed demo org (EUR), 1 entity, accounts, FY, draft budget, active sender `fornitori@example.com`, sample mastrino CSV**

- [ ] **Step 2: Document demo:** seed → sign in → create budget → upload mastrino → review plan → apply → email webhook with allowlisted From → submit/approve budget

- [ ] **Step 3: Run `npm run build` and `npm test` — fix failures**

- [ ] **Step 4: Manual checklist**

  - [ ] Create org structure
  - [ ] Create budget version for one legal entity
  - [ ] Enter lines manually + budget CSV
  - [ ] Upload mastrino CSV/PDF
  - [ ] Upload fattura PDF
  - [ ] Register/activate/revoke sender
  - [ ] Inbound email from unknown sender rejected
  - [ ] Inbound email from active sender creates document
  - [ ] Extractor + planner produce a reviewable plan
  - [ ] Apply / reject
  - [ ] Submit / approve / lock budget
  - [ ] Approved budget rejects edits

- [ ] **Step 5: Commit**

```bash
git commit -m "docs: finalize Phase 1 runbook with document ingest demo"
```

---

## Phase 2+ backlog (out of this plan)

- Treat applied mastrini as GL actuals; budget-vs-actual view.
- FatturaPA XML adapter on the same `SourceDocument` pipeline.
- SES/SNS inbound replacing Resend.
- Exception queue with AI variance narratives and finance sign-off.
- Continuous forecast scenarios.
- Capital allocation curves.

## Self-review

1. **Spec coverage:** Org, CoA, one-entity budgets, approval, CSV/PDF ingest, Resend inbound, Neon vs Mongo, Vercel host, OpenRouter, Strands Graph, human apply — Tasks 4–16 + spec §18.
2. **Placeholders:** Fixture LLM path is explicit when `OPENROUTER_API_KEY` is missing. No TBD.
3. **Type consistency:** `BudgetStatus`, `OrgRole`, `DocumentStatus`, `DocumentKind`, `AgentRole` shared from `src/types/finance.ts` and Prisma enums. Propose tools cannot call approve/lock/apply. Webhook never runs the graph inline.
