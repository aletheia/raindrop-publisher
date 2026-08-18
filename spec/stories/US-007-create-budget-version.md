# Create a budget version for one legal entity

## ID
`US-007`

## Priority
Must have

## Epic
`EPIC-2: Budgets`

## Depends on
`US-003`, `US-006`

## Story
**As a** budget owner or finance admin,  
**I want to** create a budget version for one period and one legal entity,  
**so that** spending plans never mix two companies in the same version.

---

## Acceptance Criteria

1. **Create**
   - Given a period and at least one legal entity exist, when I submit `/budgets/new` with a name, period, and one legal entity, then a `BudgetVersion` is created with status `draft`.
   - Given I pick no legal entity or more than one, when I submit, then the save is rejected.

2. **Invariant**
   - Given a version exists, when I inspect it, then it has exactly one `legalEntityId` and that field cannot be changed after create.
   - Given I try to add a line for a cost center that belongs to another legal entity, when I save the line, then the save is rejected.

3. **List**
   - Given versions exist, when I open `/budgets`, then I see name, period, legal entity, and status.

## Out of scope
- Consolidated multi-entity versions
- Copying lines from another entity in the same create call
