# Register inbound email senders

## ID
`US-014`

## Priority
Must have

## Epic
`EPIC-3: Document ingest`

## Depends on
`US-002`

## Story
**As a** finance admin,  
**I want to** register, activate, and revoke sender addresses (censimento mittenti),  
**so that** only trusted people can email documents into the organization.

---

## Acceptance Criteria

1. **Add**
   - Given I am `owner` or `finance_admin`, when I add an email on `/settings/senders`, then it is stored lowercase and unique per organization with status `pending`.
   - Given I set optional `legalEntityId` and `allowedKinds` (`invoice`, `mastrino`, or `any`), when I save, then those values are stored.

2. **Activate and revoke**
   - Given a sender is `pending`, when I activate it, then status becomes `active` and mail from that address may be processed.
   - Given a sender is `active`, when I revoke it, then status becomes `revoked` and later mail is rejected (`US-016`).

3. **Inbound address**
   - Given the organization exists, when I open `/settings/senders`, then I see one inbound address for the org and can copy it.

4. **Access**
   - Given I am a `budget_owner` or `viewer`, when I try to add or activate a sender, then the action is forbidden.

## Out of scope
- DKIM/SPF enforcement (Phase 1 uses allowlist + webhook signature only)
- Per-user personal inboxes
