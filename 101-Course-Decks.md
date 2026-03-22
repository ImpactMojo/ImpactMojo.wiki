# 101 Course Decks

Visual presentation decks for ImpactMojo's 39 foundational courses, generated via the [Gamma API](https://gamma.app). Each deck is approximately 60 slides with Indian folk art illustrations matching the course's learning track.

## Overview

- **23 decks available** (18 with PDF exports, 5 on Gamma directly)
- **16 decks coming soon** (queued for Gamma API credit replenishment)
- **Access pattern:** `https://101.impactmojo.in/{course-slug}`

## Art Styles by Learning Track

Each learning track uses a distinct Indian folk art tradition to create a visual identity:

| Track | Art Style | Origin | Visual Character |
|-------|-----------|--------|-----------------|
| MEL & Research | Warli | Maharashtra | Geometric figures, triangles, circles |
| Data & Technology | Gond | Madhya Pradesh | Intricate dot patterns, nature motifs |
| Policy & Economics | Kalamkari | Andhra Pradesh | Flowing narrative scenes, fine linework |
| Gender & Equity | Madhubani | Bihar | Bold colors, symmetrical patterns |
| Health & Communication | Pattachitra | Odisha | Detailed mythological scenes, borders |
| Philosophy & Governance | Pichwai | Rajasthan | Temple art, lotus motifs, rich palette |

## Available Decks (23)

### MEL & Research (Warli)
- Survey Design Essentials
- Introduction to Qualitative Methods
- Mixed Methods Research
- Sampling Strategies
- Data Collection Methods
- MEL Frameworks

### Data & Technology (Gond)
- Data Visualization for Development
- Introduction to GIS
- Digital Data Collection
- Data Management Essentials

### Policy & Economics (Kalamkari)
- Introduction to Development Economics
- Political Economy Analysis
- Cost-Benefit Analysis
- Public Finance Basics

### Gender & Equity (Madhubani)
- Understanding WEE
- Gender Mainstreaming
- Care Economy

### Health & Communication (Pattachitra)
- Social and Behavior Change Communication
- Public Health Essentials
- Climate Adaptation

### Philosophy & Governance (Pichwai)
- Decolonizing Development
- Community-Led Development

## Coming Soon (16)

The remaining 16 foundational courses are queued for Gamma deck generation. These will be added as API credits replenish.

## For Educators

**Using decks in workshops:**
- Each deck is designed for a ~90-minute session
- Slides include discussion prompts and reflection questions
- PDF exports are available for 18 decks (for offline use or printing)
- Pair a deck with the corresponding foundational course for deeper study

**Customization:**
- Decks are hosted on Gamma and can be viewed full-screen
- Educators can use the slide content as a starting point for their own presentations
- All content is licensed under CC BY-NC-ND 4.0

## Technical Details

- Decks are generated and synced via `scripts/gamma-sync.js`
- Course metadata is read from `catalog_data.json`
- Deck URLs are stored in `data/gamma-decks.json`
- The subdomain `101.impactmojo.in` redirects to the appropriate deck
- See [Architecture](Architecture#gamma-api-integration-101-course-decks) for the sync pipeline
