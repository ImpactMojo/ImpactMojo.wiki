# Reading Companions

> _Formerly "Book Companions" — renamed July 2026 because the collection now includes journal articles, essays, chapters and reports, not only books. The URL path stays `/BookSummaries/`._

Interactive reading companions that turn key development texts — books, papers, essays, chapters and reports — into self-guided learning experiences. Each summary is a self-contained HTML page in `/BookSummaries/` with chapter navigation, AI-powered Q&A, interactive tools, and glossary concepts.

**Total: 194 reading companions live** (current count, July 2026).

> **📢 July 28, 2026 expansion — 149 → 163.** Fourteen new full-text-grounded companions from the latest source library:
> - **Politics & nonviolence** — From Dictatorship to Democracy and The Technique of Nonviolent Action (Gene Sharp); Walking with the Comrades (Arundhati Roy).
> - **History & society** — Who Owns the Past? (Shaan Kashyap); The Range of the River (Iftekhar Iqbal); The Monster in Your Path (Sharika Thiranagama, caste in Kerala); Fantasy and the Politics of Subversion (Mayurika Chakravorty); First Helpings (Albon & Palmer).
> - **Science & health** — The Body Electric (Becker & Selden, contested claims framed as argument); the WHO Framework for Health Tech in Low-Resource Settings.
> - **Teaching & Learning** (new category) — The Science of Learning (Deans for Impact); Understanding Memory and Learning (Evidence Based Education); Cognitive Load Theory in Practice (CESE, NSW); The Science and Application of Positive Psychology (Cheavens & Feldman).
>
> Also a full-text upgrade to the **Education for Social Purpose** companion (Azim Premji University), now 25 sections. Shipped in v10.160.0 (#865).

> **📢 July 2026 expansion — 55 → 106.** A batch of 51 new companions was added from a curated source library, spanning:
> - **Political & canonical theory** — Hind Swaraj, Annihilation of Caste, On Populist Reason, 1984, The Vedic People, India Unshackled, A Brief History of the Present.
> - **India politics & political economy** — Elite Parties Poor Voters, Unlimited (Aspirational Politics), Idea of Minority, Jaffrelot–Ahmed 2024, Real State of the Economy 2026.
> - **Research methods & M&E** — Impact Evaluation, Causality in Policy, NVivo, Experience Sampling, Health Inequality Monitoring, Scale Development, Responsible Research, Formative Research, Co-design, Digital Interventions, Challenges in Research Policy, Lumina SSR.
> - **Statistics / data / coding** — Introductory & Beginning Statistics, Spatial Econometrics, Reading Charts, NumPy, Introducing Python, Python Cookbook, ML Systems, Statistics for Non-Statisticians.
> - **Papers & essays** — Social Safety Nets meta-analysis, Urimai Thogai cash transfers, Wages for Housework, Dhar gender attitudes, Appadurai, Asad ×2, Marxism in Translation, Rightist Violence, Poisoned Wells (DNS censorship), How Image AI Works.
> - **Gandhi & education** — The Story of My Experiments with Truth, Fischer's Life of Mahatma Gandhi, A Year of Havoc, PINDICS, Learning About Learning.
>
> New tooling: `scripts/build-book-companion.py` (spec → page) and `scripts/extract-pdf-text.py` (PyMuPDF + Tesseract OCR) make companions reproducible from a content spec.

## Featured / Anchor Texts

| Book | Author | Chapters | Category |
|------|--------|----------|----------|
| The Handbook of Social Protection | Hanna & Olken (MIT Press 2026) | 30+ | Social Protection & Policy |
| Development Economics | Debraj Ray (Princeton 1998) | 18 | Economics & Development |
| Beyond Developmentality | Debal Deb (Earthscan 2009) | 9 | Eco-socialist critique / Development theory (v10.20.0) |
| Design Thinking | Andrew Pressman (Routledge 2019) | 10 | Innovation & Problem-Solving |
| Basic Econometrics | Gujarati & Porter (McGraw-Hill) | 22 | Econometrics |
| Econometrics by Example | Gujarati (Palgrave Macmillan) | 20 | Econometrics |
| Poor Economics | Banerjee & Duflo (PublicAffairs 2011) | 10 | Development Economics (v10.78.0) |
| Why Nations Fail | Acemoglu & Robinson (Crown 2012) | 12 | Development Economics (v10.78.0) |
| Development as Freedom | Amartya Sen (Knopf/OUP 1999) | 12 | Development Economics (v10.78.0) |
| Capital in the Twenty-First Century | Thomas Piketty (Harvard/Belknap 2014) | 4 Parts | Development Economics (v10.78.0) |
| India After Gandhi | Ramachandra Guha (Picador/HarperCollins 2007) | 13 | History & Politics (v10.78.0) |

## Categories Covered (163 total)

- **Development economics**: Ray, Banerjee & Duflo (Poor Economics), Acemoglu & Robinson (Why Nations Fail), Sen (Development as Freedom), Piketty (Capital in the Twenty-First Century), History of Economic Thought, Beyond Developmentality (Deb)
- **History & politics**: Guha (India After Gandhi)
- **Social protection**: Hanna & Olken Handbook
- **Econometrics & Statistics**: Basic Econometrics, Econometrics by Example, Naked Statistics, Damned Lies and Statistics
- **Data viz & narrative**: Tufte (Visual Display), Truthful Art (Cairo), SWD (Knaflic), Info We Trust (Andrews), RSOE, GoG, TED Talks
- **Management / Productivity**: Atomic Habits, Deep Work, Eat the Frog, 4-Hour Workweek, Ultralearning, Grit
- **Marketing / Sales / Influence**: 21 Laws of Leadership, 22 Laws of Marketing, Influence (Cialdini), Pre-suasion, Radical Candor, To Sell Is Human
- **Systems**: Thinking in Systems (Meadows)
- **Climate communication**: Storytelling Climate Solutions, IPCC Climate Comms

See [#272](https://github.com/ImpactMojo/ImpactMojo/issues/272) for the BookSummaries Q3 2026 roadmap.

**Total:** 163 books, 500+ chapters, 900+ glossary concepts

## Features

Every book summary includes:

- **Chapter-by-chapter navigation** — collapsible sections with key concepts, evidence findings, and reflection prompts
- **AI-powered Q&A** — ask questions about the book's content via Gemini AI (runs client-side, no login required)
- **Interactive data tools** — varies by book (e.g., SP Spending Explorer, Targeting Simulator, Transfer Size Calculator, Cost-Effectiveness chart for the Social Protection handbook)
- **Learning pathways** — curated reading sequences for different practitioner goals
- **Glossary** — 40–65 concepts per book with plain-language definitions
- **Responsive design** — works on mobile and desktop with ImpactMojo standard theming
- **Reduced-motion support** — floating decorations respect `prefers-reduced-motion`

## How to Suggest a New Book

We're looking for books that are:
- **Foundational texts** in development practice, economics, or social policy
- **Relevant to South Asian practitioners** in NGOs, government, or academia
- **Substantial enough** to warrant an interactive companion (10+ chapters)

To suggest a book:

1. Open a [GitHub Discussion](https://github.com/ImpactMojo/ImpactMojo/discussions/categories/ideas) in the **Ideas** category
2. Include the book title, author, publication year, and why it's relevant for development practitioners
3. Briefly describe what interactive tools or data explorations would complement the book

## Technical Details

- Each book is a single self-contained HTML file (inline CSS + JS)
- AI Q&A uses the Gemini API (`$GEMINI_API_KEY`) with client-side calls
- No build step or dependencies — open the HTML file directly
- Files follow ImpactMojo standard design: floating paper airplane SVG, 4-section footer with social links
- See [Architecture](Architecture#booksummaries-architecture) for the full technical overview
