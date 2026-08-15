# Fetch Bookmarks from Configured Collections

## ID
`US-002`

## Priority
Must have

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Depends on
`US-001`

## Story
**As a** content curator,  
**I want to** fetch bookmarks from named or numbered Raindrop collections,  
**so that** only the collections I publish from are pulled.

---

## Acceptance Criteria

1. **Collection selection**
   - Given `source.collections` lists a numeric id, when sync runs, then bookmarks are requested from `GET /rest/v1/raindrops/{id}`.
   - Given a collection is identified only by `name`, when sync starts, then the app resolves that name to an id via the collections API before fetching raindrops.
   - Given two collections share the same name, when name resolution runs, then the process exits with a non-zero code and lists the matching ids so the user can set an explicit id.
   - Given a configured id or name does not exist, when resolution or fetch runs, then the process exits with a non-zero code and names the missing collection.

2. **System collections**
   - Given a collection id of `0`, `-1`, or `-99`, when fetch runs, then the app treats them as Raindrop system collections (All, Unsorted, Trash) and does not try to resolve them as names.

3. **Nested collections**
   - Given `include_children` is omitted, when fetch runs, then only the listed collection is queried (`include_children` defaults to `false`).
   - Given `include_children: true`, when fetch runs, then bookmarks from descendant collections are included and each item retains its own collection id and title.

4. **Pagination and limits**
   - Given a collection has more than 50 raindrops, when fetch runs, then the app requests successive `page` values (Raindrop max 50 items per page) until a page returns fewer than 50 items or `max_items` is reached.
   - Given `max_items` is set, when fetch runs, then the app stops requesting further pages once that many items have been collected.
   - Given a collection contains zero raindrops, when fetch completes, then the run succeeds with an empty item list and does not treat emptiness as an error.

## Out of scope
- Creating, renaming, or deleting collections
- Fetching from another user's public collection without a token that can read it
