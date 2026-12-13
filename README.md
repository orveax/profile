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


## CP-HTML-06 — Brand assets and photography (review)
Four original Arabic corporate SVG variants were imported from the controlled brand source identified in Notion Evidence, Original Assets & Release Gates (2026-12-13). The source bytes were retained; no CSS recoloring or mirroring. Dark P01 uses original Arabic white horizontal lockup, P08 uses original primary symbol. P28 and other raster pages remain unchanged pending reconstruction. Review cover width 64mm, original aspect 870.11:322.72; compact symbol 9mm provisional. DG01 minimum/clear-space and paired P01/P28 geometry remain open; not brand approval.

Photography: PT01 candidate owner-supplied portrait has not been imported; original binary and publication consent remain pending. PT02–08 and PH01–05 authentic original imagery remain pending. Notion lists five illustrative stock candidates; no stock image imported or represented as actual company staff/facility. Use only authorized source and a visible illustrative caption if specifically approved for review. Partner marks remain unbound pending exact asset/usage verification; no fabricated logos or certifications. Retain old raster artwork and brand.png for history. No private documents, consent records or source IDs committed. GATE-00 remains locked; final release not approved.
