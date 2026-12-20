# Project memory

## Product intent & audience

- Site for a small business (likely Estonian) with a Contact page featuring contact info and opening hours sections.
- Audience: Estonian-speaking customers; holiday closure announcements are communicated on-page (banner states closures 21–27 Dec and 1 Jan, open 28–31 Dec).

## Brand personality & voice

- Friendly, warm, personal — holiday greeting ("Häid pühi!") used in customer-facing copy.
- Content written in Estonian.

## Visual design & UX direction

- Holiday banner added above the contacts/hours section on the Contact page:
  - Red-to-green gradient background, subtle snowflake pattern, Christmas tree 🎄 and party 🎉 emoji flanking the message.
  - Emoji use accepted so far, but user may prefer none — open to removal on request.
- Prefer banners/styles that match existing site look; check current styles before adding new components.

## Decisions, constraints & rationale

- Framework: Vite + React.
- Holiday/closure messaging is displayed as a prominent top-of-page banner rather than buried in the hours section, so visitors see it immediately.

## Open questions & assumptions

- Assumed the banner should only appear on the Contact page (where hours live); may need sitewide placement instead.
- Emoji decorations pending user confirmation.
- Banner is seasonal — likely needs removal after the holiday period; no expiry mechanism exists yet.