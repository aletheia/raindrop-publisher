# Record an audit trail of finance decisions

## ID
`US-022`

## Priority
Must have

## Epic
`EPIC-5: Access, audit, and metrics`

## Depends on
`US-010`, `US-019`

## Story
**As a** finance admin,  
**I want** approvals, apply/reject, and sender changes written to an audit log,  
**so that** I can see who changed a baseline or accepted a document.

---

## Acceptance Criteria

1. **What is logged**
   - Given a budget is submitted, approved, returned, locked, or cloned, when the action succeeds, then an `AuditEvent` stores actor id, action, entity type/id, and timestamp.
   - Given a document plan is applied or rejected, when the action succeeds, then an audit event is stored with the document id.
   - Given a sender is activated or revoked, when the action succeeds, then an audit event is stored.

2. **Integrity**
   - Given an audit event exists, when anyone tries to update or delete it through the app, then no such API exists.
   - Given I am not in the organization, when I query audit events, then none are returned.

3. **PII**
   - Given a PDF was extracted, when application logs (not the DB) are written, then raw invoice text and tax ids are not sent to third-party analytics.

## Out of scope
- Tamper-evident hash chain
- Export to an external SIEM
