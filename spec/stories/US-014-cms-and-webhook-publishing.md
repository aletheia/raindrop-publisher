# User Story: CMS & Platform Webhook Publishing

## ID
`US-014`

## Epic
`EPIC-4: Publishing Targets & Exporters`

## Story
**As a** community manager or publisher,  
**I want to** deliver published bookmarks to webhooks (Discord, Slack) or CMS APIs (Ghost Admin API),  
**So that** new bookmarks are automatically broadcast to team channels and CMS platforms.

---

## Acceptance Criteria

1. **HTTP Webhook Support**:
   - The system must support sending HTTP `POST` requests to custom webhook endpoints.
   - The webhook payload must be customizable via JSON template syntax with custom headers (e.g., authorization headers).

2. **CMS Platform Integration**:
   - The system must support creating draft or published posts via the Ghost Admin API.

3. **Error Handling & Retry**:
   - The system must retry transient network errors (HTTP 5xx, timeouts) up to 3 times before recording an export error.
