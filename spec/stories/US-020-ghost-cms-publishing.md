# Create a Ghost Draft or Post from a Digest

## ID
`US-020`

## Priority
Should have

## Epic
`EPIC-4: Publishing Targets & Exporters`

## Depends on
`US-009`

## Story
**As a** blogger,  
**I want** a rendered digest sent to the Ghost Admin API,  
**so that** I can finish and publish the post in Ghost instead of copying Markdown by hand.

---

## Acceptance Criteria

1. **Create post**
   - Given an output `type` is `ghost`, when publish runs, then the app creates one post via the Ghost Admin API using the rendered Markdown (or HTML) body.
   - Given `status` is omitted, when the post is created, then it is created as `draft`.
   - Given `status` is `draft` or `published`, when the post is created, then that status is sent to Ghost.
   - Given `status` is any other value, when config is validated, then the process exits with a non-zero code.

2. **Auth and identity**
   - Given `api_url` and `admin_api_key` are set (key may come from `${GHOST_ADMIN_API_KEY}`), when the request is sent, then the app authenticates with the Ghost Admin API JWT flow.
   - Given the key is missing or Ghost returns HTTP 401 or 403, when the request fails, then the process exits with a non-zero code and the key is not logged.

3. **Idempotency**
   - Given a digest for the same destination path / slug was already created in a previous successful run, when sync runs again with no new items, then the app does not create a second empty post.
   - Given `on_conflict` is `skip` (default) and a post with the same slug exists, when publish runs, then no new post is created.
   - Given `on_conflict` is `overwrite` and a post with the same slug exists, when publish runs, then that post is updated rather than duplicated.

4. **Dry run and errors**
   - Given `--dry-run` or `preview` is used, when Ghost publishing would run, then no Ghost API write is sent.
   - Given Ghost returns HTTP 5xx or a timeout, when retries remain, then the app retries up to 3 times; after exhaustion the process exits non-zero and sync state is not updated.

## Out of scope
- WordPress, Hashnode, DEV.to, or other CMS APIs
- Uploading cover images to Ghost's media library
- Updating posts by title match rather than slug
