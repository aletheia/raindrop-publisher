# Submit, approve, return, and lock a budget

## ID
`US-010`

## Priority
Must have

## Epic
`EPIC-2: Budgets`

## Depends on
`US-008`

## Story
**As a** budget owner and finance admin,  
**I want** a version to move through draft → submitted → approved or returned, then locked,  
**so that** an approved plan is an explicit baseline, not a silent overwrite.

---

## Acceptance Criteria

1. **Submit**
   - Given a `draft` with at least one line, when a user who can edit it submits, then status becomes `submitted`.
   - Given a `draft` has zero lines, when I submit, then the action is rejected.

2. **Review**
   - Given a version is `submitted`, when a `finance_admin` or `owner` approves, then status becomes `approved` and an audit event is written.
   - Given a version is `submitted`, when a `finance_admin` or `owner` returns it with a comment, then status becomes `draft` and the comment is stored.
   - Given I am a `budget_owner` or `viewer`, when I try to approve or lock, then the action is forbidden.

3. **Lock**
   - Given a version is `approved`, when a `finance_admin` or `owner` locks it, then status becomes `locked`.
   - Given a version is `locked`, when anyone tries to change lines or status (except archive), then the action is rejected.

4. **Illegal transitions**
   - Given a version is `draft`, when I try to lock or approve it, then the action is rejected.
   - Given status handling is implemented, when a new status is added to the type, then the compiler fails until the switch is updated (`never` default).

## Out of scope
- Multi-step approval chains
- Digital signatures
