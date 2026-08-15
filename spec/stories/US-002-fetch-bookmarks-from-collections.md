# User Story: Fetch Bookmarks from Specific Collections

## ID
`US-002`

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Story
**As a** content curator,  
**I want to** fetch bookmarks from specified Raindrop collection IDs, system collections, or collection names,  
**So that** I only pull and publish the bookmarks relevant to my publication.

---

## Acceptance Criteria

1. **Collection Selection**:
   - The system must support fetching bookmarks by numeric collection ID (e.g., `123456`).
   - The system must support fetching from system collections: `0` (All bookmarks), `-1` (Unsorted), and `-99` (Trash).
   - The system must support resolving collection names (e.g., `"Tech News"`) to their corresponding IDs automatically.

2. **Nested Collections**:
   - The system must support an `include_children: true|false` flag to recursively retrieve bookmarks from nested sub-collections.

3. **Automatic Pagination**:
   - The system must handle Raindrop's API pagination (50 items per page limit) automatically until all matching bookmarks are retrieved.
   - The system must honor an optional `max_items` limit if specified in the configuration.
