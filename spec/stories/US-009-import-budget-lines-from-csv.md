# Import budget lines from CSV

## ID
`US-009`

## Priority
Should have

## Epic
`EPIC-2: Budgets`

## Depends on
`US-008`

## Story
**As a** budget owner,  
**I want to** import draft lines from a CSV,  
**so that** I can move an existing spreadsheet plan into the app without retyping.

---

## Acceptance Criteria

1. **Headers**
   - Given a CSV uses headers `account_code`, `cost_center_code`, and `amount` (case-insensitive), when I upload it onto a `draft` version, then matching rows become lines.
   - Given a required header is missing, when I upload, then no lines are written and the error names the missing header.

2. **Mapping**
   - Given a row's account or cost-center code does not exist in the organization, when import runs, then that row is skipped, the rest are imported, and the summary lists skipped codes.
   - Given a cost center belongs to another legal entity than the version, when that row is read, then it is skipped.

3. **Safety**
   - Given the version is not `draft`, when I upload a CSV, then the import is rejected.
   - Given `--` a row amount cannot be parsed, when import runs, then that row is skipped and counted as an error.

## Out of scope
- Excel `.xlsx`
- Exporting the grid back to CSV in this story
