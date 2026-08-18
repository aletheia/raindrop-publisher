# Review and apply or reject an action plan

## ID
`US-019`

## Priority
Must have

## Epic
`EPIC-4: Agent pipeline`

## Depends on
`US-018`, `US-021`

## Story
**As a** finance admin,  
**I want to** see the source, extraction, and plan on one page and apply or reject it,  
**so that** people own every write to invoices, ledger entries, and draft budget lines.

---

## Acceptance Criteria

1. **Review page**
   - Given a document is `needs_review`, when I open `/documents/[id]`, then I see the source preview, extracted table, and planned actions.
   - Given the same document, when I open `/approvals`, then it appears in the document-proposal queue.

2. **Apply**
   - Given I am `owner` or `finance_admin`, when I apply the plan, then domain services create the proposed `Invoice` and/or `LedgerEntry` rows (and draft `BudgetLine` rows only if the target is `draft`) in one transaction.
   - Given apply succeeds, when the document is read, then status is `applied`.
   - Given apply fails partway, when the transaction rolls back, then no subset of those rows remains and status is not `applied`.

3. **Reject**
   - Given I reject with a comment, when the action completes, then status is `rejected`, the comment is stored, and no finance rows are created.

4. **Who can apply**
   - Given I am a `budget_owner` or `viewer`, when I try to apply or reject, then the action is forbidden.

## Out of scope
- Editing every extracted field inline before apply (minor corrections can be a later story)
- Paying the supplier
