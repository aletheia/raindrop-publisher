# Clean Tracking Parameters and Fill Missing Link Metadata

## ID
`US-008`

## Priority
Should have

## Epic
`EPIC-2: Content Filtering, Sorting & Transformation`

## Depends on
`US-002`

## Story
**As a** publisher,  
**I want** bookmark URLs stripped of tracking parameters and missing fields filled from Raindrop data,  
**so that** published links stay readable and do not leak campaign identifiers.

---

## Acceptance Criteria

1. **URL cleaning**
   - Given `clean_urls` is omitted or `true`, when an item is built, then these query parameters are removed from `url`: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `utm_id`, `ref`, `fbclid`, `gclid`, `gbraid`, `wbraid`, `mc_cid`, `mc_eid`.
   - Given a URL has other query parameters, when cleaning runs, then those parameters and the URL path, fragment, and scheme are left unchanged.
   - Given `clean_urls: false`, when an item is built, then the original Raindrop link is used as `url`.

2. **Domain**
   - Given a URL is `https://www.example.com/post?id=1`, when the item is built, then `domain` is `example.com` (scheme, port, path, query, fragment, and a leading `www.` are not part of `domain`).
   - Given the URL cannot be parsed, when the item is built, then `domain` is `""` and a warning names the raindrop id.

3. **Fallbacks (no live page scrape)**
   - Given Raindrop provides `title`, `excerpt`, or `cover`, when the item is built, then those values are used as-is.
   - Given `title` is missing or blank, when the item is built, then `title` falls back to `domain` if domain is non-empty, otherwise to the cleaned URL.
   - Given `excerpt` is missing, when the item is built, then `excerpt` is `""`.
   - Given `cover` is missing, when the item is built, then `cover` is `null`.

## Out of scope
- Fetching Open Graph tags from the destination website
- Expanding shortened URLs
- Changing the path or host of the bookmark
