# Upload fatture as CSV or PDF

## ID
`US-013`

## Priority
Must have

## Epic
`EPIC-3: Document ingest`

## Depends on
`US-003`

## Story
**As a** finance user,  
**I want to** upload a fattura as PDF or a CSV of invoice lines,  
**so that** supplier invoices enter the same review path as emailed ones.

---

## Acceptance Criteria

1. **Upload**
   - Given I am signed in, when I upload a `.pdf` or `.csv` and kind is `invoice`, then a `SourceDocument` is stored with `source=upload` and status `received`.
   - Given the blob is written, when I reopen the document, then the original file is unchanged.

2. **Limits**
   - Given the file is larger than 15MB or is not `pdf`/`csv`, when I upload, then the request is rejected.

3. **No payment**
   - Given a fattura is later applied (`US-019`), when apply completes, then an `Invoice` row exists and no payment is sent.

4. **XML**
   - Given I upload a FatturaPA `.xml`, when Phase 1 ingest runs, then the file is rejected or stored as `unknown` (PDF/CSV only until a later story).

## Out of scope
- Fattura elettronica XML (FatturaPA) parsing
- Sending outbound invoice email
