# Roadmap

Planned features and improvements for ImpactMojo. This is a living document — suggest ideas in [GitHub Discussions](https://github.com/Varnasr/ImpactMojo/discussions).

## In Progress

- [ ] Professional translations of course content in Hindi, Tamil, Bengali, Marathi ([#29](https://github.com/ImpactMojo/ImpactMojo/issues/29))
- [x] **Migrate all 101 decks to native HTML (June 2026)** — 31 Gamma decks migrated; 37 native decks live, 0 embeds; 7 courses coming soon
- [ ] AI Study Companion for Public Choice flagship (12th of 12) — pubchoice doesn't have a NotebookLM yet; registry currently at 11

## Planned — Q2 2026

### Platform
- [ ] Skill validation workflow (HOL) — validate-only CI for `.claude/skills/**` ([#361](https://github.com/ImpactMojo/ImpactMojo/issues/361), contributor PR pending)
- [ ] Analytics dashboard v2 — learner completion funnels, time-on-task, assessment scores
- [ ] Razorpay payment integration for premium tiers

### Content
- [ ] More Deep Dives from guest curators (open call live at /contact.html?topic=DeepDive)
- [ ] Video walkthroughs for interactive labs
- [ ] Practitioner interview series (case study format)
- [ ] Regional case study packs (state-level India data)

### Tools
- [ ] Sample Size Calculator (standalone lab)
- [ ] Budget Template Generator
- [ ] Survey Instrument Library

### Community
- [ ] Peer review system for lab outputs
- [ ] Alumni network directory

## Planned — Q3 2026

### BookSummaries roadmap ([#272](https://github.com/ImpactMojo/ImpactMojo/issues/272))
- [ ] *Poor Economics* — Banerjee & Duflo
- [ ] *Why Nations Fail* — Acemoglu & Robinson
- [ ] *Seeing Like a State* — James C. Scott
- [ ] *Weapons of Math Destruction* — Cathy O'Neil

### Other
- [ ] Certificate marketplace — employer-facing verification portal
- [ ] API for partners — REST API for organizations to integrate ImpactMojo content
- [ ] Full WCAG 2.1 AA accessibility audit and fixes
- [ ] Community-contributed courses — allow verified practitioners to publish
- [ ] Live workshops integration with calendar booking
- [ ] Impact measurement dashboard — track real-world outcomes

## Completed (v10.20–v10.23 — April–May 2026)

- [x] **Public Choice flagship (v10.23.0)** — 12th flagship course, 13 modules + 83-term lexicon, cases across 5 South Asian countries
- [x] **3 new 101-courses (v10.23.0)** — Caste Studies, Public Finance & Budgeting, Work-Labour-Livelihoods (native HTML decks)
- [x] **Deep Dives (v10.22.0)** — 5 curated annotated reading lists at `/DeepDives/`
- [x] **Beyond Developmentality (v10.20.0)** — 31st BookSummary; brand refresh across all 31 companions to pass 14-item ImpactMojo brand checklist
- [x] **`.claude/` infrastructure (v10.21.0)** — 30+ auto-invoked skills, modular instructions, agents, commands, hooks, persistent memory
- [x] **Performance (v10.23.0)** — 215 KB inline `<style>` extracted to `/css/imx-main.css`. Repeat-visit TTFB **8× faster** (1.4s → 175 ms) via Netlify edge caching
- [x] **Specials nav restructure** — flat 13-item dropdown → 4 collapsible accordion subgroups
- [x] **Reference library shortlinks** — `on-web.link` proxies eliminated via Netlify Edge Functions
- [x] **Group 1–8 content audit** — Reference Libraries, search-index (27 backfills), Games (emoji→SVG, stale URLs, im-topbar), Labs, Premium tools (dedup + 4 backfills), BookSummaries (54 emoji→SVG in dt-companion), Flagship modules (8 fixes), Handouts (TRACK_MAPPING render bug + 1,317 emoji→SVG + 400+→85 count + South Aisa→South Asia rename)

## Completed (v10.7–v10.9 — March 2026)

- [x] **Sitewide Design Audit (v10.9.0)** — unified fonts, 3-mode theme toggle, floating paper plane, sticky nav bar, and full footer across all 242 pages
- [x] **Housekeeping (v10.9.1)** — fixed lab count (19→11), completed sitemap (all 16 games), deleted 9 stale branches, docs consistency sweep across 15 files
- [x] **BookSummaries** — 5 interactive book companions (Social Protection, Development Economics, Design Thinking, Basic Econometrics, Econometrics by Example) with AI Q&A via Gemini — 100+ chapters total
- [x] **Press Kit** — added to navigation, footer, search index, and sitemap
- [x] **101 Course Decks** — 23 of 39 foundational courses as 60-slide Gamma presentations with Indian folk art
- [x] **Cohort-Based Learning** ([#144](https://github.com/Varnasr/ImpactMojo/issues/144)) — training cohorts with deadlines, enrollment, progress, discussion threads
- [x] **Notification System** ([#145](https://github.com/Varnasr/ImpactMojo/issues/145)) — in-app notifications, email via Resend, streak reminders, cohort alerts, per-user preferences
- [x] **Auth improvements** — faster session recovery, token refresh debouncing, localStorage fallback
- [x] **Blog illustrations** — 10 napkin.ai illustrations across 5 blog posts
- [x] **Claude Code integration** — 6 repo-level skills, SessionStart hook, API key management

## Completed (v10.6.0 — March 2026)

- [x] **Gamma API integration** — 23 of 38 course decks synced as Gamma presentations
- [x] **Field Notes Pro** — 70 curated development economics field notes (premium)
- [x] **Workshop Pro** — 7 interactive workshop templates (premium)
- [x] **7 new interactive labs** — Design Thinking, Impact Partnerships, Resource Sustainability, Policy Advocacy, MEL Design, MEL Plan Builder, Gender Analysis
- [x] **11 total labs** aligned to ImpactMojo standard design
- [x] **16 total games** (3 new social impact games)
- [x] **Admin tier protection** — database trigger prevents client-side downgrades

## Completed (v10.2.0 — March 2026)

- [x] **12 self-hosted economics games** in `/Games/` — replacing Netlify-hosted apps
- [x] **MiroFish AI agent engine** — Supabase Edge Function with multi-provider LLM fallback
- [x] **30+ AI agent personas** — South Asian practitioners across 10 games
- [x] **Game agents client library** (`js/game-agents.js`) with local fallback
- [x] **Git best-practice standards** across all 29 repos (hooks, templates, dependabot, CODEOWNERS)
- [x] **GitBook sidebar links** fixed (`/impactmojo/*` → `/docs/*` redirects)

## Completed (v10.0.0 — March 2026)

- [x] **Font standardization** — Amaranth (body) + Inter (headings) + JetBrains Mono (code) across 80 files ([#140](https://github.com/Varnasr/ImpactMojo/issues/140))
- [x] **Auth gate race condition fix** — admin/auth gates now await profile fetch ([#141](https://github.com/Varnasr/ImpactMojo/issues/141))
- [x] **Mobile nav fixes** — hamburger menu and logo display ([#142](https://github.com/Varnasr/ImpactMojo/issues/142))
- [x] **Canvas line charts** — admin and transparency dashboards ([#143](https://github.com/Varnasr/ImpactMojo/issues/143))
- [x] **What's New & Wall of Love** sections on mobile homepage
- [x] **Transparency page redesign** with revenue model
- [x] **Org dashboard modal** polished
- [x] **Tagline standardized** to "Development Know-How" across all pages

## Completed (v9.x — March 2026)

- [x] JWT auth-gate for premium resources
- [x] Supabase authentication system (Email, Google OAuth, Magic Links)
- [x] W3C Open Badges 3.0 verifiable credentials
- [x] Learning Pathways with milestone progression
- [x] Interactive assessments for flagship courses
- [x] Team training packages for organizations
- [x] Full-text search (Ctrl+K) via Fuse.js
- [x] Offline PWA support for flagship courses
- [x] Unified dashboard tab navigation
- [x] 9 flagship courses + 39 foundational courses (now 12 + 41 in v10.23.0)
- [x] BCT Repository (203 techniques, search, bookmarks, comparison, PDF export)
- [x] ImpactMojo Dataverse (215 tools & datasets — now 272 in v10.20)
- [x] Dark mode & high-contrast theme
- [x] Google Translate integration (6 Indian languages)
- [x] WCAG 2.1 AA accessibility
- [x] 12 learning games, 10 interactive labs (now 16 games + 11 labs)
- [x] ImpactLex PWA (500+ terms — actual 390 in v10.20 seed snapshot)
- [x] Portfolio Builder with PDF export
- [x] Certificate issuance system

## How to Suggest Features

1. Check [existing discussions](https://github.com/Varnasr/ImpactMojo/discussions/categories/ideas) first
2. Open a new discussion in the **Ideas** category
3. Describe the problem you're solving, not just the solution
4. Include examples from your development practice if possible
