# User Story: Atomic Writes and State Corruption Prevention

## ID
`US-019`

## Epic
`EPIC-6: Reliability, Error Handling & Diagnostics`

## Story
**As a** system operator,  
**I want** state and output file writes to be atomic and protected by automatic backups,  
**So that** process interruptions, power cuts, or network crashes never leave corrupted state or partially written files.

---

## Acceptance Criteria

1. **Atomic File Replacement**:
   - Output files and sync state files must be written to unique temporary files first and then atomically moved/renamed to the target destination.

2. **State Backup**:
   - When updating the sync state file, the previous state file must be preserved as a `.bak` backup file before the new state is committed.

3. **Transaction Safety**:
   - If an exporter or publisher fails during a run, the sync state for the failed target must not be marked as updated.
