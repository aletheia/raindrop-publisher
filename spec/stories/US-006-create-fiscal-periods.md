# Create fiscal years and periods

## ID
`US-006`

## Priority
Must have

## Epic
`EPIC-2: Budgets`

## Depends on
`US-002`

## Story
**As a** finance admin,  
**I want to** define a fiscal year and its periods,  
**so that** each budget version belongs to a real time box.

---

## Acceptance Criteria

1. **Create**
   - Given I am `owner` or `finance_admin`, when I create a fiscal year with a label and start/end dates, then it is stored on the organization.
   - Given a fiscal year exists, when I add periods (for example monthly or quarterly) with start and end dates inside that year, then those periods can be picked when creating a budget.

2. **Validation**
   - Given a period's end is before its start, when I save, then the save is rejected.
   - Given two periods in the same year overlap, when I save, then the save is rejected.

3. **Use**
   - Given no periods exist, when I open `/budgets/new`, then I am told to create a period first and cannot submit a version.

## Out of scope
- 4-4-5 retail calendars
- Closing a period as a GL close (Phase 1 has no live ledger)
