# Upload mastrini as CSV or PDF

## ID
`US-012`

## Priority
Must have

## Epic
`EPIC-3: Document ingest`

## Depends on
`US-005`

## Story
**As a** finance user,  
**I want to** upload a mastrino (ledger account card) as CSV or PDF,  
**so that** account movements can be extracted and later applied as ledger facts.

---

## Acceptance Criteria

1. **Upload**
   - Given I am signed in, when I upload a `.csv` or `.pdf` on `/documents` and mark kind `mastrino` (or the file is classified as one), then a `SourceDocument` is stored with `source=upload` and status `received`.
   - Given the original bytes are stored, when I open the document later, then I can download the same file (write-once blob; re-runs do not replace it).

2. **CSV headers**
   - Given a CSV uses Italian or English headers (`conto|account_code`, `data|date`, `descrizione|description`, `dare|debit`, `avere|credit`, and optional `saldo|balance`, `protocollo|ref`), when classification runs, then `kind` is `mastrino`.

3. **Limits**
   - Given the file is larger than 15MB or is not `pdf`/`csv`, when I upload, then the request is rejected and no document row is created.

4. **Next step**
   - Given the document is `received`, when ingest continues, then the Strands graph is enqueued and the document moves toward `extracting` (see `US-017`).

## Out of scope
- Live general-ledger posting
- Bank feeds
