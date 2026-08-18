# Reject mail from unknown or revoked senders

## ID
`US-016`

## Priority
Must have

## Epic
`EPIC-3: Document ingest`

## Depends on
`US-014`

## Story
**As a** finance admin,  
**I want** mail from unknown or revoked addresses dropped,  
**so that** strangers cannot push invoices into the review queue.

---

## Acceptance Criteria

1. **Unknown**
   - Given From is not on the organization's sender list, when the inbound webhook runs, then a rejected receipt is stored for audit and the response is `202`.
   - Given that case, when agents would run, then they do not run and attachments are not processed into extractable `SourceDocument` rows.

2. **Revoked or pending**
   - Given From matches a sender with status `revoked` or `pending`, when the webhook runs, then the mail is treated as rejected the same way as unknown.

3. **Metrics**
   - Given unknown senders are rejected, when success metrics are computed, then 100% of those messages are counted as allowlist rejects.

## Out of scope
- Quarantine UI beyond an audit/rejected receipt
- Auto-creating a `pending` sender from unknown mail
