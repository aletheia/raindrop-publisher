# Generate RSS, Atom, and JSON Feeds

## ID
`US-010`

## Priority
Should have

## Epic
`EPIC-3: Template Engine & Formatting`

## Depends on
`US-007`, `US-012`

## Story
**As a** feed curator,  
**I want to** write filtered bookmarks to RSS 2.0, Atom 1.0, or JSON Feed files,  
**so that** people can follow the list in a feed reader.

---

## Acceptance Criteria

1. **Format selection**
   - Given an output `type` is `feed` and `format` is `rss`, `atom`, or `json`, when publish runs, then a single file is written to the configured `destination`.
   - Given `format` is omitted, when config is validated, then it defaults to `rss`.
   - Given `format` is any other value, when config is validated, then the process exits with a non-zero code.

2. **Validity**
   - Given `format: rss`, when the file is written, then it is well-formed XML and includes an `<rss version="2.0">` document with a `<channel>`.
   - Given `format: atom`, when the file is written, then it is well-formed XML and uses the Atom 1.0 namespace (`http://www.w3.org/2005/Atom`).
   - Given `format: json`, when the file is written, then it is valid JSON with `"version": "https://jsonfeed.org/version/1.1"`.
   - Given there are zero items, when the file is written, then the feed is still valid and contains an empty item list.

3. **Channel metadata**
   - Given `feed_metadata.title`, `description`, and `link` are set, when the feed is written, then those values appear as the feed title, subtitle/description, and home page link.
   - Given `language` is omitted, when the feed is written, then the language is `en`.
   - Given the feed is written, when timestamps are emitted, then `lastBuildDate` / `updated` is the run time in UTC.

4. **Items**
   - Given an item is written, when the entry is built, then it includes title, link, a stable id (`guid` / `id` derived from the Raindrop id, not the URL), publication date from `created`, and a description or `content_html` from `excerpt` (or `note` if excerpt is empty).
   - Given the item has a `cover` URL, when the entry is built, then that URL is included as an enclosure or image field appropriate to the format.
   - Given two runs process the same raindrop, when ids are compared, then the feed id is identical.

## Out of scope
- Calling the W3C validator over the network during the run
- Podcast-specific RSS extensions beyond a single cover enclosure
