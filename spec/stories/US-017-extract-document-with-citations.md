# Extract a document into structured data with citations

## ID
`US-017`

## Priority
Must have

## Epic
`EPIC-4: Agent pipeline`

## Depends on
`US-012`, `US-013`

## Story
**As a** finance reviewer,  
**I want** an extractor agent to turn a mastrino or fattura into structured fields with source citations,  
**so that** I can see where each number came from before I apply it.

---

## Acceptance Criteria

1. **Graph start**
   - Given a `SourceDocument` is `received`, when processing starts, then status becomes `extracting` and the extractor node runs first in a Strands Graph.
   - Given `OPENROUTER_API_KEY` is set, when the extractor runs, then it uses `openai/gpt-5.6-luna` (or `EXTRACTOR_MODEL_ID`) with `reasoning.effort: high` via OpenRouter.
   - Given the key is missing, when the extractor would run, then a deterministic fixture extraction is stored and the UI still loads.

2. **Output**
   - Given extraction succeeds, when the row is saved, then an `Extraction` exists with `schemaVersion`, `payloadJson`, `citations`, model id, cost, and latency.
   - Given a mastrino, when payload is validated, then it matches `MastrinoExtraction` (movements with date, account, description, debit/credit).
   - Given a fattura, when payload is validated, then it matches `InvoiceExtraction` (supplier/customer, number, dates, VAT, lines, totals).
   - Given a field is present, when I open `/documents/[id]`, then I can see an optional citation (`page`, `row`, `quote`).

3. **No writes**
   - Given the extractor runs, when it finishes, then it has not created `Invoice`, `LedgerEntry`, or `BudgetLine` rows.

4. **Failure**
   - Given extraction throws or the payload fails Zod, when the run ends, then document status is `failed` or `needs_review` and a reason is stored.

## Out of scope
- Swarm or multi-agent debate
- Python Strands sidecar
