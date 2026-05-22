# bayut-ksa-strat-snapshots-data

Companion data repo for the **Bayut KSA Strat SL design-agent skill** (`design-agent-bayut-ksa-strat.skill`).

## Why is this a separate repo?

The Bayut KSA design-agent skill needs full-page snapshots of live bayut.sa (home, LPV, DPV, etc.) as ground truth when the PM asks to modify an existing surface. Each snapshot is 1+ MB of HTML; with assets they're ~10 MB. Platform skill-upload limits cap at ~1 MB total, so snapshots cannot live inside the `.skill` bundle.

The pattern: **skill = instructions (~200 KB, uploaded to the platform); this repo = data (~25 MB, hosted on GitHub, fetched on demand via `WebFetch`).**

## What's inside

```
bayut-ksa-strat-snapshots-data/
├── README.md                        ← you are here
├── snapshots/
│   ├── INDEX.md                     ← catalog with capture dates, URLs, file paths
│   ├── _shared-cdn/                 ← CDN assets shared across all snapshots (57 files: fonts, icons, CSS bundles)
│   ├── home/
│   │   ├── index.html               ← full home page snapshot, all CSS inlined, renders identical to live
│   │   ├── assets-manifest.json
│   │   └── assets/                  ← surface-unique assets (extracted from data URIs)
│   ├── lpv/
│   │   └── ... (same shape)
│   └── dpv/
│       └── ... (same shape)
└── templates-verbatim/              ← per-section templates extracted from the snapshots
    ├── strat-popular-searches.html
    ├── strat-trubroker-banner-home.html
    ├── strat-blog-cards.html
    ├── strat-featured-agencies.html
    ├── strat-lpv-filters.html
    ├── strat-lpv-listing-card.html
    ├── strat-lpv-location-pills.html
    ├── strat-lpv-sidebar-seo.html
    ├── strat-lpv-pagination.html
    ├── strat-lpv-bottom-seo.html
    ├── strat-dpv-agent-sidebar.html
    └── strat-dpv-amenities.html
```

Every file in here renders identical to live bayut.sa when opened in a browser, **provided the assets folder is reachable**. When the skill agent uses `WebFetch` to read these via raw.githubusercontent.com URLs, it gets the HTML text directly — no separate asset load is required for text-based DOM/CSS analysis.

## Setup — push to GitHub (one-time, per skill install)

The skill expects this data to be reachable at a public HTTPS URL. The standard pattern is to push to GitHub and use `raw.githubusercontent.com`.

### 1. Initialize the repo

```bash
cd bayut-ksa-strat-snapshots-data
git init -b main
git add .
git commit -m "Initial commit: home + LPV + DPV snapshots for Bayut KSA Strat SL"
```

### 2. Create the GitHub repo

Either via web UI at https://github.com/new (name it `bayut-ksa-strat-snapshots-data`, set to **Public**), or via CLI:

```bash
gh repo create bayut-ksa-strat-snapshots-data --public --source=. --remote=origin --push
```

If using the web UI, then:
```bash
git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/bayut-ksa-strat-snapshots-data.git
git push -u origin main
```

### 3. Verify a raw URL works

Open in a browser:
```
https://raw.githubusercontent.com/<YOUR-GITHUB-USERNAME>/bayut-ksa-strat-snapshots-data/main/snapshots/home/index.html
```

You should see the home page HTML (or, if your browser tries to render it, the home page itself).

### 4. Update the skill's SKILL.md with your `SNAPSHOTS_BASE_URL`

Open the skill's `SKILL.md`, find the line:

```
SNAPSHOTS_BASE_URL = https://raw.githubusercontent.com/<USER>/bayut-ksa-strat-snapshots-data/main
```

Replace `<USER>` with your GitHub username (same one as step 2). Save. Repack the .skill (`zip -rq <skill>.skill <skill>/`). Re-upload to the platform.

### 5. Smoke-test

Load the skill into a fresh Claude conversation. Ask:
> "Add a home loan calculator to the DPV."

The agent should respond with something like:
> "Let me fetch the current DPV structure for context..." followed by a `WebFetch` to `${SNAPSHOTS_BASE_URL}/snapshots/dpv/index.html`. If the fetch returns the HTML (no 404), the setup worked.

## Why is everything public?

The snapshots are captures of publicly-accessible pages (live bayut.sa is on the open web). There's nothing private about them. Public hosting is the simplest, fastest, and cheapest delivery mechanism.

If you need private hosting (e.g. for an internal-only product), swap GitHub for any HTTPS-accessible private static host (S3 with a signed-URL pattern, a private GitHub repo using `gh api` for content access, an internal nginx, etc.) and update the `SNAPSHOTS_BASE_URL` accordingly.

## How updates work

When the live bayut.sa changes substantially (new feature ships, design refresh, new page added):

1. Recapture the changed page(s) with SingleFile
2. Run the pipeline scripts (see `../design-agent-pipeline/scripts/`) to rebuild the affected snapshot folder + templates
3. `git add . && git commit -m "Refresh <surface> snapshot for <date>" && git push`
4. The skill picks up the new content automatically on next `WebFetch` (no skill re-upload needed unless SKILL.md itself changed)

If you change `SKILL.md` (e.g., new hard rule, new surface entry in the matrix), you DO need to re-upload the skill.

## Related

- The skill itself: `design-agent-bayut-ksa-strat.skill`
- The pipeline scripts that built this: `../design-agent-pipeline/scripts/`
- The porting playbook (for adapting this approach to other products): `../DESIGN-AGENT-PIPELINE-PLAYBOOK.md`

## Version

- 2026-05-22: Initial release. Home + LPV + DPV snapshots, 12 verbatim section templates. Dedup'd: data-URI extracts that matched CDN copies removed, CDN files shared across snapshots moved to `snapshots/_shared-cdn/`.
