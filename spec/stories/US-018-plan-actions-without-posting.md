# Propose an action plan without posting finance records

## ID
`US-018`

## Priority
Must have

## Epic
`EPIC-4: Agent pipeline`

## Depends on
`US-017`

## Story
**As a** finance reviewer,  
**I want** a planner agent to turn an extraction into typed proposed actions,  
**so that** I apply a plan instead of letting the model write the books.

---

## Acceptance Criteria

1. **Planner**
   - Given an `Extraction` exists, when the graph continues, then the planner node runs with `x-ai/grok-4.6` (or `PLANNER_MODEL_ID`) over OpenRouter.
   - Given the planner finishes, when the document is stored, then an `ActionPlan` exists with typed actions, rationale, and risk, and document status is `needs_review`.

2. **Propose-only tools**
   - Given the planner has tools, when it runs, then the allowed tools are only `propose_ledger_entries`, `propose_invoice`, `propose_budget_lines`, `propose_new_account`, `flag_exception`, and `request_human_review`.
   - Given `propose_budget_lines` is used, when the target version is not `draft`, then the tool returns an error and no line is written.
   - Given the planner tries to approve, lock, or set document status to `applied`, when the graph is configured, then no such tool exists.

3. **Context**
   - Given accounts, cost centers, and open draft budgets exist, when the planner runs, then that org context is available for mapping.

4. **Human gate**
   - Given the plan is saved, when I look at finance tables, then no `Invoice` or `LedgerEntry` has been created yet (`US-019`).

## Out of scope
- Auto-apply below a confidence threshold
- Changing approved or locked budgets
