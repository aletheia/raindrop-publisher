# Maintain the chart of accounts

## ID
`US-005`

## Priority
Must have

## Epic
`EPIC-1: Corporate management`

## Depends on
`US-002`

## Story
**As a** finance admin,  
**I want to** add and edit accounts (code, name, type),  
**so that** budget lines and mastrini map to a shared piano dei conti.

---

## Acceptance Criteria

1. **Create and list**
   - Given I am `owner` or `finance_admin`, when I add an account with `code`, `name`, and `type` of `expense`, `revenue`, or `other`, then it appears on `/org/accounts`.
   - Given `type` is any other value, when I save, then the save is rejected.

2. **Uniqueness**
   - Given an account code already exists in the organization, when I add the same code, then the save is rejected.

3. **In use**
   - Given an account is used on a budget line or applied ledger entry, when I try to delete it, then the action is rejected.
   - Given I rename an account, when existing lines are shown, then they show the new name and keep the same account id.

4. **Access**
   - Given I am a `budget_owner` or `viewer`, when I open `/org/accounts`, then I can read the list and cannot create or delete accounts.

## Out of scope
- Hierarchical account trees beyond a flat list
- Importing a statutory Italian CoA pack
