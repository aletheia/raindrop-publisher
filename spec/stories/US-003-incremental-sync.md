# Sync Only Bookmarks Changed Since the Last Successful Run

## ID
`US-003`

## Priority
Must have

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Depends on
`US-002`

## Story
**As an** automated publisher,  
**I want to** process only bookmarks created or updated since the last successful sync,  
**so that** I do not republish old items or waste API quota.

---

## Acceptance Criteria

1. **State file**
   - Given incremental mode is enabled (the default), when a run starts, then the app reads the configured state file (default `.raindrop-publisher-state.json`).
   - Given the state file is missing, when the first incremental run starts, then the app treats the watermark as unset and processes every item that passes filters.
   - Given the state file is present but not valid JSON, when a run starts, then the process exits with a non-zero code and does not overwrite the file.

2. **Watermark field**
   - Given a previous successful run stored a watermark, when incremental fetch runs, then an item is included only if its Raindrop `lastUpdate` is greater than that watermark.
   - Given two items share the same `lastUpdate`, when watermarks are compared, then items whose id was already recorded as processed are skipped.
   - Given filtering uses Raindrop timestamps, when the app computes the watermark, then it does not use the local machine clock.

3. **When state is written**
   - Given every configured publisher completes without error, when the run ends, then the state file is updated with the latest processed `lastUpdate` and id per collection.
   - Given any publisher fails, when the run ends, then the previous state file is left unchanged.
   - Given `preview` or `--dry-run` is used, when the run ends, then the state file is not created or updated.

4. **Overrides**
   - Given `--full-sync` is passed, when the run starts, then the watermark is ignored and all items that pass filters are processed; on success the state file is still updated.
   - Given `--since <ISO-8601-datetime>` is passed, when the run starts, then only items with `lastUpdate` greater than that datetime are processed, regardless of the stored watermark.
   - Given both `--full-sync` and `--since` are passed, when the run starts, then the process exits with a non-zero code and states that the flags are mutually exclusive.

## Out of scope
- Detecting deleted raindrops and removing already-published files
- Storing state in a remote database
