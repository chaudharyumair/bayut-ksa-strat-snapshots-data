# Snapshots — Bayut KSA Consumer Frontend

> Full-page captures of live bayut.sa pages, processed for offline rendering and component extraction.
> Source of truth for visual fidelity. The agent reads these when working on existing screens.

---

## What's here

Each subfolder is one captured page:

| Page | Path | URL captured |
|---|---|---|
| Home (EN) | `home/index.html` | `https://www.bayut.sa/en/` |
| LPV — Properties for Sale, KSA (EN) | `lpv/index.html` | `https://www.bayut.sa/en/for-sale/properties/ksa/` |
| DPV — Office in Al Suwaidi (sample, EN) | `dpv/index.html` | `https://www.bayut.sa/en/property/details-87869813.html` |
| _Agent Directory / Agent Detail_ | _pending_ | _will be added when user provides HTML_ |

---

## Anatomy of a snapshot folder

```
snapshots/home/
├── index.html              ~1.1 MB. Full DOM + all CSS inlined (page's <style> blocks + 6 lazy-loaded CDN bundles). Opens standalone in a browser, renders identical to live bayut.sa.
├── assets-manifest.json    Manifest of every extracted asset (file → mime → bytes).
└── assets/
    ├── *.svg / *.webp / *.jpg / *.png / *.woff2    83 deduplicated assets extracted from base64 data URIs originally inlined in the page's <style> blocks.
    └── cdn/                                         57 CDN files fetched from www.bayut.sa/assets/ (lazy-loaded CSS bundles, web fonts, icon SVGs, illustration backgrounds).
```

---

## When the agent uses snapshots

| Situation | Action |
|---|---|
| PM brief mentions an existing surface ("redesign the home", "add a chip to the Featured Agencies row") | Read the relevant `snapshots/<surface>/index.html` for ground-truth measurements, DOM structure, real copy, real assets. |
| Need to extract a new component for the template library | Use the snapshot as source. See the extraction procedure in `references/snapshot-extraction-procedure.md`. |
| Building a prototype from scratch (no existing surface to refer to) | Skip snapshots. Use templates + brand tokens + page anatomy. |
| Verifying a measurement claimed in a reference doc | Cross-check against the snapshot's computed DOM. |

---

## Snapshots vs. templates — what's the difference?

| | Snapshots | Templates |
|---|---|---|
| **Format** | Full page, original DOM + all inlined CSS | Per-section, ready to paste |
| **Class names** | Hashed (Next.js: `_6fe82496`) | Mixed — verbatim for snapshot-extracted templates; semantic for hand-written ones |
| **Size** | ~1 MB per page | 6 KB–1 MB per template (depends on whether hand-written or snapshot-extracted) |
| **Purpose** | Read-only reference for visual ground truth | Drop-into-prototype building blocks |
| **Where used** | Agent reads during context loading | Agent copies into prototype output |

---

## Two kinds of templates (related)

Templates in `templates/strat-*.html` come in two flavours:

- **Hand-written semantic templates** (`strat-navbar.html`, `strat-footer.html`, `strat-property-card.html`, etc.) — Small (under 50 KB). Clean semantic class names. Hand-authored against brand tokens. Use when building new prototypes.
- **Snapshot-extracted verbatim templates** (`strat-homepage.html`, `strat-popular-searches.html`, `strat-blog-cards.html`, etc.) — Large (1 MB). Original Next.js hashed class names. Lifted directly from the snapshot with full CSS context preserved. Use when modifying existing surfaces and pixel-faithful match is required.

When both exist for the same surface, prefer the hand-written one for greenfield work and the snapshot-extracted one for surface modifications.

---

## How snapshots were built (for future captures)

1. PM captures the live page via the SingleFile browser extension → `~/Downloads/<page>.html`
2. Run the extraction pipeline (see `references/snapshot-extraction-procedure.md`):
   - Extract base64 data URIs to external `assets/` files (massive size reduction, dedup'd by SHA1)
   - Fetch lazy-loaded CDN CSS bundles from `https://www.bayut.sa/assets/` and inline as `<style>` blocks before `<body>`
   - Fetch all `/assets/<file>` references (icons, fonts, illustrations) into `assets/cdn/`
   - Rewrite `/assets/<file>` → `assets/cdn/<file>` so paths resolve locally
   - Pretty-print HTML for readability
3. Drop the result under `snapshots/<surface>/` and update this INDEX.

---

## Version

| Date | Captured | Notes |
|---|---|---|
| 2026-05-22 | bayut.sa/en/property/details-87869813.html (DPV, EN) | First DPV capture (sample property: Al Suwaidi office). 4.0 MB SingleFile → 1.1 MB + 8.4 MB assets folder (split 75 inline + 53 CDN, 50 reused from home cache). 4 CDN CSS bundles loaded by DPV (main.desktop + 3 DPV-specific: propertyPermitsInformation, reportForm, socialShareDropdown). |
| 2026-05-22 | bayut.sa/en/for-sale/properties/ksa/ (LPV, EN) | First LPV capture. 5.6 MB SingleFile → 1.4 MB + 9.1 MB assets folder (split 96 inline + 57 CDN, 50 reused from home cache). Source page: 91,938 listings across all KSA. |
| 2026-05-22 | bayut.sa/en/ (Home, EN) | Initial home capture. 9.3 MB SingleFile → 1.1 MB + 9.4 MB assets folder (split 83 inline + 57 CDN). |
