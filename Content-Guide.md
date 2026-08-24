# Content Guide

This page documents how educational content is structured in ImpactMojo, for contributors who want to add or improve courses, labs, games, and resources.

## Content Types

| Type | Count | Format | Access |
|------|-------|--------|--------|
| Flagship Courses | 20 | Multi-module (11–16 modules each) + interactive lexicon | Free |
| Foundational Courses | 52 | Native HTML slide decks (all live) | Free |
| Interactive Labs | 34 | HTML/JS workbenches | Free |
| Learning Games | 135 | HTML/JS simulations | Free |
| BookSummaries | 163 | Interactive HTML companions with AI Q&A | Free |
| Deep Dives | 22 | Curated annotated reading lists | Free |
| Reference Libraries | 6 | ImpactLex, DevDiscourses, FieldCases, PolicyDhara, Dataverse, NudgeKit | Free |
| Premium Tools | 13 | Separate Netlify sites | Paid tiers |
| Handouts | 89 | HTML reference cards + 1 PDF | Free |
| Blog posts | 33 | HTML articles | Free |
| Dojos | 56-session program | Live + asynchronous | Free + Paid tracks |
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

- **12–16 modules** (12 Media/SEL/Dataviz/DevAI; 13 Gandhi/Devecon/POA/Law/PubChoice; 14 MEL; 16 PubPol/Gender)
- **Lexicon** of 50–83 key terms (interactive)
- **AI Study Companion** — NotebookLM-powered (12 of 20 flagships; Nothing About Us, Causal, Intervention, Livelihoods, NVC & RJ, and Public Choice queued; the two newest flagships, Social Movements & Protests and Sustainability, ESG & Corporate Responsibility, not yet in the registry)
- **South Asian context** — examples from India, Bangladesh, Nepal, Sri Lanka, Pakistan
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

Interactive reading companions (books, papers, essays, chapters and reports) that turn key development texts into self-guided learning experiences. Each summary includes chapter-by-chapter navigation, AI-powered Q&A (via Gemini), interactive data tools, and glossary concepts. Files are self-contained HTML in `/BookSummaries/`.

**163 companion pages live**, spanning development economics (Debraj Ray, Banerjee/Duflo Poor Economics — coming, History of Economic Thought, *Beyond Developmentality* — Debal Deb), social protection (Hanna & Olken Handbook), econometrics (Basic Econometrics, Econometrics by Example, Naked Statistics, Damned Lies), data viz (Tufte, Truthful Art, SWD), management/productivity (Atomic Habits, Deep Work, Eat the Frog, 4-Hour Workweek, Ultralearning, Grit, 21 Laws of Leadership, 22 Laws of Marketing, Influence, Pre-suasion, Radical Candor, To Sell Is Human), systems (Thinking in Systems), climate communication (Storytelling Climate Solutions, IPCC Climate Comms), narrative (Info We Trust, RSOE, GoG, TED Talks).

See the full [Reading Companions](Book-Summaries) wiki page for features and how to suggest new books. See open issue [#272](https://github.com/ImpactMojo/ImpactMojo/issues/272) for the Q3 2026 BookSummaries roadmap.

## Deep Dives

Curated annotated reading lists by named scholars and practitioners. **22 lists** live at `/DeepDives/`, each with ~11 readings across 4 themed sections (mixed media: books, papers, podcasts, datasets). Each reading carries 2–4 sentences explaining why it matters and how it fits the syllabus.

A sample of the 22 (see `/DeepDives/` on the site for the full current list):
- Reading Indian Political Economy — *Sukhmeet Bedi*
- Impact Measurement: Foundations and Frontiers — *ImpactMojo Editorial*
- Climate and Just Transitions in South Asia — *Sukhmeet Bedi*
- Caste, Identity, and Development — *ImpactMojo Editorial*
- Data, Power, and the Global South — *ImpactMojo Editorial*

Practitioners and scholars who'd like to curate a Deep Dive can pitch via [/contact.html?topic=DeepDive](https://www.impactmojo.in/contact.html?topic=DeepDive).

## 101 Course Decks

Native HTML slide decks for the foundational courses. **All 101 courses are now self-hosted native decks** (1280×720, ~100 slides each) in `/101-courses/` — the previous Gamma embeds have been fully migrated. Migrated decks are generated from Python specs by `scripts/deck-builder/` (exactly 100 slides each); see [101 Course Decks](101-Course-Decks).

- **52 native decks** (live in repo)
- **52 native decks**, all live (0 coming-soon)
- **0** Gamma embeds remaining
- **Access:** `https://www.impactmojo.in/101-courses/{slug}.html` (clean URL `/101-courses/{slug}` also works)

Each track uses a distinct folk art tradition: Warli (MEL & Research), Gond (Data & Technology), Kalamkari (Policy & Economics), Madhubani (Gender & Equity), Pattachitra (Health & Communication), Pichwai (Philosophy & Governance).

See the full [101 Course Decks](101-Course-Decks) wiki page for the complete list and educator tips.

## Style Guide

- **Tone:** Accessible but rigorous. Write for a practitioner with 2–3 years of experience.
- **Examples:** Prefer South Asian context (India, Bangladesh, Nepal, Sri Lanka).
- **Jargon:** Define terms on first use. Add to ImpactLex if they're sector-standard.
- **Attribution:** Cite sources. Link to DevDiscourses where possible.
- **Accessibility:** Use semantic HTML, alt text for images, sufficient color contrast.
