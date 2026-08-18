# User stories

Stories for **Corporate Monitoring**, an AI-native corporate finance app (org, budgets, mastrini/fatture ingest, two-agent review).

Each file uses the same shape:

- **Title**
- **ID, priority, epic, depends on**
- **Story** — `As a … I want to … so that …`
- **Acceptance criteria** — Given / When / Then
- **Out of scope**

Design source: `docs/superpowers/specs/2026-08-15-ai-native-finance-design.md` on branch `cursor/ai-native-finance-plan-f931` (copy onto this branch when merging).

---

## Priority

| Priority | Meaning |
|---|---|
| Must have | Phase 1 MVP |
| Should have | Phase 1 if time; do not block first demo |
| Could have | Later |

---

## Stories by epic

### Epic 1: Corporate management

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-001](US-001-sign-in-with-clerk.md) | Sign in with Clerk | Must have | — |
| [US-002](US-002-create-organization.md) | Create an organization | Must have | US-001 |
| [US-003](US-003-manage-corporate-hierarchy.md) | Manage legal entities, departments, and cost centers | Must have | US-002 |
| [US-004](US-004-invite-members-and-assign-roles.md) | Invite members and assign roles | Must have | US-002 |
| [US-005](US-005-maintain-chart-of-accounts.md) | Maintain the chart of accounts | Must have | US-002 |

### Epic 2: Budgets

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-006](US-006-create-fiscal-periods.md) | Create fiscal years and periods | Must have | US-002 |
| [US-007](US-007-create-budget-version.md) | Create a budget version for one legal entity | Must have | US-003, US-006 |
| [US-008](US-008-enter-budget-lines.md) | Enter budget lines on a draft | Must have | US-005, US-007 |
| [US-009](US-009-import-budget-lines-from-csv.md) | Import budget lines from CSV | Should have | US-008 |
| [US-010](US-010-submit-approve-lock-budget.md) | Submit, approve, return, and lock a budget | Must have | US-008 |
| [US-011](US-011-revise-approved-budget.md) | Revise an approved budget by cloning a new draft | Must have | US-010 |

### Epic 3: Document ingest

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-012](US-012-upload-mastrini.md) | Upload mastrini as CSV or PDF | Must have | US-005 |
| [US-013](US-013-upload-fatture.md) | Upload fatture as CSV or PDF | Must have | US-003 |
| [US-014](US-014-register-inbound-senders.md) | Register inbound email senders | Must have | US-002 |
| [US-015](US-015-receive-email-from-allowlist.md) | Receive documents from an allowlisted sender | Must have | US-014 |
| [US-016](US-016-reject-unknown-senders.md) | Reject mail from unknown or revoked senders | Must have | US-014 |

### Epic 4: Agent pipeline

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-017](US-017-extract-document-with-citations.md) | Extract a document into structured data with citations | Must have | US-012, US-013 |
| [US-018](US-018-plan-actions-without-posting.md) | Propose an action plan without posting finance records | Must have | US-017 |
| [US-019](US-019-review-and-apply-action-plan.md) | Review and apply or reject an action plan | Must have | US-018, US-021 |
| [US-020](US-020-ai-cannot-mutate-baselines.md) | Keep AI from changing approved records | Must have | US-010, US-018 |

### Epic 5: Access, audit, and metrics

| ID | Story | Priority | Depends on |
|---|---|---|---|
| [US-021](US-021-enforce-role-based-access.md) | Enforce role-based access on every mutation | Must have | US-004 |
| [US-022](US-022-record-audit-events.md) | Record an audit trail of finance decisions | Must have | US-010, US-019 |
| [US-023](US-023-record-ai-run-metrics.md) | Record cost and quality metrics for each AI run | Should have | US-017, US-019 |

---

## Suggested implementation order

1. US-001, US-002, US-021
2. US-003, US-004, US-005, US-006
3. US-007, US-008, US-010, US-011
4. US-012, US-013, US-014, US-016, US-015
5. US-017, US-018, US-020, US-019, US-022
6. US-009, US-023
