# User Story: Authenticate with Raindrop.io API

## ID
`US-001`

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Story
**As a** user or developer,  
**I want to** authenticate securely with the Raindrop.io API using an API token,  
**So that** raindrop-publisher can access my private and public bookmarks and collections on my behalf.

---

## Acceptance Criteria

1. **Token Input Methods**:
   - The system must accept the Raindrop API token via environment variable `RAINDROP_TOKEN`.
   - The system must accept the token via the command-line flag `--token <token>`.
   - The system must accept the token via the configuration file (`auth.token` field).

2. **Authentication Validation**:
   - When the application starts, it must validate the token against the Raindrop.io `/rest/v1/user` endpoint.
   - If the token is valid, the application proceeds with execution and logs the authenticated username in debug logs.
   - If the token is invalid, expired, or missing, the application must immediately exit with a non-zero exit code and display a clear, actionable error message.

3. **Security & Redaction**:
   - The system must never print or log the raw API token in standard output, error output, or log files.
