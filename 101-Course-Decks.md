# 101 Course Decks

The ImpactMojo 101 Series is **40 free foundational courses** on development methods, theory, and practice — a curated curriculum for early-career practitioners across South Asia. Each course has a slide deck (some native HTML, some hosted on Gamma) plus a curated reading list.

**Landing page:** [/101-courses/](https://www.impactmojo.in/101-courses/) (short URL: `/101` redirects)

## Two deck formats

| Format | Count | Hosting | Features |
|---|---|---|---|
| **Native HTML decks** | 7 | Self-hosted on impactmojo.in | ECharts visualisations, dark mode, fullscreen, responsive scaling, runtime overflow detection, end-slide CTAs to flagship + sibling 101s |
| **Gamma-hosted decks** | 31 | gamma.app via API | Indian folk-art illustrations matched to learning track, PDF export available |
| **Coming soon** | 2 | — | Queued |

## The 7 Native HTML Decks (impactmojo-hosted)

Built with a custom slide engine — 1280×720 viewport, scaled to fit window, ECharts 5.5.0 data slides, runtime auto-compact for content-heavy slides, auto-spacious for sparse slides.

| Deck | Slides | Charts | URL |
|---|---|---|---|
| Climate Essentials 101 | 103 | 3 ECharts (CO₂ Sankey, NASA GISTEMP area, per-capita bar) | [climate-essentials.html](https://www.impactmojo.in/101-courses/climate-essentials.html) |
| Development Economics 101 | 103 | 3 ECharts (S Asia GDP panel, India transformation Sankey, sectoral GDP area) | [dev-economics.html](https://www.impactmojo.in/101-courses/dev-economics.html) |
| Inequality Basics 101 | 103 | 3 ECharts (Top-10% area, Lorenz curve, top-1% cross-country bar) | [inequality-basics.html](https://www.impactmojo.in/101-courses/inequality-basics.html) |
| MEL Basics 101 | 103 | 3 ECharts (methods bubble panel, indicator graph, ToC node-link) | [mel-basics.html](https://www.impactmojo.in/101-courses/mel-basics.html) |
| Public Finance & Budgeting 101 | 103 | 3 ECharts (Union Budget Sankey, debt panel, Tax-to-GDP bar) | [public-finance-budgeting.html](https://www.impactmojo.in/101-courses/public-finance-budgeting.html) |
| Social Margins 101 | 113 | 3 ECharts (identity-intersection chord, atrocity panel, MPI by group bar) | [social-margins.html](https://www.impactmojo.in/101-courses/social-margins.html) |
| Work, Labour & Livelihoods 101 | 103 | 3 ECharts (sector area, formal/informal Sankey, FLFPR line) | [work-labour-livelihoods.html](https://www.impactmojo.in/101-courses/work-labour-livelihoods.html) |

### Native deck features (since v10.23)

- **End-slide standardisation**: every native deck ends with a gradient "Thank You" slide carrying 3 themed CTAs (flagship course / sibling 101 / All 101 Courses) and CC BY-NC-SA meta footer.
- **Section dividers**: numbered with track-coloured accent + section title.
- **Real `<table class="ctable">` elements**: inside vertical borders, `vertical-align:top`, dark-mode aware.
- **ECharts data slides**: each carries a context paragraph + full-width chart canvas + amber-callout takeaway. Chart types include sankey, chord, area, line panel, bubble panel, force-directed graph (no pies).
- **Runtime overflow detection** (v10.23.22): JS observes `scrollHeight > clientHeight` on the active slide and applies `.compact` (then `.ultra-compact` if still overflowing). Re-runs on slide change + window resize.
- **Auto-spacious mode**: sparse slides (<420 chars) get larger fonts so they don't look underfilled.
- **Slide-header logo**: links to `/101-courses/` (the 101 Series landing) — single click back from any slide.
- **Fullscreen button**: visible pill at top-right with theme-aware contrast.

## Art Styles by Learning Track (Gamma decks)

Each Gamma-hosted deck uses a distinct Indian folk art tradition for visual identity:

| Track | Art Style | Origin | Visual Character |
|-------|-----------|--------|-----------------|
| MEL & Research | Warli | Maharashtra | Geometric figures, triangles, circles |
| Data & Technology | Gond | Madhya Pradesh | Intricate dot patterns, nature motifs |
| Policy & Economics | Kalamkari | Andhra Pradesh | Flowing narrative scenes, fine linework |
| Gender & Equity | Madhubani | Bihar | Bold colors, symmetrical patterns |
| Health & Communication | Pattachitra | Odisha | Detailed mythological scenes, borders |
| Philosophy & Governance | Pichwai | Rajasthan | Temple art, lotus motifs, rich palette |

## Section 12 (Social Margins): The Other Vectors

Social Margins 101 was expanded in v10.23.14 with a new Section 12 — "The Other Vectors: A South Asian Survey" (10 net-new slides) — covering tribal/Adivasi, religion, gender (broader), sexuality & queer/trans, disability, region & language, class, migration & statelessness, plus a closing practitioner toolkit. Each primer carries structural framing, foundational voices, key indicators, constitutional/statutory architecture, and intersectional cautions.

The deeper expansion of these vector primers into full sections (3-5 slides each) is tracked as **phase 2** for future releases.

## Registry & metadata

- **NotebookLM AI Companions**: 11 of 12 flagships have a paired NotebookLM notebook (registry: `data/notebooklm-registry.json`). Pubchoice notebook still pending.
- **Resources & Practice cross-link section** (v10.23.16): every flagship course page surfaces 7 colour-coded resource cards (Lab, NotebookLM, 101 Decks, BookCompanions, Handouts, Dojos, Premium).
- **Sitemap**: every native deck + the landing page is indexed in `sitemap.xml`.

## Access pattern

- **Landing**: `/101-courses/` — 40-card grid with native HTML / Slide Deck / Coming Soon filter chips, search, hero stats
- **Native deck**: `/101-courses/{slug}.html` (e.g. `dev-economics.html`)
- **Short URL**: `/101` redirects to `/101-courses/`

## Related docs

- [Content Guide](Content-Guide)
- [Architecture](Architecture)
- [Changelog](Changelog) — see v10.23.13-23 for the native deck quality push
