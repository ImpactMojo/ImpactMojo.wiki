# Architecture

## Overview

ImpactMojo is a static HTML/CSS/JS site with no build step, backed by Supabase for accounts and data and Netlify for hosting.

### How it works today (October 2026)

- **Pro Studio tools live on the main site**, under `/premium-tools/` (Field Notes, VaniScribe, ToR Builder, Qual Insights Lab and the rest). Membership is checked in the browser by `js/premium.js`. On the separate Pro Studio workshop site anyone can use the tools and exporting is the paid step, checked the same way.
- **Paid Practice Pack modules** are not in the page. A Netlify function, `/api/pack-content`, checks the reader's account and then serves them.
- **Netlify functions** handle orders and product delivery, subscriptions, the paid Practice Pack modules, live translation and a few other jobs (about 20 in `netlify/functions/`). Their keys are Netlify environment variables, set for production only.
- **Translation** in five languages uses saved translations for the menus and the flagship course pages, and Sarvam for everything else the first time a reader asks, cached once per phrase.
- **Development Discourses and PolicyDhara** are separate GitHub Pages sites at `devdiscourses.impactmojo.in` and `policydhara.impactmojo.in`.

The diagram and sections below describe the original design for separately hosted premium tools behind a signed token. The `mint-resource-token` function still exists, but the tools listed above no longer depend on it.

## System Diagram

```
┌──────────────────────────────────────────────────────────┐
│                    impactmojo.in                         │
│                  (Netlify — main site)                   │
│                                                          │
│  index.html ─── js/auth.js ──── Supabase Auth            │
│                 js/router.js    (login, signup, profiles) │
│                 js/premium.js                             │
│                 js/resource-launch.js                     │
└──────────┬───────────────────────────────────────────────┘
           │
           │ User clicks premium tool
           ▼
┌──────────────────────────────────────────────────────────┐
│        Supabase Edge Function                            │
│        mint-resource-token                               │
│                                                          │
│  1. Verify user session (access_token)                   │
│  2. Check subscription_tier in profiles table            │
│  3. Check subscription_status = 'active'                 │
│  4. Verify tier permits requested resource               │
│  5. Mint short-lived JWT (5 min, HMAC-SHA256)            │
└──────────┬───────────────────────────────────────────────┘
           │
           │ window.open(resourceUrl + '?token=...')
           ▼
┌──────────────────────────────────────────────────────────┐
│        Resource Site (private Netlify deployment)          │
│        Netlify Edge Function: auth-gate.ts               │
│                                                          │
│  1. Check for resource_session cookie                     │
│  2. If no cookie, check ?token= query parameter          │
│  3. Verify JWT signature (same HMAC secret)              │
│  4. Verify resource claim matches RESOURCE_ID            │
│  5. Set 24h session cookie, redirect to clean URL        │
│                                                          │
│  No cookie + no token → redirect to login                │
└──────────────────────────────────────────────────────────┘
```

## Key Design Decisions

### Why no framework?

ImpactMojo serves practitioners in South Asia, many on low-bandwidth connections and older devices. A vanilla HTML/CSS/JS site:
- Loads fast with zero JS bundle overhead
- Works on any browser without polyfills
- Can be served as a static site with no build step
- Is easy to understand and contribute to

### Why separate Netlify sites for premium tools?

Each premium tool (VaniScribe, Qual Lab, etc.) was built independently. Hosting them as separate sites:
- Allows independent deployment and iteration
- Isolates failures — one tool going down doesn't affect others
- Makes the JWT auth-gate simple: one edge function per site
- Allows different teams to own different tools

### Why JWT over session-based auth?

- **Stateless:** No database lookup on every resource site request
- **Cross-domain:** Main site and resource sites are on different domains
- **Short-lived:** 5-minute tokens limit exposure if intercepted
- **Session cookies:** After initial JWT verification, a 24h cookie avoids re-authentication

### Why Supabase?

- Free tier covers our auth needs
- Built-in Row Level Security for profiles
- Edge Functions for serverless JWT minting
- PostgreSQL for structured data
- Google OAuth + Magic Links out of the box

## Environment Variables

### Main site (impactmojo.in)
The browser uses only the public Supabase key, from `js/config.js`. The Netlify functions read their keys from Netlify environment variables, scoped to production.

### Supabase Edge Function (mint-resource-token)
| Variable | Description |
|----------|-------------|
| `RESOURCE_TOKEN_SECRET` | HMAC-SHA256 signing key for JWTs |
| `SUPABASE_URL` | Auto-provided by Supabase |
| `SUPABASE_ANON_KEY` | Auto-provided by Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Auto-provided; reads profiles bypassing RLS |

### Resource Netlify sites (per site)
| Variable | Description |
|----------|-------------|
| `RESOURCE_TOKEN_SECRET` | Same HMAC key as above |
| `RESOURCE_ID` | Unique slug: `rq-builder`, `toc-workbench-pro`, `code-convert-pro`, `qual-insights`, `vaniscribe`, `devdata-practice`, `viz-cookbook`, `devecon-toolkit`, `field-notes-pro`, `toc-workshop-pro`, `logframe-pro`, `chart-selector-pro`, `stakeholder-pro`, `empathy-pro`, `policy-canvas-pro`, `ai-canvas-pro` |

## Tier Access Control

```
explorer:      []  (free content only)
practitioner:  [rq-builder, toc-workbench-pro]
professional:  [rq-builder, toc-workbench-pro, code-convert-pro, qual-insights, vaniscribe,
                devdata-practice, viz-cookbook, devecon-toolkit,
                toc-workshop-pro, logframe-pro, chart-selector-pro, stakeholder-pro,
                empathy-pro, policy-canvas-pro, ai-canvas-pro, field-notes-pro]
organization:  [same as professional]
```

