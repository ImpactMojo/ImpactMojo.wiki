# 101 Course Decks

The ImpactMojo 101 Series is a curriculum of **free foundational courses** on development methods, theory, and practice for early-career practitioners across South Asia. As of the June 2026 native-migration, **every 101 course is a self-hosted native HTML slide deck** — there are **no Gamma embeds left**.

**Landing page:** [/101-courses/](https://www.impactmojo.in/101-courses/) (short URL: `/101` redirects)

## Current state

| | Count | Hosting |
|---|---|---|
| **Native HTML decks (live)** | 52 | Self-hosted on impactmojo.in |
| **Coming soon** | 0 | (all built) |
| **Gamma embeds** | 0 | (fully migrated) |

The hub lists **52 foundational courses**, all live native decks (0 coming-soon placeholders).

## Deck format

Every native deck is a self-contained HTML file (~200&nbsp;KB) built on a 1280×720 slide stage:

- Inline theme switcher (System / Light / Dark), fullscreen, keyboard + swipe navigation, deep-linking (`#sNN`), and runtime auto-fit so slides fill the frame without crowding.
- **Mobile scaling fix (June 2026):** `scaleViewport()` re-runs on `load` / `orientationchange` / `visualViewport` resize so portrait phones fit-to-width instead of rendering a sliver.
- Charts via **Chart.js** (bars, lines, scatter, doughnut, radar) plus bespoke inline-SVG diagrams; the older bespoke decks also use **ECharts** (sankey/chord/area).
- A standardised gradient end slide with CTAs to the hub, the site, and a sibling course.

## The deck-builder pipeline

Migrated decks are generated from compact Python specs by **`scripts/deck-builder/`**:

- `build.py` expands a per-deck spec (`specs/<slug>.py`) against the proven `dev-economics.html` shell, **enforcing exactly 100 slides** and auto-computing the table-of-contents section ranges.
- `rebadge.py` keeps the hub card badges and counts in sync; `sync_search_index.py` adds `course` entries to `data/search-index.json`.
- Schema reference: `scripts/deck-builder/specs/_schema.md`.

Adding a new 101 deck: write the spec → `build.py <module>` → `rebadge.py <slug>` → `sync_search_index.py` → commit.

## The 31 migrated decks (100 slides each)

**Data & Methods:** Data Literacy, Bivariate Analysis, Multivariate Analysis, Econometrics, Exploratory Data Analysis, Item Response Theory, Qualitative Methods, Observation to Insight, Research Ethics, Cost Effectiveness.

**Gender & Social:** Data Feminism, Care Economy, SEL Basics, Sexual Health (SRHR), Community Development, Education & Pedagogy.

**Governance & Economy:** Indian Constitution, Global Development Governance, Public Health, Fundraising Basics, English for Development.

**Critical & Digital:** Decolonial Development, Digital Ethics, Environmental Justice, Post-Truth Politics, Visual Ethnography.

**Also migrated / newly listed in the hub:** Theory of Change, Advocacy Basics, Behaviour Change Communication, Political Economy, Women's Economic Empowerment.

## The 7 original bespoke native decks

These pre-date the migration and run 103–123 slides with ECharts visualisations:

| Deck | Slides | URL |
|---|---|---|
| Climate Essentials 101 | 103 | [climate-essentials.html](https://www.impactmojo.in/101-courses/climate-essentials.html) |
| Development Economics 101 | 104 | [dev-economics.html](https://www.impactmojo.in/101-courses/dev-economics.html) |
| Inequality Basics 101 | 104 | [inequality-basics.html](https://www.impactmojo.in/101-courses/inequality-basics.html) |
| MEL Basics 101 | 104 | [mel-basics.html](https://www.impactmojo.in/101-courses/mel-basics.html) |
| Public Finance & Budgeting 101 | 104 | [public-finance-budgeting.html](https://www.impactmojo.in/101-courses/public-finance-budgeting.html) |
| Social Margins 101 | 123 | [social-margins.html](https://www.impactmojo.in/101-courses/social-margins.html) |
| Work, Labour & Livelihoods 101 | 104 | [work-labour-livelihoods.html](https://www.impactmojo.in/101-courses/work-labour-livelihoods.html) |

> Note: `dev-economics.html` doubles as the **donor shell** that `build.py` slices to generate every migrated deck.

## Access pattern

- **Landing:** `/101-courses/` — card grid with Native HTML / Coming Soon filters, search, hero stats.
- **Deck:** `/101-courses/{slug}.html` (clean URL `/101-courses/{slug}` rewrites to `.html` via `netlify.toml`).
- **Short URL:** `/101` redirects to `/101-courses/`.

## Related docs

- [Content Guide](Content-Guide)
- [Architecture](Architecture)
- [Changelog](Changelog)
