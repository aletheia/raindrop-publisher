# Back Off When Raindrop Rate-Limits Requests

## ID
`US-005`

## Priority
Should have

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Depends on
`US-001`

## Story
**As an** automation runner,  
**I want** API calls to pause and retry when Raindrop rate-limits me,  
**so that** a large sync finishes instead of crashing on HTTP 429.

---

## Acceptance Criteria

1. **Header-aware pause**
   - Given a response includes `X-RateLimit-Remaining` below the configured threshold (default `5`), when the next Raindrop request would be sent, then the app waits until `X-RateLimit-Reset` (or one minute if the reset value is missing) before sending it.
   - Given those headers are absent, when a request succeeds, then the app does not invent a throttle and continues.

2. **HTTP 429**
   - Given a request returns HTTP 429, when retries remain, then the app waits with exponential backoff and jitter (base 1s, cap 60s) and retries the same request.
   - Given a 429 includes a `Retry-After` header, when backing off, then the wait is at least that many seconds.
   - Given four retries have failed, when the next 429 arrives, then the process exits with a non-zero code, logs the last status, and does not update sync state.

3. **Logging**
   - Given the app pauses for rate limiting, when the pause starts, then it logs a warning with the wait duration and remaining quota if known.
   - Given the pause ends, when requests resume, then it logs that requests have resumed.

4. **Scope**
   - Given a non-Raindrop publisher (webhook, Ghost, git remote) returns 429, when that happens, then this story's Raindrop client backoff does not apply; that publisher uses its own retry rules.

## Out of scope
- Parallel request pools
- Global multi-process rate-limit coordination
