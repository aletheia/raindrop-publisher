# User Story: Respect Raindrop API Rate Limits

## ID
`US-005`

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Story
**As an** automation runner,  
**I want the** client to monitor Raindrop API rate limit headers and back off when approaching limits or receiving 429 status codes,  
**So that** high-volume sync jobs complete reliably without failing due to API throttling.

---

## Acceptance Criteria

1. **Header Inspection**:
   - The system must monitor `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` HTTP headers returned by Raindrop.io.

2. **Proactive Throttling & Backoff**:
   - When `X-RateLimit-Remaining` falls below a configurable threshold (default: 5), the system must pause requests until the rate window resets.
   - If an HTTP `429 Too Many Requests` response is encountered, the system must automatically retry with exponential backoff and jitter (up to 4 retry attempts).

3. **Logging & Visibility**:
   - The system must log a warning message when rate throttling is triggered and log resume events once requests continue.
