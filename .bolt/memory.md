# Project memory

## Product intent & audience

- Estonian small business site (Soo Autogrupp) with a header top bar showing phone (+372 5551 1144), email (info@sooautogrupp.com) and hours (E-R: 8:00–16:00, L-P suletud).
- Audience: Estonian-speaking customers; holiday closures (21–27 Dec, 1 Jan; open 28–31 Dec) communicated on-page.

## Brand personality & voice

- Friendly, warm, personal — holiday greeting ("Häid pühi!") in customer-facing copy.
- Content in Estonian.

## Visual design & UX direction

- Site-wide holiday banner sits in the shared header, directly above the top bar with phone/email/hours — not on the Contact page (user explicitly corrected this).
- Banner style: red-to-green gradient, subtle snowflake pattern, 🎄 and 🎉 emojis; emoji use accepted so far, open to removal on request.
- Prefer matching existing site styles when adding new components.

## Decisions, constraints & rationale

- Framework: Vite + React.
- Closure messaging lives in the shared header so it's visible on every page immediately, not buried in the Contact page hours section.

## Open questions & assumptions

- Banner placement site-wide confirmed via header, but user may later want it limited to certain pages.
- Emoji decorations pending explicit confirmation.
- Banner is seasonal — no expiry mechanism; needs manual removal after holidays.