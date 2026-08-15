# User Story: Fetch Highlights, Annotations, and Tags

## ID
`US-004`

## Epic
`EPIC-1: Raindrop.io Integration & Data Extraction`

## Story
**As a** PKM (Personal Knowledge Management) practitioner,  
**I want to** retrieve user highlights, color codes, annotations, and tags associated with each bookmark,  
**So that** my published notes include rich quotes and personal context.

---

## Acceptance Criteria

1. **Highlight Extraction**:
   - The system must fetch all highlights associated with each bookmark via Raindrop's `/rest/v1/highlights/{raindrop_id}` endpoint or embedded highlight payload.
   - Extracted highlight fields must include: highlight text (`text`), color (`color`), personal note (`note`), and creation timestamp (`created`).

2. **Tags Extraction**:
   - The system must extract all tags as a clean array of strings (`tags: ["tag1", "tag2"]`).
   - The system must support preserving tag casing or normalizing to lowercase via configuration.

3. **Data Availability**:
   - Highlights and tags must be exposed directly in the template context object for rendering.
