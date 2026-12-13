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


## CP-HTML-07 — Arabic editorial reconciliation
Canonical review binding: `content/profile-ar.json`, 28 unique ordered P01–P28 entries, Arabic display copy only (no internal evidence records, source IDs or credentials). Source: current Notion Master Register proposed display copy, page P21 later owner reconciliation and P28 contact condition. Review draft, not approved final release. P04 founder message and P05 strategy explicitly pending approval. P08 title/name corrected; P09 remains separate; current combined legacy chart retained until CP-HTML-08. P03/P07/P16/P18/P19 preserve management/documentary qualifiers, P14 channel activation unverified, P15 CR309688, P17 registration57508, P20 optional India/China omitted, P21 HMC separate with management qualifier and no award inference, P23 no ISO claim, P24 ERP implementation in progress, P25 conditional future priorities. P28 phone omitted from review binding pending routing confirmation, retained in Notion; no QR. Public-facing content only; no private documentary material. Legacy JPG artwork may differ from binding until CP-HTML-08 replaces it. GATE-00 and owner release approvals remain unchanged. No Figma synchronization.


## CP-HTML-08 — HTML reconstruction
All 28 sections are now semantic HTML, 26 inner-page chrome bindings and two paired signature pages; zero full-page raster references. The legacy JPGs remain in the repository as historical material. Static page composition uses the CP-HTML-07 Arabic review binding, canonical templates, Tajawal, local icons and original corporate SVG assets. Missing authorized photos/portraits and partner marks use photo-free/text-only review layouts, not fabricated assets. This is a provisional editorial review fallback, not approval of those omissions for final release. No Figma pixel-level parity or browser/print QA claimed. Entity metric display sizes use the 34pt display variant for long identifiers rather than forcing a 40pt number into narrow columns. Final GATE-00 approval and asset evidence remain outstanding. CP-HTML-09 must measure rendered fit, typography, RTL/LTR, icon alignment, logo clearance, print page count and PDF geometry, and reconcile all visual/content differences.


## CP-V3.1 — owner editorial review, batches 1–2
All 28 pages updated; static Arabic content register synchronized. Semantic tokens and background geometry in css/tokens.css. Added original Pharma, Medical, AOUN and AIBSHER artwork; ORVEAX corporate mark and founder portrait still pending. P19 featured brand placement is an editorial priority, not confirmation of executed agreements. P03/P12 five sites per owner instruction; two unidentified locations pending. East African markets shown as targets pending status confirmation. HMC participation and shipment/industrial figures retain narrative evidence qualifiers, without footnote glyphs. No tender award asserted. P24 enterprise-wide digital transformation, Odoo one initiative. No screenshots/PDF export requested; visual acceptance not inferred. GATE-00 final release approval remains open.
