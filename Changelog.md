# Changelog

See the full [CHANGELOG.md](https://github.com/Varnasr/ImpactMojo/blob/main/CHANGELOG.md) in the repository.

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
