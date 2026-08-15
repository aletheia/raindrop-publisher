# User Story: HTML and Email Digest Formatting

## ID
`US-011`

## Epic
`EPIC-3: Template Engine & Formatting`

## Story
**As a** newsletter creator,  
**I want to** render bookmarks into responsive, styled HTML templates,  
**So that** I can send or embed bookmark digests in email newsletters (Substack, Buttondown, Mailchimp).

---

## Acceptance Criteria

1. **Email-Safe Markup**:
   - The system must support rendering bookmarks into email-compatible HTML with inline CSS styling.
   - Link cards must render cleanly across mobile and desktop email clients.

2. **Custom HTML Templates**:
   - Users must be able to provide custom HTML templates or override existing card layouts.

3. **Rich Visual Cards**:
   - When cover images and domain favicons are present, they must be formatted into clean responsive preview cards.