## MiroFish AI Agent System (Games)

The 18 self-hosted games (12 economics + 1 each climate, ethics, gender, health, education, MEL) in `/Games/` use the MiroFish AI agent system for AI-powered opponents.

```
┌──────────────────────────────────────────────────────────┐
│            Browser (Game HTML)                            │
│            js/game-agents.js                             │
│                                                          │
│  IMGameAgents class → getDecision() → getAllDecisions()  │
└──────────┬──────────────────────────┬────────────────────┘
           │ Primary                  │ Fallback
           ▼                          ▼
┌─────────────────────────┐  ┌─────────────────────────────┐
│  Supabase Edge Function │  │  Local Personality Engine    │
│  game-agent/index.ts    │  │  (personality weights only)  │
│                         │  │                              │
│  LLM fallback chain:    │  │  cooperation_bias            │
│  DeepSeek → Groq →      │  │  risk_tolerance              │
│  Gemini → Together →     │  │  memory_weight               │
│  OpenAI                  │  └─────────────────────────────┘
└─────────────────────────┘
```

### Game Agent Secrets (Supabase)

| Variable | Description |
|----------|-------------|
| `GROQ_API_KEY` | Groq inference (Llama 3.1 70B) |
| `GEMINI_API_KEY` | Google Gemini Flash |
| `DEEPSEEK_API_KEY` | DeepSeek chat model |

### Agent Data

- `/data/game-agents.json` — 30+ AI agent personas with personalities and backstories
- `/js/game-agents.js` — Client library with LLM + local fallback

## Native 101 Deck Pipeline (101 Course Decks)

All 80 foundational courses are now self-hosted native HTML decks (0 Gamma embeds). Migrated decks are generated by the deck-builder pipeline:

```
scripts/deck-builder/build.py (spec -> native deck, exactly 100 slides)
  ├── Reads course metadata from catalog_data.json
  ├── Slices the dev-economics.html shell and injects slides/charts
  ├── Maps learning tracks → Indian folk art styles
  │     Warli (MEL), Gond (Data), Kalamkari (Policy),
  └── rebadge.py + sync_search_index.py keep the hub & search in sync

101-courses/ (all native HTML decks — Gamma fully migrated June 2026)
  ├── data-lit.html ... econometrics-101.html  (31 migrated, 100 slides each)
  ├── dev-economics.html               ← donor shell sliced by build.py
  └── + 6 original bespoke decks (climate-essentials, mel-basics, ...)
```

- **52 native HTML decks** live (1280×720, ~100 slides each) hosted directly in `/101-courses/`; 0 coming soon
- **0 Gamma embeds** remaining
- **Access:** `https://www.impactmojo.in/101-courses/{slug}.html` (clean URL `/101-courses/{slug}` rewrites via `netlify.toml`)
- `scripts/gamma-sync.js` / `$GAMMA_API_KEY` retained only as legacy tooling

## BookSummaries Architecture

**163 interactive book companions** in `/BookSummaries/`, each a self-contained HTML file with:

```
BookSummaries/
  ├── index.html                                ← landing page (163 books)
  ├── social-protection-companion.html          ← Handbook of Social Protection (24 chapters)
  ├── debraj-companion.html                     ← Development Economics — Debraj Ray (18 chapters)
  ├── dt-companion.html                         ← Design Thinking — Pressman (10 chapters)
  ├── beyond-developmentality-deb-companion.html ← Debal Deb (9 chapters, v10.20.0)
  ├── basic-econometrics-companion.html         ← Gujarati & Porter
  ├── econometrics-by-example-companion.html    ← Gujarati
  ├── (24 more across data viz, productivity, management, systems, climate)
  └── ...
```

**Categories covered:** development economics, social protection, econometrics, data viz (Tufte, Truthful Art, SWD), management/productivity (Atomic Habits, Deep Work, 21 Laws of Leadership, etc.), systems (Thinking in Systems), climate communication, narrative.

**Features per book:**
- Chapter-by-chapter navigation with collapsible sections
- AI-powered Q&A via Gemini API (`$GEMINI_API_KEY`, query param auth)
- Interactive data tools (varies by book — e.g., SP Spending Explorer, Targeting Simulator, Basudha farm explorer for *Beyond Developmentality*)
- Glossary with 8–65 concepts per book
- 14-item ImpactMojo brand checklist enforced across all 163 (v10.20.0 brand refresh)

**No server dependency** — runs entirely in the browser. Gemini API calls are made client-side.

## NotebookLM AI Study Companions

**12 of 20 flagships** have AI Study Companion NotebookLM notebooks (Nothing About Us, Causal, Intervention, Livelihoods, NVC & RJ, and Public Choice queued; the two newest flagships, Social Movements & Protests and Sustainability, ESG & Corporate Responsibility, not yet in the registry). Registry in `data/notebooklm-registry.json`. Managed via `notebooklm-py` and `scripts/notebooklm-manage.py`.

## Deep Dives

**22 curated annotated reading lists** at `/DeepDives/`, each ~11 readings across 4 themed sections (mixed media: books, papers, podcasts, datasets). Each reading carries 2–4 sentences explaining why it matters and how it fits the syllabus. Open call for guest curators.

## File Structure

See [README → Project Structure](https://github.com/ImpactMojo/ImpactMojo#project-structure) for the full directory layout.
