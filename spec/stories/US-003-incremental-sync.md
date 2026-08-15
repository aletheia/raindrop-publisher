# User Story: Incremental Synchronization

## ID
`US-003`

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Story
**As an** automated publisher,  
**I want to** only fetch and publish bookmarks that were created or modified since the last sync run,  
**So that** I avoid duplicate publications and minimize unnecessary API calls.

---

## Acceptance Criteria

1. **State Persistence**:
   - The system must maintain a local state file (e.g. `.raindrop-state.json`) recording the timestamp and ID of the latest processed bookmark per collection.
   - The state file must be updated only upon successful completion of the publishing pipeline.

2. **Incremental Filtering**:
   - In incremental mode, the system must filter fetched items using the bookmark's `lastUpdate` or `created` timestamp against the recorded state timestamp.
   - If no previous state exists, the system must process all matching items from the collection and initialize the state.

3. **Manual Overrides**:
   - The system must provide a `--full-sync` flag to bypass the state file and process all items.
   - The system must support a `--since <ISO-8601-date>` flag to sync items updated after a specific date.
