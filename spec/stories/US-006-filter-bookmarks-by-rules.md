# User Story: Filter Bookmarks by Rules

## ID
`US-006`

## Epic
`EPIC-2: Content Filtering, Sorting & Transformation`

## Story
**As a** content curator,  
**I want to** filter bookmarks based on tags, star status, and content types,  
**So that** only relevant, publication-ready bookmarks are included in the output.

---

## Acceptance Criteria

1. **Tag Filtering**:
   - The system must support `include_tags` (all matching items must have at least one of the specified tags).
   - The system must support `exclude_tags` (any items containing these tags are excluded).

2. **Flag & Type Filtering**:
   - The system must support filtering by favorite/important status (`important_only: true|false`).
   - The system must support filtering by media/content types (`types: ["link", "article", "video", "document", "audio", "image"]`).

3. **Custom Raindrop Query Syntax**:
   - The system must support raw Raindrop search strings (e.g. `"#newsletter created:>2026-01-01"`).
