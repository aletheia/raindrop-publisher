# Receive documents from an allowlisted sender

## ID
`US-015`

## Priority
Must have

## Epic
`EPIC-3: Document ingest`

## Depends on
`US-014`

## Story
**As a** finance admin,  
**I want** attachments from an active mittente to become source documents,  
**so that** fatture and mastrini can arrive by email without a manual upload.

---

## Acceptance Criteria

1. **Webhook**
   - Given Resend POSTs `email.received` to `/api/inbound/email`, when the Svix/Resend signature is valid, then the route maps `to` to an organization via the inbound slug.
   - Given the From address matches an `InboundSender` with status `active` for that org, when attachments are fetched, then each allowed `pdf`/`csv` becomes a `SourceDocument` with `source=email`, `fromEmail`, and `messageId`.
   - Given the webhook handling finishes persist work, when the HTTP response is sent, then the status is `202` and the Strands graph is not run inside the webhook handler.

2. **Kinds**
   - Given the sender's `allowedKinds` is `invoice`, when a file is stored, then `kind` is `invoice` unless rules later reclassify.
   - Given `allowedKinds` is `any`, when a file is stored, then classification may use headers/MIME.

3. **Enqueue**
   - Given documents were created, when the request returns 202, then graph processing is queued asynchronously (`US-017`).

4. **Bad signature**
   - Given the webhook signature is invalid, when the route runs, then it returns a non-2xx status and creates no documents.

## Out of scope
- Running Luna or Grok inside the webhook
- Fetching mailboxes by IMAP
