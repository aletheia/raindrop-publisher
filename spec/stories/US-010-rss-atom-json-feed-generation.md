# User Story: RSS, Atom, and JSON Feed Output

## ID
`US-010`

## Epic
`EPIC-3: Template Engine & Formatting`

## Story
**As a** feed curator,  
**I want to** generate RSS 2.0, Atom 1.0, and JSON Feed files from curated bookmarks,  
**So that** subscribers can read and follow my curated links using standard RSS feed readers.

---

## Acceptance Criteria

1. **Standard Specifications**:
   - Generated RSS 2.0 XML must pass standard RSS validation (W3C Feed Validation Service).
   - Generated Atom 1.0 XML must conform to RFC 4287.
   - Generated JSON Feed must conform to JSON Feed Specification v1.1.

2. **Feed & Item Metadata**:
   - Feed channel headers must include configurable `title`, `description`, `link`, `language`, and `lastBuildDate`.
   - Each feed item must include `title`, `link`, `guid`/`id`, `pubDate`/`date_published`, `description`/`content_html`, and enclosure/image media if a cover exists.

3. **Output Destination**:
   - The generated feed file must be written to the configured destination path (e.g. `./public/feed.xml`).
