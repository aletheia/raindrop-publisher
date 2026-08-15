# Sort and Group Bookmarks for a Digest

## ID
`US-007`

## Priority
Must have

## Epic
`EPIC-2: Content Filtering, Sorting & Transformation`

## Depends on
`US-006`

## Story
**As a** blogger,  
**I want to** sort bookmarks and optionally group them by tag, domain, collection, type, or date,  
**so that** a digest reads in a predictable order.

---

## Acceptance Criteria

1. **Sorting**
   - Given `sort_by` is omitted, when items are prepared, then they are ordered by `created_desc`.
   - Given `sort_by` is one of `created_asc`, `created_desc`, `title_asc`, `title_desc`, `domain_asc`, `domain_desc`, or `score_desc`, when items are prepared, then that order is applied after filtering.
   - Given `sort_by` is any other value, when config is validated, then the process exits with a non-zero code and lists the allowed values.
   - Given two items compare equal for the chosen sort, when they are ordered, then the item with the lower Raindrop id comes first (stable, deterministic ties).

2. **Grouping**
   - Given `group_by` is omitted, when the template context is built, then `groups` is absent and `items` is the flat sorted list.
   - Given `group_by` is `domain`, `collection`, `type`, or `date`, when the context is built, then `groups` is an array of `{ key, items }` and each item appears in exactly one group.
   - Given `group_by` is `tag`, when an item has multiple tags, then it appears in one group per tag; given it has no tags, then it appears only in a group whose key is `untagged`.
   - Given `group_by` is `date`, when groups are built, then the key format is `YYYY-MM-DD` using the item `created` date in UTC, unless `group_date_unit` is `week` (`YYYY-Www`) or `month` (`YYYY-MM`).
   - Given `group_by` is set, when groups are emitted, then groups are ordered by key ascending and items inside each group keep the chosen sort.

3. **Limits**
   - Given `limit` is set, when items are prepared, then only the first N items after sorting (and before grouping) are kept.
   - Given `limit_per_group` is set and grouping is on, when groups are built, then each group is truncated to that many items after the group-internal sort.
   - Given `limit` is `0` or negative, when config is validated, then the process exits with a non-zero code.

## Out of scope
- Nested grouping (group by tag, then by date)
- Custom sort keys beyond the list above
