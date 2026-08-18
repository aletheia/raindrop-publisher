# Enter budget lines on a draft

## ID
`US-008`

## Priority
Must have

## Epic
`EPIC-2: Budgets`

## Depends on
`US-005`, `US-007`

## Story
**As a** budget owner,  
**I want to** enter lines by account and cost center with an amount,  
**so that** the draft is a complete spending plan before I submit it.

---

## Acceptance Criteria

1. **Grid**
   - Given a version is `draft` and I may edit it, when I add a line with account, cost center, and amount, then the line is stored in integer minor units.
   - Given I type `1.234,56` or `1234.56` in an EUR org, when the line is saved, then the stored value is `123456` minor units and the grid shows the formatted amount.

2. **Uniqueness**
   - Given a line already exists for the same `(budgetVersionId, accountId, costCenterId)`, when I add another, then the save is rejected (update the existing line instead).

3. **Status**
   - Given the version is `submitted`, `approved`, `locked`, or `archived`, when I try to add or edit a line, then the action is rejected.

4. **Scope**
   - Given I am a `budget_owner` assigned to cost center A only, when I add a line for cost center B, then the action is forbidden.

## Out of scope
- Spreadsheet formulas and allocations
- Quantity × rate lines
