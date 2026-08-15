# User Story: Structured Logging and Metrics Audit Trail

## ID
`US-018`

## Epic
`EPIC-6: Reliability, Error Handling & Diagnostics`

## Story
**As an** operator or troubleshooter,  
**I want** structured logs with configurable log levels and a terminal run summary,  
**So that** I can monitor publishing performance, identify errors, and audit sync activity.

---

## Acceptance Criteria

1. **Log Levels & Formats**:
   - The system must support log levels: `DEBUG`, `INFO`, `WARN`, `ERROR`.
   - The system must support output formats: `text` (human-readable colored console) and `json` (machine-readable for log collectors).
   - The log level and format must be configurable via flags (`--log-level`, `--log-format`) and config file.

2. **Run Summary**:
   - At the conclusion of a sync run, the system must print a run summary showing:
     - Number of bookmarks fetched
     - Number of bookmarks filtered/excluded
     - Number of outputs generated/published
     - Number of errors encountered
     - Total elapsed execution time
