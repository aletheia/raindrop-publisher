# Write Output and State Files Atomically

## ID
`US-019`

## Priority
Must have

## Epic
`EPIC-6: Reliability, Error Handling & Diagnostics`

## Depends on
`US-003`, `US-012`

## Story
**As an** operator,  
**I want** output files and the sync state file replaced atomically,  
**so that** a crash cannot leave a half-written digest or a corrupt watermark.

---

## Acceptance Criteria

1. **Atomic replace**
   - Given a destination file is written, when the write completes, then the bytes are first written to a unique temporary file in the same directory and then renamed over the destination.
   - Given the process is killed after the temp file is created but before the rename, when the destination is inspected, then the previous destination content is unchanged (or the destination is still absent).
   - Given the destination filesystem is the same as the temp file's filesystem, when replace runs, then the rename is atomic (no copy-truncate of the destination).

2. **State backup**
   - Given a state file already exists, when a successful run is about to replace it, then the previous file is copied to `<state_file>.bak` before the new state is renamed into place.
   - Given a run fails, when it exits, then neither the live state file nor a successful new watermark is written (`US-003`).

3. **Partial publisher failure**
   - Given two outputs are configured and the second fails, when the run ends, then the state file is not updated (no output is treated as fully committed).
   - Given the second output fails after writing some files, when the run ends, then already-written files from this run may remain, and the summary reports the error; the next incremental run still uses the previous watermark.

4. **Permissions and leftover temps**
   - Given a write fails (disk full, permission denied), when the error is handled, then any temp file created for that write is removed when possible and the process exits with a non-zero code.

## Out of scope
- Crash recovery that deletes files already published in a failed run
- Cross-volume atomic rename
- Database-backed transactions
