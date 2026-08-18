# Manage legal entities, departments, and cost centers

## ID
`US-003`

## Priority
Must have

## Epic
`EPIC-1: Corporate management`

## Depends on
`US-002`

## Story
**As an** owner or finance admin,  
**I want to** add legal entities, departments, and cost centers,  
**so that** budgets and documents can be scoped to the real company structure.

---

## Acceptance Criteria

1. **Create**
   - Given I am `owner` or `finance_admin`, when I add a legal entity with a name, then it appears under the organization on `/org`.
   - Given a legal entity exists, when I add a department under it, then the department is nested under that entity.
   - Given a department exists, when I add a cost center with a code and name, then it is nested under that department.

2. **Constraints**
   - Given two cost centers in the same organization, when I try to reuse the same code, then the save is rejected.
   - Given I am a `budget_owner` or `viewer`, when I try to create or rename structure, then the action is forbidden.

3. **Soft delete**
   - Given a cost center has budget lines or applied ledger rows, when I try to delete it, then the action is rejected and the reason is shown.
   - Given a cost center has no such rows, when I delete it, then it is soft-deleted and no longer appears in create-budget pickers.

## Out of scope
- Reparenting a cost center to another legal entity
- External HR/ERP sync
