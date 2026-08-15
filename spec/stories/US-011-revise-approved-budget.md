# Revise an approved budget by cloning a new draft

## ID
`US-011`

## Priority
Must have

## Epic
`EPIC-2: Budgets`

## Depends on
`US-010`

## Story
**As a** finance admin,  
**I want to** clone an approved or locked version into a new draft,  
**so that** the old baseline stays unchanged and the revision has a clear parent.

---

## Acceptance Criteria

1. **Clone**
   - Given a version is `approved` or `locked`, when I create a revision, then a new `draft` is created with the same legal entity, period, and copied lines.
   - Given the new draft is created, when I inspect it, then `supersedesVersionId` points at the source version.
   - Given the source version is inspected after clone, when I read its lines and status, then they are unchanged.

2. **No in-place edit**
   - Given a version is `approved` or `locked`, when I try to change a line amount, then the action is rejected and the UI tells me to create a revision.

3. **Access**
   - Given I am `owner` or `finance_admin`, when I clone, then it succeeds.
   - Given I am a `budget_owner`, when I clone, then the action is forbidden (finance starts the revision).

## Out of scope
- Automatic approval of the revision
- Diff UI beyond showing the parent id
