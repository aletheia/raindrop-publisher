# User Story: Metadata Enrichment and URL Cleaning

## ID
`US-008`

## Epic
`EPIC-2: Content Filtering, Sorting & Transformation`

## Story
**As a** publisher,  
**I want to** strip tracking parameters from URLs and enrich missing metadata,  
**So that** published links are privacy-respecting, clean, and complete.

---

## Acceptance Criteria

1. **URL Cleaning**:
   - When `clean_urls: true` is enabled, the system must strip tracking query parameters (e.g., `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `ref`, `fbclid`, `gclid`, `mc_eid`).
   - Canonical URL structures and non-tracking query parameters must be preserved.

2. **Domain & Metadata Extraction**:
   - The system must extract the normalized domain name (e.g. `example.com` from `https://www.example.com/post?id=1`).
   - The system must provide fallback values for missing titles, descriptions, or cover image URLs.
