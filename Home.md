# ImpactMojo Wiki

Welcome to the ImpactMojo documentation wiki — the central knowledge base for contributors, developers, and educators.

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System design, JWT auth flow, deck-builder pipeline, tech stack |
| [Content Guide](Content-Guide) | Courses, labs, games, BookSummaries, 101 Decks |
| [Book Summaries](Book-Summaries) | Interactive book companions with AI Q&A |
| [101 Course Decks](101-Course-Decks) | Native interactive slide decks for the 101 foundational courses |
| [Premium & Business Models](Premium-and-Business-Models) | Tiers, workshops, coaching, dojos |
| [Deployment Guide](Deployment-Guide) | Netlify setup, Supabase config, environment variables |
| [Contributing](Contributing) | How to contribute code, content, and translations |
| [Roadmap](Roadmap) | Planned features and improvements |
| [Changelog](Changelog) | Release history and recent updates |

## What's New in v10.20 — v10.23

- **Public Choice flagship (v10.23.0)** — 12th flagship course at `/courses/pubchoice/`. 13 modules + 83-term lexicon synthesising the Virginia school (rent-seeking), Bloomington school (commons), and New Institutional Economics with cases from India, Bangladesh, Pakistan, Sri Lanka, and Nepal.
- **3 new 101-courses** — *Caste Studies 101*, *Public Finance & Budgeting 101*, *Work-Labour-Livelihoods 101* shipped as native HTML slide decks (1280×720, 12 sections each) hosted directly in `/101-courses/`.
- **Deep Dives (v10.22.0)** — new content type: 5 curated annotated reading lists at `/DeepDives/` by Sukhmeet Bedi + ImpactMojo Editorial team. Mixed media (books, papers, podcasts, datasets), 2–4 sentence annotations per reading.
- **Beyond Developmentality (v10.20.0)** — 31st BookSummary companion (Debal Deb, Earthscan 2009). Eco-socialist critique with 8 neo-classical myths, "developmentality" as Foucauldian epistemic apparatus, inclusive freedom, strong sustainability grounded in the Basudha farm counter-evidence.
- **`.claude/` infrastructure (v10.21.0)** — 30+ auto-invoked skills, modular instructions, agents, commands, hooks. Persistent memory across sessions.
- **Performance (v10.23.0)** — 215 KB inline `<style>` extracted to `/css/imx-main.css`. Repeat-visit TTFB **8× faster** (1.4s → 175 ms) via Netlify edge caching.

## About ImpactMojo

ImpactMojo is a free learning platform providing rigorous, practical educational content on MEAL, Theory of Change, research methods, gender studies, and development economics for NGOs, impact practitioners, and students across South Asia.

**Current version:** v10.23.10 (May 2026)

- **Live site:** [impactmojo.in](https://www.impactmojo.in)
- **Repository:** [github.com/Varnasr/ImpactMojo](https://github.com/Varnasr/ImpactMojo)
- **Issues:** [Bug Tracker](https://github.com/Varnasr/ImpactMojo/issues)
- **Discussions:** [Community Forum](https://github.com/Varnasr/ImpactMojo/discussions)

## Getting Started

```bash
git clone https://github.com/Varnasr/ImpactMojo.git
cd ImpactMojo
python -m http.server 8000
# Open http://localhost:8000
```

## License

Dual license: **MIT** for source code, **CC BY-NC-ND 4.0** for educational content. See [LICENSE](https://github.com/Varnasr/ImpactMojo/blob/main/LICENSE).
