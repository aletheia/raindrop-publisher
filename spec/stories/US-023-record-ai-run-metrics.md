# Record cost and quality metrics for each AI run

## ID
`US-023`

## Priority
Should have

## Epic
`EPIC-5: Access, audit, and metrics`

## Depends on
`US-017`, `US-019`

## Story
**As an** owner,  
**I want** each extractor and planner run to store model, cost, latency, and whether the plan was useful,  
**so that** I can see value per unit of intelligence.

---

## Acceptance Criteria

1. **Per run**
   - Given a graph completes, when rows are saved, then an `AiAssistRun` (or equivalent on `Extraction` / `ActionPlan`) stores model id, estimated cost, and latency for extractor and planner.
   - Given OpenRouter usage is available, when cost is stored, then it uses that usage; given it is missing, when the run still succeeds, then cost may be null and latency is still stored.

2. **Usefulness**
   - Given a human applies a plan with no edits, when apply completes, then the run is marked useful.
   - Given a human rejects the plan, when reject completes, then the run is marked not useful.

3. **Visibility**
   - Given I am `owner` or `finance_admin`, when I open the document or a simple metrics view, then I can see model, cost, and latency for that run.

## Out of scope
- Cross-org dashboards
- Automatic model routing from these metrics
