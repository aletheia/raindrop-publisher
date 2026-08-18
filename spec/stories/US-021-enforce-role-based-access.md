# Enforce role-based access on every mutation

## ID
`US-021`

## Priority
Must have

## Epic
`EPIC-5: Access, audit, and metrics`

## Depends on
`US-004`

## Story
**As an** owner,  
**I want** every write checked against role and cost-center scope,  
**so that** viewers cannot edit plans and budget owners cannot approve them.

---

## Acceptance Criteria

1. **Role matrix**
   - Given I am `viewer`, when I call any create/update/delete/apply/approve action, then it is forbidden.
   - Given I am `budget_owner`, when I edit a `draft` in my assigned cost centers, then it succeeds; when I approve, lock, apply a document, or manage senders, then it is forbidden.
   - Given I am `finance_admin` or `owner`, when I approve, lock, apply, or manage senders and accounts, then it succeeds (subject to state rules).

2. **Tenant isolation**
   - Given another organization's ids, when I request them by URL or id, then I get not-found or forbidden and no rows leak.

3. **Implementation**
   - Given role checks live in server services, when a page is rendered, then hiding a button is not the only control (the service still rejects).
   - Given role or document/budget status switches are written, when a new union member is added, then the `never` default fails compilation until handled.

## Out of scope
- Attribute-based rules beyond role + cost-center list
- Field-level encryption
