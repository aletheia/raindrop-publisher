# Include Highlights, Notes, and Tags with Each Bookmark

## ID
`US-004`

## Priority
Should have

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Depends on
`US-002`

## Story
**As a** knowledge worker,  
**I want to** export each bookmark's tags, highlights, and notes,  
**so that** published files keep the quotes and context I captured in Raindrop.

---

## Acceptance Criteria

1. **Tags**
   - Given a raindrop has tags, when the item is built, then `tags` is an array of strings in the original Raindrop order.
   - Given a raindrop has no tags, when the item is built, then `tags` is `[]` (the field is present, not omitted).
   - Given `tags.normalize` is `lowercase`, when the item is built, then every tag is lowercased; given the setting is omitted, then original casing is kept.

2. **Highlights and notes**
   - Given a raindrop has highlights, when the item is built, then the app loads them from `GET /rest/v1/raindrop/{id}/highlights` (or the documented equivalent Raindrop highlights endpoint).
   - Given highlights are returned, when the item is built, then each highlight includes `text`, `color`, `note`, and `created`.
   - Given a raindrop has no highlights, when the item is built, then `highlights` is `[]`.
   - Given the raindrop `note` field is set, when the item is built, then that string is available as `note` on the item (separate from highlight notes).

3. **Failures**
   - Given the highlights request fails with a transient error, when retries from `US-005` are exhausted, then the item is still published with `highlights: []` and a warning names the raindrop id.
   - Given the highlights request fails with HTTP 401 or 403, when the error is received, then the run stops with a non-zero exit (auth failure is not skipped).

4. **Template context**
   - Given a template is rendered, when the context is built, then `item.tags`, `item.note`, and `item.highlights` are available without extra lookups.

## Out of scope
- Writing highlights or tags back to Raindrop
- Highlight color mapping beyond the values Raindrop returns
