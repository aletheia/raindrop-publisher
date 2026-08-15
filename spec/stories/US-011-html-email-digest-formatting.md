# Render an HTML Email Digest

## ID
`US-011`

## Priority
Could have

## Epic
`EPIC-3: Template Engine & Formatting`

## Depends on
`US-009`

## Story
**As a** newsletter author,  
**I want to** render bookmarks as a self-contained HTML digest,  
**so that** I can paste the file into Substack, Buttondown, or Mailchimp without extra tooling.

---

## Acceptance Criteria

1. **Output**
   - Given an output `type` is `html`, when publish runs, then one HTML file is written to `destination`.
   - Given no custom template is set, when render runs, then the built-in digest template is used.

2. **Email-safe markup**
   - Given the built-in template is used, when the file is written, then CSS is inlined on elements (no required external stylesheet).
   - Given the built-in template is used, when the file is inspected, then it contains no `<script>` tags and does not require JavaScript to show titles and links.
   - Given cover or favicon URLs are present, when they are emitted, then they are absolute `http` or `https` URLs.

3. **Content**
   - Given items are rendered, when the HTML is written, then each item includes title (as a link to `url`), `domain`, and `excerpt` when excerpt is non-empty.
   - Given a cover URL is present, when the item is rendered, then an `<img>` uses that URL and an `alt` attribute equal to the item title.
   - Given a cover URL is missing, when the item is rendered, then no broken `<img>` is emitted.

4. **Custom template**
   - Given `template` points to an HTML file, when render runs, then that template is used with the same context as `US-009` digest mode.
   - Given the custom template is missing or invalid, when render starts, then the process exits with a non-zero code and prints the path.

## Out of scope
- Sending the email through SMTP or a newsletter API
- Guaranteeing pixel-identical rendering in every mail client
- AMP for Email
