# Log Progress and Print a Run Summary

## ID
`US-018`

## Priority
Must have

## Epic
`EPIC-6: Reliability, Error Handling & Diagnostics`

## Depends on
`US-015`

## Story
**As an** operator,  
**I want** leveled logs and a counts summary at the end of every run,  
**so that** I can see what was fetched, skipped, published, or failed.

---

## Acceptance Criteria

1. **Levels and formats**
   - Given `--log-level` or `logging.level` is `debug`, `info`, `warn`, or `error`, when logs are written, then only that level and more severe levels are emitted.
   - Given the level is omitted, when the run starts, then the level is `info`.
   - Given `--log-format text` or the default, when a line is written, then it includes a timestamp, level, and message.
   - Given `--log-format json`, when a line is written, then it is a single JSON object with `ts`, `level`, and `msg` fields (one object per line).
   - Given `--log-format` or `--log-level` is invalid, when the process starts, then it exits with a non-zero code and lists allowed values.

2. **What is logged**
   - Given a sync runs, when it finishes each stage, then it logs at `info` the number of items fetched, filtered out, rendered, published, and skipped.
   - Given a publisher error occurs, when it is handled, then it is logged at `error` with the output name and a reason.

3. **Summary**
   - Given a run ends in success or failure, when the process is about to exit, then it prints a summary that includes `fetched`, `filtered`, `published`, `skipped`, `errors`, and `duration`.
   - Given `duration` is printed, when the run took 1.4 seconds, then the value is reported in seconds with at least one decimal place (for example `1.4s`).

4. **Redaction**
   - Given any log format or level, when a line is written, then tokens, webhook URLs secrets, and `Authorization` header values are redacted (`US-001`, `US-014`).

## Out of scope
- Shipping logs to a third-party APM
- Color in JSON mode (color, if any, is text-mode only and disabled when stdout is not a TTY)
