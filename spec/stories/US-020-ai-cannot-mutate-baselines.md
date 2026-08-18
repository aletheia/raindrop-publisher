# Keep AI from changing approved records

## ID
`US-020`

## Priority
Must have

## Epic
`EPIC-4: Agent pipeline`

## Depends on
`US-010`, `US-018`

## Story
**As a** finance admin,  
**I want** agents to be unable to approve budgets or mark documents applied,  
**so that** an approved baseline only changes when a person authorizes it.

---

## Acceptance Criteria

1. **Budgets**
   - Given a Strands run is in progress, when its tools finish, then no budget status has changed to `approved` or `locked`.
   - Given a version is `approved` or `locked`, when a planner tool would write lines to it, then the write is rejected.

2. **Documents**
   - Given an agent run completes, when document status is read, then it is never `applied` unless a human apply from `US-019` ran.
   - Given unit tests for permissions and document state, when they run, then they assert agents cannot call `approveBudget`, `lockBudget`, or `applyDocument`.

3. **Invariant**
   - Given an unauthorized mutation is attempted on an approved or locked version, when the service runs, then it throws / rejects and an audit event is written.

## Out of scope
- Fully autonomous close
- Agent-to-agent approval
