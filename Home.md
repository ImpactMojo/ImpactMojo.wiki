# ImpactMojo Wiki

Welcome to the ImpactMojo documentation wiki — the central knowledge base for contributors, developers, and educators.

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System design, JWT auth flow, deck-builder pipeline, tech stack |
| [Content Guide](Content-Guide) | Courses, labs, games, BookSummaries, 101 Decks |
| [Book Summaries](Book-Summaries) | Interactive book companions with AI Q&A |
| [101 Course Decks](101-Course-Decks) | Native interactive slide decks for the 53 foundational courses |
| [Premium & Business Models](Premium-and-Business-Models) | Tiers, workshops, coaching, dojos |
| [Deployment Guide](Deployment-Guide) | Netlify setup, Supabase config, environment variables |
| [Contributing](Contributing) | How to contribute code, content, and translations |
| [Roadmap](Roadmap) | Planned features and improvements |
| [Changelog](Changelog) | Release history and recent updates |

## What's New (recent releases)

See the full [Changelog](Changelog) for the release-by-release history. Recent highlights:

- **Weekly backend & repo upkeep (v10.144.0)** — safe dependency refresh: `@supabase/supabase-js` CDN pin, npm lockfiles (axe-core, Playwright, MCP SDK) updated within their existing ranges; all repo guard scripts re-verified.
- **Transparency page & dev-blog polish (v10.143.0)** — mobile chart/table fixes on the transparency page; three developer-facing blog posts rewritten for a general audience.
- **Plain-language sweep (v10.142.0)** — engineering jargon removed from user-facing copy sitewide; a monthly routine now keeps it that way.
- **Honest live numbers + self-hosted fonts (v10.141.x)** — transparency page shows true all-time platform numbers; 59 self-hosted web fonts remove the Google Fonts dependency; a deploy-verification guard catches silently-dropped Netlify webhooks.
- **Findable games, honest course hours (v10.140.0)** — search/filter across the 135-game library; every flagship course states its time-to-complete up front.

## About ImpactMojo

ImpactMojo is a free learning platform providing rigorous, practical educational content on MEAL, Theory of Change, research methods, gender studies, and development economics for NGOs, impact practitioners, and students across South Asia.

**Current version:** v10.144.0 (July 2026)

- **Live site:** [impactmojo.in](https://www.impactmojo.in)
- **Repository:** [github.com/ImpactMojo/ImpactMojo](https://github.com/ImpactMojo/ImpactMojo)
- **Issues:** [Bug Tracker](https://github.com/ImpactMojo/ImpactMojo/issues)
- **Discussions:** [Community Forum](https://github.com/ImpactMojo/ImpactMojo/discussions)

## Getting Started

```bash
git clone https://github.com/ImpactMojo/ImpactMojo.git
cd ImpactMojo
python -m http.server 8000
# Open http://localhost:8000
```

## License

Dual license: **MIT** for source code, **CC BY-NC-ND 4.0** for educational content. See [LICENSE](https://github.com/ImpactMojo/ImpactMojo/blob/main/LICENSE).
