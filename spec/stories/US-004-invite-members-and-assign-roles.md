# Invite members and assign roles

## ID
`US-004`

## Priority
Must have

## Epic
`EPIC-1: Corporate management`

## Depends on
`US-002`

## Story
**As an** owner,  
**I want to** invite people and give them a role and optional cost-center scope,  
**so that** budget owners only edit the centers they own.

---

## Acceptance Criteria

1. **Invite**
   - Given I am `owner`, when I invite an email with role `finance_admin`, `budget_owner`, or `viewer`, then a Clerk invitation is sent and a membership row is created when they accept.
   - Given I am not `owner`, when I try to invite, then the action is forbidden.

2. **Roles**
   - Given a member is `finance_admin`, when they sign in, then they can manage accounts, periods, approvals, senders, and document apply.
   - Given a member is `budget_owner` with cost-center ids, when they open budgets, then they only create or edit draft lines for those cost centers.
   - Given a member is `viewer`, when they sign in, then they can read approved budgets and applied documents and cannot mutate them.

3. **Scope**
   - Given a `budget_owner` has no cost centers assigned, when they try to edit a draft, then the action is forbidden.
   - Given I change a member's role or cost-center list, when they next load a page, then the new permissions apply.

## Out of scope
- Custom roles beyond `owner`, `finance_admin`, `budget_owner`, `viewer`
- Sharing a single user across many organizations
