# Filter Bookmarks Before Publishing

## ID
`US-006`

## Priority
Must have

## Epic
`EPIC-2: Content Filtering, Sorting & Transformation`

## Depends on
`US-002`

## Story
**As a** content curator,  
**I want to** keep only bookmarks that match my tag, type, and importance rules,  
**so that** drafts and private items never appear in a published digest.

---

## Acceptance Criteria

1. **How filters combine**
   - Given more than one filter is set, when items are evaluated, then an item is kept only if it satisfies every configured filter (logical AND across filter fields).
   - Given a filter field is omitted, when items are evaluated, then that field does not restrict results.

2. **Tags**
   - Given `include_tags` is set, when an item is evaluated, then it is kept only if at least one of its tags matches one listed value (logical OR within the list).
   - Given `exclude_tags` is set, when an item has any matching tag, then it is dropped even if it matched `include_tags`.
   - Given tag comparison runs, when values differ only by case, then they are treated as the same tag.

3. **Importance and type**
   - Given `important_only: true`, when an item is evaluated, then it is kept only if Raindrop marks it important / favorite.
   - Given `important_only` is omitted or `false`, when items are evaluated, then importance is ignored.
   - Given `types` is set, when an item is evaluated, then it is kept only if its Raindrop `type` is in that list.
   - Given `types` contains an unknown value, when config is validated, then the process exits with a non-zero code and lists the allowed types: `link`, `article`, `image`, `video`, `document`, `audio`.

4. **Search query**
   - Given `filters.query` is set, when fetch runs, then that string is sent as the Raindrop search `search` parameter (for example `#newsletter created:>2026-01-01`).
   - Given Raindrop rejects the query, when the API returns an error, then the process exits with a non-zero code and includes the query in the error (no token).

5. **Empty result**
   - Given every item is filtered out, when the run completes, then it succeeds, publishes nothing, and the summary reports `fetched`, `filtered`, and `published` counts.

## Out of scope
- Arbitrary boolean expression trees beyond the AND-across-fields / OR-within-`include_tags` rules above
- Filtering on highlight text
