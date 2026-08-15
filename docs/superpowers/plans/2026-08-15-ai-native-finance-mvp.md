# AI-Native Finance MVP (Org + Budgets) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a Next.js app where a finance team can model a corporation and create, enter, submit, and approve budgets—with AI-assisted drafts and human-owned approvals—aligned to the Phase 1 design in `docs/superpowers/specs/2026-08-15-ai-native-finance-design.md`.

**Architecture:** Next.js App Router + Prisma/PostgreSQL domain services + Clerk auth + Vercel AI SDK for structured budget drafts. Mutations go through server actions with RBAC and audit logging. Approved/locked budget versions are immutable; revisions clone to new drafts.

**Tech Stack:** Next.js 15, TypeScript, Prisma, PostgreSQL, Clerk, Zod, Tailwind CSS, Vitest, Playwright (smoke), Vercel AI SDK / OpenAI.

## Global Constraints

- Follow the design spec Phase 1 only (no GL actuals, forecasting, or capital allocation UI).
- Money stored as integer minor units; display via shared `formatMoney`.
- AI never transitions budget status; only humans approve/lock.
- Exhaustive `switch` on budget status and roles (TypeScript `never` default).
- No inline imports.
- Env: `DATABASE_URL`, `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `OPENAI_API_KEY` (optional for AI).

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
      approvals/page.tsx
      api/ai/budget-draft/route.ts
    components/
      org/EntityTree.tsx
      org/AccountTable.tsx
      budgets/BudgetGrid.tsx
      budgets/BudgetStatusBadge.tsx
      budgets/AiAssistPanel.tsx
      budgets/SubmitBar.tsx
    lib/
      db.ts
      money.ts
      auth.ts
      audit.ts
      permissions.ts
      budget-state.ts
    server/
      org-service.ts
      budget-service.ts
      approval-service.ts
      ai-budget-assist.ts
    types/
      finance.ts
  tests/
    unit/money.test.ts
    unit/budget-state.test.ts
    unit/permissions.test.ts
    integration/budget-service.test.ts
```

---

### Task 1: Scaffold Next.js app and tooling

**Files:**
- Create: `package.json`, `tsconfig.json`, `next.config.ts`, `tailwind.config.ts`, `postcss.config.mjs`, `vitest.config.ts`, `src/app/layout.tsx`, `src/app/page.tsx`, `.env.example`, `README.md`
- Test: `tests/unit/money.test.ts` (added in Task 2; scaffold must run `npm test` empty or with placeholder)

**Interfaces:**
- Produces: runnable `npm run dev`, `npm test`, TypeScript strict mode

- [ ] **Step 1: Create Next.js TypeScript app in repo root**

```bash
cd /workspace
npx create-next-app@15 . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --turbopack --yes
```

If the directory is not empty, scaffold into a temp folder and move files, preserving `docs/` and `.git`.

- [ ] **Step 2: Add dependencies**

```bash
npm install @prisma/client zod clerk @clerk/nextjs ai @ai-sdk/openai decimal.js
npm install -D prisma vitest @vitejs/plugin-react jsdom @testing-library/react
```

- [ ] **Step 3: Add scripts to `package.json`**

```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "prisma generate && next build",
    "start": "next start",
    "test": "vitest run",
    "test:watch": "vitest",
    "db:push": "prisma db push",
    "db:seed": "tsx prisma/seed.ts",
    "lint": "next lint"
  }
}
```

- [ ] **Step 4: Write `.env.example`**

```bash
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/raindrop_finance?schema=public"
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
OPENAI_API_KEY=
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
  provider = "postgresql"
  url      = env("DATABASE_URL")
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

model Organization {
  id                String   @id @default(cuid())
  name              String
  reportingCurrency String   @default("USD")
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt

  legalEntities LegalEntity[]
  memberships   Membership[]
  accounts      Account[]
  fiscalYears   FiscalYear[]
  budgets       BudgetVersion[]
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
```

- [ ] **Step 2: Add `src/lib/db.ts`**

```typescript
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const db = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = db;
```

- [ ] **Step 3: Start Postgres (Docker) and push schema**

```bash
docker run -d --name raindrop-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=raindrop_finance -p 5432:5432 postgres:16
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
- Modify: `src/app/layout.tsx` (ClerkProvider), `src/middleware.ts`

**Interfaces:**
- Produces:
  - `createOrganization({ name, currency, ownerClerkUserId, email })`
  - `addLegalEntity`, `addDepartment`, `addCostCenter`
  - `upsertAccount`, `inviteOrUpdateMembership`

- [ ] **Step 1: Wire Clerk middleware protecting all routes except public**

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

### Task 9: AI budget draft assist

**Files:**
- Create: `src/server/ai-budget-assist.ts`, `src/app/api/ai/budget-draft/route.ts`, `src/components/budgets/AiAssistPanel.tsx`

**Interfaces:**
- Produces:
  - `proposeBudgetLines({ brief, accounts, costCenters, totalMinor?, currency }): ProposedLine[]`
  - API route returns proposals; client applies into draft grid only after user confirm
  - Logs `AiAssistRun` with outcome `proposed | accepted | discarded`

- [ ] **Step 1: Define Zod schema for structured output**

```typescript
const proposalSchema = z.object({
  lines: z.array(
    z.object({
      accountCode: z.string(),
      costCenterCode: z.string(),
      amountMinor: z.number().int().nonnegative(),
      notes: z.string().optional(),
    }),
  ),
  rationale: z.string(),
});
```

- [ ] **Step 2: Implement `proposeBudgetLines` with `@ai-sdk/openai` `generateObject`; if `OPENAI_API_KEY` missing, return deterministic stub proposals for local demos**

- [ ] **Step 3: AiAssistPanel — textarea brief, “Generate draft”, preview table, “Apply to budget” (sets provenance `ai_draft`)**

- [ ] **Step 4: Ensure apply is blocked when budget is not `draft`**

- [ ] **Step 5: Commit**

```bash
git commit -m "feat: AI-assisted budget line proposals with human apply"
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

### Task 11: README polish, seed demo path, and smoke verification

**Files:**
- Modify: `README.md`, `prisma/seed.ts`

- [ ] **Step 1: Document demo script:** seed → sign in → open seeded draft → AI assist → submit → approve

- [ ] **Step 2: Run `npm run build` and `npm test` — fix failures**

- [ ] **Step 3: Manual checklist**

  - [ ] Create org structure
  - [ ] Create budget version
  - [ ] Enter lines manually
  - [ ] Import CSV
  - [ ] AI propose + apply
  - [ ] Submit / approve / lock
  - [ ] Confirm approved budget rejects edits

- [ ] **Step 4: Commit**

```bash
git commit -m "docs: finalize Phase 1 runbook and demo seed"
```

---

## Phase 2+ backlog (out of this plan)

- Actuals import table + budget-vs-actual reconciliation view (essay screenshot path).
- Exception queue with AI variance narratives and finance sign-off.
- Continuous forecast scenarios.
- Capital allocation curves.

## Self-review

1. **Spec coverage:** Org hierarchy, CoA, budgets, approval, AI draft, audit, CSV — covered in Tasks 4–10. Metrics instrumentation via `AiAssistRun` in Task 9.
2. **Placeholders:** None intentional; stub AI path is explicit for missing API key.
3. **Type consistency:** `BudgetStatus` / `OrgRole` shared from `src/types/finance.ts` and mirrored in Prisma enums.
