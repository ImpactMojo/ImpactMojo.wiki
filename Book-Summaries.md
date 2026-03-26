# Book Summaries

Interactive book companions that turn key development texts into self-guided learning experiences. Each summary is a self-contained HTML page in `/BookSummaries/` with chapter navigation, AI-powered Q&A, interactive tools, and glossary concepts.

## Available Books

| Book | Author | Chapters | Category | URL |
|------|--------|----------|----------|-----|
| The Handbook of Social Protection | Hanna & Olken (MIT Press 2026) | 30+ | Social Protection & Policy | [View](https://www.impactmojo.in/BookSummaries/handbook-social-protection.html) |
| Development Economics | Debraj Ray (Princeton 1998) | 18 | Economics & Development | [View](https://www.impactmojo.in/BookSummaries/debraj-ray-companion.html) |
| Design Thinking | Andrew Pressman (Routledge 2019) | 10 | Innovation & Problem-Solving | [View](https://www.impactmojo.in/BookSummaries/dt-companion.html) |
| Basic Econometrics | Gujarati & Porter (McGraw-Hill) | 22 | Econometrics | [View](https://www.impactmojo.in/BookSummaries/basic-econometrics-companion.html) |
| Econometrics by Example | Gujarati (Palgrave Macmillan) | 20 | Econometrics | [View](https://www.impactmojo.in/BookSummaries/econometrics-by-example-companion.html) |

**Total:** 5 books, 100+ chapters, 200+ glossary concepts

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

1. Open a [GitHub Discussion](https://github.com/Varnasr/ImpactMojo/discussions/categories/ideas) in the **Ideas** category
2. Include the book title, author, publication year, and why it's relevant for development practitioners
3. Briefly describe what interactive tools or data explorations would complement the book

## Technical Details

- Each book is a single self-contained HTML file (inline CSS + JS)
- AI Q&A uses the Gemini API (`$GEMINI_API_KEY`) with client-side calls
- No build step or dependencies — open the HTML file directly
- Files follow ImpactMojo standard design: floating paper airplane SVG, 4-section footer with social links
- See [Architecture](Architecture#booksummaries-architecture) for the full technical overview
