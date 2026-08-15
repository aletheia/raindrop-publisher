# User Story: Sort and Group Bookmarks

## ID
`US-007`

## Epic
`EPIC-2: Content Filtering, Sorting & Transformation`

## Story
**As a** blogger creating a curated digest,  
**I want to** sort and group bookmarks by criteria such as date, tag, domain, or collection,  
**So that** my published digest is structured, readable, and well-organized.

---

## Acceptance Criteria

1. **Sorting Capabilities**:
   - The system must support sorting by:
     - `created_asc` / `created_desc`
     - `title_asc` / `title_desc`
     - `domain_asc` / `domain_desc`
     - `score_desc` (Raindrop importance/sort order)

2. **Grouping Capabilities**:
   - The system must support grouping bookmarks into nested data structures by:
     - `tag` (primary tag or all matching tags)
     - `domain` (e.g. github.com, nytimes.com)
     - `collection`
     - `type` (article, video, etc.)
     - `date` (day, week, or month)

3. **Limit Constraints**:
   - The system must support setting a `limit` on the total number of bookmarks or items per group.
