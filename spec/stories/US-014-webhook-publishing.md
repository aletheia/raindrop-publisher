# Publish New Items to an HTTP Webhook

## ID
`US-014`

## Priority
Should have

## Epic
`EPIC-4: Publishing Targets & Exporters`

## Depends on
`US-007`

## Story
**As a** community manager,  
**I want** each newly published bookmark sent to an HTTP webhook,  
**so that** Slack, Discord, or a custom endpoint can announce the link.

---

## Acceptance Criteria

1. **Request**
   - Given an output `type` is `webhook` and `url` is set, when items are published, then the app sends `POST` to that URL.
   - Given `payload_template` is set, when the body is built, then it is rendered as JSON from that template with the same item context as `US-009`.
   - Given `payload_template` is omitted, when the body is built, then the default JSON object includes `title`, `url`, `excerpt`, `tags`, and `domain`.
   - Given `headers` are set, when the request is sent, then those headers are included.
   - Given `method` is omitted, when the request is sent, then `POST` is used.

2. **Batching**
   - Given `mode: item` (the default), when N items are published, then N requests are sent, one per item.
   - Given `mode: digest`, when items are published, then one request is sent whose payload includes the full `items` array.

3. **Retries and errors**
   - Given the endpoint returns HTTP 5xx or a timeout, when retries remain, then the app retries up to 3 times with exponential backoff.
   - Given the endpoint returns HTTP 4xx (other than 429), when the response arrives, then the app does not retry and records a publisher error.
   - Given retries are exhausted or a 4xx is received, when the run ends, then the process exits with a non-zero code and sync state is not updated.
   - Given `--dry-run` or `preview` is used, when webhook publishing would run, then no HTTP request is sent.

4. **Secrets**
   - Given the webhook URL or an `Authorization` header contains a secret, when logs are written, then the URL is redacted to scheme + host and header values are replaced with `***`.

## Out of scope
- Slack Block Kit or Discord embed SDKs beyond a JSON payload the user templates
- Ghost, WordPress, or other CMS APIs (see `US-020`)
