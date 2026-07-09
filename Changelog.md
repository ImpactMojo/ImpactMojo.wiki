# Changelog

See the full [CHANGELOG.md](https://github.com/Varnasr/ImpactMojo/blob/main/CHANGELOG.md) in the repository.

## v10.85.0 — July 9, 2026 (New flagship — Nonviolence in Practice)

**For learners:** a new flagship — **[Nonviolence in Practice: Communication, Resistance & Repair](https://www.impactmojo.in/courses/nvc-rj/)** — teaching three canonical traditions of applied nonviolence at depth: **Nonviolent Communication** (Marshall Rosenberg), **Non-Violent Resistance / New Authority** (Haim Omer), and **Restorative Justice** (Howard Zehr). It traces their indigenous and South Asian roots (panchayat justice, gram nyayalayas, ubuntu, Navajo peacemaking), takes the feminist and decolonial critiques seriously, and ends in facilitation fieldcraft and a capstone. 11 modules + capstone, a 48-term interactive lexicon, and an "Assess Yourself" self-check. Content served from Supabase (fork-protection model). Flagship count → 17.

## v10.78.0 — June 11, 2026 (Five canonical companions + a link & gating sweep)

**For learners:** five new interactive book companions — **Poor Economics** (Banerjee & Duflo), **Why Nations Fail** (Acemoglu & Robinson), **Development as Freedom** (Sen), **Capital in the Twenty-First Century** (Piketty), and **India After Gandhi** (Guha).

**Fixes:** repaired ~20 broken internal links (Challenge resources and Dataverse skills no longer render dead links; capitalized `/Labs` & `/Games` redirects; wrong BookSummary filenames; course-link case mismatches); relabelled the Theory of Change Workbench as free (was mislabelled Premium); and gated four Pro tools (Research Question Builder & ToR Builder → Practitioner; Qualitative Insights Lab & Statistical Code Converter → Professional) that were fully usable signed-out. Book-companion count corrected to 54. Merged via [#623](https://github.com/ImpactMojo/ImpactMojo/pull/623).

## 101 Series — native migration complete (June 2026)

Migrated **all 31 remaining Gamma-embedded 101 courses** to self-hosted native HTML decks (exactly 100 slides each), leaving **zero Gamma embeds**. Surfaced 4 previously catalog-only courses in the hub (40 → 44 foundational; 37 live + 7 coming). Added the reusable `scripts/deck-builder/` pipeline (spec → 100-slide deck), removed stale Gamma fallback URLs from the homepage, and fixed native-deck scaling on mobile (portrait phones now fit-to-width instead of a sliver). See [101 Course Decks](101-Course-Decks).

## v10.23.13 → v10.23.23 — May 2, 2026 (Native deck quality push)

Eleven point releases delivering a comprehensive overhaul of the 7 native HTML 101 decks (`climate-essentials`, `dev-economics`, `inequality-basics`, `mel-basics`, `public-finance-budgeting`, `social-margins`, `work-labour-livelihoods`).

### Major changes (v10.23.13-17)

- **101 Series landing page** at `/101-courses/` — 40-course filter+search grid; `/101` short URL redirect.
- **Standardised end slide** across all 7 native decks — gradient "Thank You" headline, 3 themed CTAs (flagship / sibling 101 / All 101 Courses), CC BY-NC-SA meta footer.
- **Section 12 vector primer expansion** in Social Margins 101 — 10 net-new slides covering tribal/Adivasi, religion, gender (broader), sexuality, disability, region/language, class, migration. Section 13 + practitioner toolkit close the deck.
- **14 ECharts data slides** (2 per deck) — Sankey, area, chord, line panel, bubble panel, custom graph (no pies). Sources: Global Carbon Project, World Bank/RBI, WID, NSSO/PLFS, NITI Aayog MPI.
- **Universal Resources & Practice cross-link** section across all 12 flagship pages — 7 colour-coded cards (Lab, NotebookLM, 101, BookCompanion, Handout, Dojo, Premium).
- **Browse button redesign** across 118 inner pages — outline pill, hover fill, lift on translateY.
- **Body emojis platform-wide → 0** — 21 remaining real-emoji chars replaced with bespoke Sargam SVGs.

### Native deck polish (v10.23.18-22)

- **Real `<table class="ctable">` improvements** — added inside vertical borders, `vertical-align:top`, dark-mode counterparts. Tables now read as proper grids.
- **Slide-header logo** on every slide → `/101-courses/` (724 logo links updated). Single click back from any slide.
- **Fullscreen button** redesigned as a visible dark pill (was 9px / 25% white). Doesn't cover the right-hand `www.impactmojo.in` text (added `padding-right:120px`).
- **Bottom nav** auto-fade on idle (drops to 18% opacity after 2.2s, full on input).
- **Auto-spacious mode** — sparse slides (<420 chars) get 30px titles + 17px body so they read with proper visual weight.
- **Runtime overflow detection** — `ensureFit()` observes `scrollHeight > clientHeight` and applies `.compact` (escalates to `.ultra-compact` if needed). MutationObserver re-runs on slide change. No more clipped bullets at the bottom.
- **7 new ECharts data slides** (1 per deck before End slide) — CO₂ per capita bar, sectoral GDP area, top-1% cross-country, ToC node-link, Tax-to-GDP comparison, MPI by social group, female LFPR line.
- **Pseudo-table alignment hardening** — `.stat-grid` cards flex column with labels pushed bottom; `.col-panel` flex column; `.two-col` `align-items:start`.

### Accessibility (v10.23.23)

- **axe-core SERIOUS color-contrast** (failing CI since v10.23.16) **resolved** — eyebrow text on Resources & Practice cards bumped from 2.54-4.47:1 to 5.4-7.9:1 contrast. Same hue family preserved.
- **Landmark warnings** resolved — `index.html` trust strip → `<aside>`, `bct-repository.html #compareBar` → `<aside role="region">`, all 12 flagship `.im-topbar` → `role="navigation"`.
- **Image redundant-alt** — `.sidebar-logo-icon img alt="ImpactMojo"` → `alt=""` (7 flagships, decorative).

## v10.23.0 — May 1, 2026 (Public Choice + Deep Dives + Content Audit)

### Added
- **Public Choice — 12th flagship course** at `/courses/pubchoice/` (13 modules + 83-term lexicon + AI Study Companion). Synthesises the Virginia school (rent-seeking), Bloomington school (commons), and New Institutional Economics with cases from India, Bangladesh, Pakistan, Sri Lanka, and Nepal.
- **3 new 101-courses** as native HTML slide decks (1280×720, 12 sections each): *Caste Studies 101*, *Public Finance & Budgeting 101*, *Work, Labour & Livelihoods 101*.
- **Deep Dives** — new content type at `/DeepDives/`: 5 curated annotated reading lists by Sukhmeet Bedi + ImpactMojo Editorial team. Mixed media (books, papers, podcasts, datasets), 2–4 sentence annotations per reading.
- **Beyond Developmentality — Debal Deb** — 31st BookSummary companion (Earthscan 2009).

### Changed
- **Foundational course count: 38 → 41**. Work-Labour-Livelihoods 101 supersedes both *Decent Work* and *Livelihoods 101* (deleted with 301 redirects).
- **Performance**: extracted 215 KB inline `<style>` from `index.html` to `/css/imx-main.css` (cacheable, parallel-loadable). Index dropped from 645 KB raw / 96 KB brotli → 431 KB / 64 KB. Repeat-visit TTFB improved from ~1.4s to **175 ms** (8× faster) via Netlify edge caching.
- **Specials nav** restructured into 4 collapsible accordion subgroups (Reference Libraries, Long-form Reading, Practice & Programs, Behind the Scenes) replacing flat 13-item dropdown.
- Reference library proxies cleaned up — eliminated `on-web.link` shortlinks via Netlify Edge Functions.

### Fixed (Group 1–8 content audit batch)
- **Reference Library count drifts** — ImpactLex (1,200 vs actual 1,055), DevDiscourses, FieldCases — aligned across catalog, homepage, FAQ.
- **Search-index** — backfilled 27 missing entries (BookSummary, Reference, Handout) and corrected 3 stale catalog descriptions.
- **Games** — emoji → SVG migration in climate-action and public-health games. Stale `101.impactmojo.in` links replaced with self-hosted paths. `im-topbar` injected into all 16 games.
- **Labs** — `toc-lab` Browse button added. 2 mistyped lab catalog entries corrected.
- **Premium tools** — duplicate Code Converter Pro entry removed. Renamed *Qualitative Research Lab Pro* → *Qualitative Insights Lab Pro* (8 occurrences). 4 missing tools backfilled (TOC Workbench Pro live; DevData Practice / Visualization Cookbook / DevEconomics Toolkit coming soon). Filter chip 7 → 9.
- **BookSummaries** — 30 of 31 verified clean. Replaced **54 emoji instances** in dt-companion (Design Thinking) with inline Sargam-style SVGs across 24 unique characters. All 31 catalog titles confirmed to match canonical `<title>` in source files.
- **Flagship modules** — 8 catalog/homepage drifts aligned across 12 courses (Gandhi/Devecon homepage, Dataviz/DevAI catalog, MEL both, SEL catalog).
- **Handouts** — fixed render bug in `handouts.html` (TRACK_MAPPING had 5 of 6 stale folder-name keys → only Policy & Economics rendered with proper colour/order; the other 5 tracks fell into "Other Resources" alphabetical fallback). Fixed all 5 + added 4 missing mappings. Replaced **1,317 emoji instances** across 63 handouts (144 unique characters) with inline Sargam-style SVGs. Renamed `South Aisa Region/` → `South Asia Region/`. Corrected 400+ → 85 count.
- **README + 18 docs files** — backfilled all stale counts (11→12 flagships, 38→41 foundational, 48→53 courses, 400+→85 handouts, 11→12 NotebookLM).
- **Mobile** — sitewide ≤768px padding floor on top-level sections.
- **Specials nav** — all 13 items now use absolute URLs. `js/router.js` now respects hash fragments.
- **DevEcon CSS shim** — defined missing `--indigo`, `--cyan`, `--orange`, `--success` aliases (17 components were referencing undefined vars).
- **Catalog accessibility** — `.track-filter.active` failed WCAG AA contrast — fixed to amber-700 light / sky-300 dark.
- **`faq-bank.js` line 167** — stray `""` syntax error was killing the whole file's parsing — fixed.

## v10.22.0 — April 29, 2026 (Deep Dives launch)

5 curated annotated reading lists shipped at `/DeepDives/`. Open call for guest curators.

## v10.21.0 — April 28, 2026 (Infrastructure)

`.claude/` directory setup — modular instructions, skills (auto-invoked workflows for content management + API ops), agents (subagent personas), commands, hooks. Living documentation system across `memory.md`, `rules/`, and skill definitions.

## v10.20.0 — April 23, 2026 (Beyond Developmentality)

Added 31st BookSummary: *Beyond Developmentality* — Debal Deb (Earthscan, 2009). Eco-socialist critique with 8 neo-classical myths, "developmentality" as Foucauldian epistemic apparatus, inclusive freedom, strong sustainability grounded in the Basudha farm counter-evidence. **Brand refresh across all 31 book summaries** — every companion now passes the 14-item ImpactMojo brand checklist.

## v10.9.1 — March 26, 2026

### Housekeeping & Documentation Sweep
- Fixed **lab count** from 19 → 11 across 12 files (only 11 lab HTML files exist in `/Labs/`)
- Added **13 missing games** to sitemap.xml (was 3, now all 16 listed)
- Fixed stale counts: docs version 10.1.0→10.9.0, Dataverse 215→247, BookSummaries 1→5, foundational courses 47→39
- Added 4 missing games + Gender Studies Lab to content-catalog.md
- Deleted 9 stale remote branches with no open PRs
- Updated GitHub Wiki: Home, Content-Guide, Changelog, Roadmap, Book-Summaries

## v10.9.0 — March 24, 2026

### Sitewide Design Audit (242 pages)
- Applied ImpactMojo font stack (Amaranth body, Inter headings, JetBrains Mono code) across all 242 inner pages
- Added 3-mode theme toggle (System / Light / Dark) with localStorage persistence
- Added floating paper plane SVG, sticky top bar, and full 4-section footer to all pages
- Fixed mobile viewport meta tag on BookSummary React pages

## v10.8.5 — March 22, 2026

### Book Summaries
- Added **Basic Econometrics** (Gujarati & Porter) — 22-chapter interactive companion
- Added **Econometrics by Example** (Gujarati) — 20-chapter hands-on companion
- Updated BookSummaries landing page: 3→5 books, 55+→100+ chapters

### Press Kit
- Added Press Kit link to navigation and footer
- Added Press Kit to search index and sitemap

## v10.8.4 — March 22, 2026

### Book Summaries Expansion
- Added **Development Economics** (Debraj Ray, Princeton 1998) — 18-chapter interactive companion with models, concepts, and exercises
- Added **Design Thinking** (Andrew Pressman, Routledge 2019) — 10-chapter interactive companion covering creative problem-solving methodology
- Updated BookSummaries landing page: 1 to 3 books, 30+ to 55+ chapters
- Applied ImpactMojo theming: floating paper airplane SVG, standard 4-section footer, responsive + reduced-motion support

## v10.8.3 — March 22, 2026

### GitBook Documentation Fixes
- Fixed stale lab counts (10 to 19) in 6 docs
- Fixed stale game counts (12 to 16) in 3 docs
- Fixed stale Dataverse counts (215 to 247) in 3 docs

### Developer Experience
- Added `.claude/.env.keys.example` template documenting all 6 API keys

## v10.8.2 — March 21, 2026

### Documentation & Consistency
- Fixed stale content counts across admin dashboard, analytics, transparency, and catalog pages (courses: 41 to 48, games: 11 to 16, labs: 15 to 19)
- Updated Dataverse count from 215 to 247 in index.html and transparency page
- Updated catalog.html header to reflect 9 flagship courses and 19 labs
- Refreshed sitemap.xml lastmod dates

## v10.8.1 — March 21, 2026

### Blog Illustrations
- Generated 10 napkin.ai illustrations (2 per post) for 5 blog posts
- Fixed 4 mismatched thumbnail paths in blog.html

## v10.8.0 — March 20, 2026

### Cohort-Based Learning (#144)
- Organization admins can create training cohorts with start/end dates, member enrollment, and deadline tracking
- Per-member progress bars, average cohort progress, color-coded deadline countdown
- Discussion threads within each cohort
- Database tables: `cohorts`, `cohort_members`, `cohort_discussions` with full RLS

### Notification System (#145)
- In-app notifications on account page with unread badges and mark-as-read
- Email notifications via Resend with branded HTML templates
- Streak reminders — automatic email when users with active streaks go inactive for 2+ days
- Cohort deadline alerts — notifies enrolled members when cohorts end within 3 days
- Per-user notification preferences for 6 categories plus digest frequency
- New Edge Function: `send-notification`

### Auth & Login Fixes
- Faster session recovery (1.5s + 4s safety nets)
- Increased SIGNED_OUT debounce to 1000ms for slow token refresh
- Aggressive session recovery from localStorage
- Window `load` event recovery for `defer` script timing

## v10.7.0 — March 20, 2026

### BookSummaries
- New `BookSummaries/` directory for self-contained interactive book companions
- First entry: **The Handbook of Social Protection** — 24 chapters, 17 evidence findings, 5 learning pathways, 40+ glossary concepts
- Interactive data tools: SP Spending Explorer, Targeting Simulator, Transfer Size Calculator, Cost-Effectiveness chart
- Added to Specials dropdown navigation, content catalog, sitemap, and search index

### Claude Code Integration
- 6 repo-level skills for Claude Code (github-ops, netlify-ops, supabase-ops, gemini-ai, gamma-ops, housekeeping)
- SessionStart hook auto-loads API keys for Gemini, Gamma, DeepSeek, Grok, and Sarvan.ai

## v10.6.0 — March 19, 2026

### Field Notes Pro & Workshop Pro
- **Field Notes Pro** — 70 curated development economics field notes as premium tool
- **Workshop Pro** — 7 interactive workshop templates (ToC, Logframe, Chart Selector, Stakeholder, Empathy, Policy Canvas, AI Canvas)
- Both deployed as separate Netlify sites with server-side JWT auth-gate

### Platform Updates
- **19 interactive labs** (7 new: Design Thinking, Impact Partnerships, Resource Sustainability, Policy Advocacy, MEL Design, MEL Plan Builder, Gender Analysis)
- **16 games** (3 new beyond economics: Climate Action, Gender Equity, Public Health)
- **Admin tier protection** — database trigger prevents client-side downgrades
- **Field Notes JSON editor** added to admin dashboard
- **Removed `mobile-index.html`** — index.html is now fully responsive

### Documentation
- Updated all doc counts (labs 10→19, games 12→16, Dataverse 215→247)
- Architecture docs updated with full tier access matrix (16 resource IDs)
- All sitemap timestamps refreshed

## v10.2.0 — March 17, 2026

### 12 Self-Hosted Economics Games
- All 12 games now self-hosted in `/Games/` folder, replacing old Netlify-hosted apps
- Each game is a standalone HTML file with inline CSS/JS

### MiroFish AI Agent System
- **30+ AI agent personas** — South Asian development practitioners with distinct personalities and strategies
- **Multi-provider LLM fallback**: DeepSeek → Groq → Gemini → Together → OpenAI
- **Supabase Edge Function** (`game-agent/index.ts`) with rate limiting and CORS
- **Client library** (`js/game-agents.js`) with local personality engine fallback
- **Agent data** (`data/game-agents.json`) — personality weights, backstories, strategy hints

### Games Built
- Public Good Game, Prisoners' Dilemma, Commons Crisis, Cooperation Paradox
- Opportunity Cost, Risk & Reward Explorer, Bidding Wars, Information Asymmetry
- Network Effects, Externality Game, The Real Middle, Econ Concepts Puzzle

## v10.1.0 — March 16, 2026

### Git Best Practices
- Propagated `.gitattributes`, `.editorconfig`, hooks, templates, dependabot across all 29 repos
- Fixed broken GitBook sidebar links (`/impactmojo/*` → `/docs/*` redirects)

## v10.0.0 — March 16, 2026

### Typography Overhaul (80 files)
- Standardized fonts: **Amaranth** (body), **Inter** (headings), **JetBrains Mono** (code)
- Removed 6 one-off fonts (Poppins, Fraunces, Merriweather, Source Serif 4, Source Sans 3, Cormorant Garamond)
- Standardized Google Fonts URLs and CSS fallback chains

### Canvas Charts
- Admin dashboard and transparency page use smooth canvas line/area charts (Catmull-Rom splines, HiDPI support)

### Mobile Improvements
- What's New section and Wall of Love testimonials on mobile homepage
- Fixed hamburger menu and logo display across 4 pages

### Auth & Dashboard Fixes
- Fixed race condition in admin-gate.js and auth-gate.js (profile fetch timing)
- Fixed dashboard tabs showing wrong role/tier
- Polished org dashboard Create Learning Path modal

### Transparency Page Redesign
- Revenue model section with tier cards
- Simplified data model methodology (Legacy + GA4 = Totals)

### Repo Housekeeping
- Added ROADMAP.md with Q1-Q4 2026 priorities
- Standardized logo tagline to "Development Know-How" across all pages
- Cleaned up stale feature branches

## v9.5.0 — March 15, 2026

- Unified dashboard tab navigation
- Team training packages for organizations
- Full-text search, offline PWA, assessments

## v9.1.0 — March 7, 2026

- PolicyDhara integration
- Org dashboard content improvements
- Auth gate fixes

## v9.0.0 — March 6, 2026

- JWT-based premium access control
- Netlify Edge Functions auth-gate
- GitHub Wiki, Discussions, CI setup
- CHANGELOG.md added

## v8.0.0 — February 28, 2026

- Performance optimization (160KB inline JS extracted)
- Service worker upgrade
- Community channels integration

## v7.0.0 — February 15, 2026

- Premium membership tiers
- Supabase authentication
- 39 foundational courses, 12 games, 10 labs
- ImpactLex PWA, Dev Case Studies, DevDiscourses
- Multilingual support
