# Create an organization

## ID
`US-002`

## Priority
Must have

## Epic
`EPIC-1: Corporate management`

## Depends on
`US-001`

## Story
**As an** owner,  
**I want to** create an organization with a name and reporting currency,  
**so that** all later entities, budgets, and documents hang off one tenant.

---

## Acceptance Criteria

1. **Onboarding**
   - Given I am signed in and have no organization, when I open `/onboarding` and submit a name and currency, then an organization is created and I am `owner`.
   - Given I omit the name, when I submit, then the form shows a validation error and no organization is created.
   - Given I omit currency, when I submit, then the reporting currency defaults to `EUR`.

2. **Allowed currencies**
   - Given I choose `EUR` or `USD`, when the organization is created, then that value is stored as `reportingCurrency`.
   - Given I choose any other currency, when I submit, then the form is rejected.

3. **Idempotency**
   - Given I already belong to an organization, when I open `/onboarding`, then I am redirected to `/org`.

## Out of scope
- Changing reporting currency after the first approved budget
- Multi-currency ledgers
