# Authenticate with Raindrop.io API

## ID
`US-001`

## Priority
Must have

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Depends on
None

## Story
**As a** publisher,  
**I want to** authenticate with Raindrop.io using an API token,  
**so that** raindrop-publisher can read my bookmarks without storing a password.

---

## Acceptance Criteria

1. **Token sources and precedence**
   - Given a token is supplied by more than one source, when the app starts, then it uses this order: `--token` flag, then `RAINDROP_TOKEN` environment variable, then `auth.token` in the config file.
   - Given no token is supplied by any source, when a command that calls the API runs, then the process exits with a non-zero code and an error that names the three accepted sources.

2. **Validation**
   - Given a token is present, when `sync`, `preview`, or `validate` runs, then the app calls `GET /rest/v1/user` before fetching bookmarks.
   - Given the API returns HTTP 200, when validation succeeds, then the run continues and a debug log includes the authenticated user login (not the token).
   - Given the API returns HTTP 401 or 403, when validation fails, then the process exits with a non-zero code and the message states that the token is invalid or expired.
   - Given the API is unreachable, when validation fails, then the process exits with a non-zero code and the message states that Raindrop.io could not be reached (distinct from an invalid-token error).

3. **Commands that skip validation**
   - Given `--help` or `--version` is invoked, when the process runs, then it does not call the Raindrop API and does not require a token.

4. **Redaction**
   - Given any log level including `debug`, when the app writes stdout, stderr, or log files, then the raw token never appears.
   - Given an error message includes a request URL or header dump, when that output is printed, then the token is replaced with `***`.

## Out of scope
- Interactive OAuth2 browser login
- Refresh-token rotation
- Multi-account profiles
