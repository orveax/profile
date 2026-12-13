# Sahtna Corporate Profile — Arabic

Standalone A4 corporate profile for review and browser PDF export. Not a corporate website.

## Working rules
- Work directly on `main` only. Do not create other branches or pull requests.
- Keep the structure minimal: `index.html`, `css/`, `images/`, and this README.
- Preserve 28 Arabic pages and their order. Notion is the content/design reference.
- No build system, backend or additional framework. Retain existing Bootstrap RTL.
- The supplied HTML is the baseline; visual corrections and original asset verification are separate from initial import.
- Cloudflare Pages hosts the review document; final PDF release requires approval. Do not commit private source records or credentials.

Print in the browser: A4 portrait, scale 100%, margins none, background graphics enabled, headers/footers disabled.


# CP-HTML-05 — component implementation (review)
Source: Notion 02 Canonical Design System V3.0 and 03 Component Families & Master Templates, read 2026-12-13.
- `images/icons.svg`: 24 original, locally authored outline SVG symbols; 24×24, stroke 1.75, round caps/joins, currentColor. Not an external icon pack or a Figma export. Only meaningful directional icons may use data-directional=true. Logos/photos are not icons.
- `css/components.css`: CF01–CF12 shared CSS interfaces; CF01 reuses existing inner header/body/footer from profile.css. Grid 1–4 columns, cards compact/standard/feature, semantic light/dark, original portrait/media aspect ratios, distinct connector/border widths. Existing Tajawal type roles required in markup.
- Example: a capability article uses cp-component cp-card cf04, data-size="standard"; heading cp-heading with svg.cp-icon and h3.type-component-title; p.type-body-secondary. Use href="images/icons.svg#factory" in svg use. Decorative icon aria-hidden=true focusable=false; standalone meaningful icon needs accessible name.
- Current live binding: P08 heading uses users icon and existing diagram cards use canonical border/radius/connectors. Remaining 26 raster pages unchanged. No dummy portraits/partner logos, no invented reporting relationships, no approval claims.
- CF08 full-media layout only for approved original photo, requires exact 231mm body; no fabricated assets. CF10 logo slots require real source and permission. CF11 keeps qualifiers as text. No synthetic ISO badges.
- Browser/print visual QA and full per-page binding are pending CP-HTML-08/09. GATE-00 and final release approvals unchanged.
