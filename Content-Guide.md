# Content Guide

This page documents how educational content is structured in ImpactMojo, for contributors who want to add or improve courses, labs, games, and resources.

## Content Types

| Type | Count | Format | Access |
|------|-------|--------|--------|
| Flagship Courses | 9 | Multi-module (12–13 modules each) | Free |
| Foundational Courses | 39 | Single-page or multi-section | Free |
| 101 Course Decks | 23 (of 39) | 60-slide Gamma presentations | Free |
| Interactive Labs | 11 | HTML/JS workbenches | Free |
| Learning Games | 16 | HTML/JS simulations | Free |
| BookSummaries | 5 | Interactive HTML companions with AI Q&A | Free |
| Premium Tools | 9 | Separate Netlify sites | Paid tiers |
| ImpactLex | 500+ terms | PWA dictionary | Free |
| Dev Case Studies | 200 | Curated library | Free |
| DevDiscourses | 500+ | Curated papers/books | Free |
| Handouts | 400+ | HTML pages | Free |
| Blog posts | Ongoing | HTML articles | Free |
| Podcast | Episodes | Audio (Spotify) | Free |

## Learning Tracks

Content is organized into 6 tracks:

1. **MEL & Research** — Monitoring, evaluation, qualitative/quantitative methods
2. **Economics & Policy** — Development economics, political economy, fundraising
3. **Gender & Equity** — Gender studies, WEE, care economy, data feminism
4. **Governance & Society** — Constitution, decolonization, community development
5. **Health & Wellbeing** — Public health, climate, SEL, livelihoods
6. **Communication & Data** — Data literacy, visual ethnography, BCC, advocacy

## Flagship Course Structure

Each flagship course follows a consistent structure:

- **13 modules** (approximately)
- **Lexicon** of 50–65 key terms
- **South Asian context** — examples from India, Bangladesh, Nepal, Sri Lanka
- **Case studies** — real development programs and evaluations
- **Reflection prompts** — for practitioners to connect to their work
- **Further reading** — curated from DevDiscourses

### Example: MEL for Development
```
Module 1:  What is MEL?
Module 2:  Theories of Change
Module 3:  Indicators & Frameworks
Module 4:  Data Collection Methods
...
Module 13: MEL for Learning & Adaptation
Lexicon:   65 terms with definitions
```

## Interactive Labs

Labs are HTML/JS workbenches that let practitioners apply concepts. Each lab:

- Has a guided workflow (step-by-step)
- Produces an output (framework, plan, analysis)
- Can export results (PDF/PNG in premium versions)
- Requires no server — runs entirely in the browser

## Learning Games

Games are economics simulations built as single HTML pages, self-hosted in `/Games/`:

- **Self-contained** — each game is one HTML file (only external dep: `/js/game-agents.js`)
- **MiroFish AI agents** — 30+ AI-powered opponents with South Asian identities and distinct strategies
- **Multi-provider LLM** — DeepSeek → Groq → Gemini → Together → OpenAI fallback chain
- **Offline-capable** — local personality engine works without LLM access
- **Data-driven** — real economic parameters where possible
- **Debriefable** — designed for classroom or workshop use
- **Mobile-friendly** — responsive layouts

## Adding New Content

### Adding a new foundational course

1. Create a new HTML file following the existing course pattern
2. Add the course to the catalog in `catalog.html`
3. Add it to the main site's course listing in `index.html`
4. Update the README content inventory

### Adding a new game

1. Create a single HTML file in `/Games/` with the game logic
2. Include `<script src="/js/game-agents.js"></script>` if using AI agents
3. Add agent personas to `/data/game-agents.json` with personality weights
4. Add the game to `index.html`, `catalog.html`, and `docs/content-catalog.md`

### Adding handouts

Handouts are loaded dynamically from the repo. Add HTML files to the handouts collection and they will appear automatically.

## Multilingual Content

Content is available in 6 languages:
- English (primary)
- Hindi
- Tamil
- Bengali
- Telugu
- Marathi

Translation contributions are welcome. See [Contributing](Contributing) for guidelines.

## BookSummaries

Interactive book companions that turn key development texts into self-guided learning experiences. Each summary includes chapter-by-chapter navigation, AI-powered Q&A (via Gemini), interactive data tools, and glossary concepts. Files are self-contained HTML in `/BookSummaries/`.

| Book | Author | Chapters | Category |
|------|--------|----------|----------|
| The Handbook of Social Protection | Hanna & Olken (MIT Press 2026) | 30+ | Social Protection & Policy |
| Development Economics | Debraj Ray (Princeton 1998) | 18 | Economics & Development |
| Design Thinking | Andrew Pressman (Routledge 2019) | 10 | Innovation & Problem-Solving |
| Basic Econometrics | Gujarati & Porter (McGraw-Hill) | 22 | Econometrics |
| Econometrics by Example | Gujarati (Palgrave Macmillan) | 20 | Econometrics |

See the full [Book Summaries](Book-Summaries) wiki page for features and how to suggest new books.

## 101 Course Decks

Visual presentation decks for the 39 foundational courses, generated via the [Gamma API](https://gamma.app). Each deck is approximately 60 slides with Indian folk art illustrations matching the course's learning track.

- **23 decks available** (18 with PDF exports, 5 on Gamma directly)
- **16 decks coming soon** (queued for Gamma API credit replenishment)
- **Access:** `https://101.impactmojo.in/{course-slug}`

Each track uses a distinct folk art tradition: Warli (MEL & Research), Gond (Data & Technology), Kalamkari (Policy & Economics), Madhubani (Gender & Equity), Pattachitra (Health & Communication), Pichwai (Philosophy & Governance).

See the full [101 Course Decks](101-Course-Decks) wiki page for the complete list and educator tips.

## Style Guide

- **Tone:** Accessible but rigorous. Write for a practitioner with 2–3 years of experience.
- **Examples:** Prefer South Asian context (India, Bangladesh, Nepal, Sri Lanka).
- **Jargon:** Define terms on first use. Add to ImpactLex if they're sector-standard.
- **Attribution:** Cite sources. Link to DevDiscourses where possible.
- **Accessibility:** Use semantic HTML, alt text for images, sufficient color contrast.
