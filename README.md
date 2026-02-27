# AIToolsPro 🤖

A responsive AI tools affiliate marketing website built with **React + Vite**.

## Folder Structure

```
aitoolspro/
├── index.html                  # HTML entry point
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx                # React root mount
    ├── App.jsx                 # Root component — wires everything together
    │
    ├── styles/
    │   └── global.css          # All keyframes, utilities, responsive rules
    │
    ├── data/
    │   ├── index.js            # TOOLS, CATEGORIES, COMPARISON, SCORE_BARS, FILTERS
    │   └── storage.js          # localStorage helper (LS.get / LS.set)
    │
    ├── hooks/
    │   ├── useReveal.js        # Scroll-triggered reveal animation
    │   └── useCounter.js       # Animated number counter
    │
    └── components/
        ├── Toast.jsx           # Global toast notification system
        ├── Nav.jsx             # Sticky navbar + mobile overlay menu
        ├── Hero.jsx            # Full-viewport hero (height: 100vh)
        ├── ToolCard.jsx        # Individual tool card
        ├── ToolModal.jsx       # Tool detail popup
        ├── ToolsSection.jsx    # Filterable tool grid
        ├── FeaturedReview.jsx  # Deep-dive review with score bars
        ├── CategoriesSection.jsx # Category browse (featured + compact grid)
        ├── CompareSection.jsx  # Side-by-side comparison table
        ├── Newsletter.jsx      # Email subscription form
        ├── Footer.jsx          # 4-column footer with top picks
        └── SavedModal.jsx      # Bookmarked tools modal
```

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

## Build for Production

```bash
npm run build
npm run preview
```

## Key Features

- 🎯 **Hero fits one viewport** — `height: 100vh`, no scrolling needed to see it all
- 📌 **Sticky nav** with scroll-aware background + active section underline
- 🔖 **Bookmark system** — saved tools persist via `localStorage`
- 🎛️ **Filter tabs** — filter tools by category, persisted in `localStorage`
- 🔔 **Toast notifications** — global singleton, works from any component
- 🖼️ **Tool modals** — click any card for full details
- 📊 **Score bars** — animated percentage bars in the review section
- 🗂️ **Categories** — 2 featured large cards + 6 compact cards grid
- 📋 **Compare table** — gold/silver/bronze rank badges
- 📬 **Newsletter** — email validation + subscription state saved in `localStorage`
- 📱 **Fully responsive** — mobile menu, 2-col tablet, full desktop
- ✨ **Premium animations** — orbs, shimmer, floatY, scroll reveals, counters

## Customisation

| File | What to change |
|------|---------------|
| `src/data/index.js` | Tool listings, categories, comparison data |
| `src/styles/global.css` | Colours (`--accent`, `--bg`, …), animations |
| `src/components/Nav.jsx` | Logo text, nav links |
| `src/components/Footer.jsx` | Footer columns, social links |

## Monetisation Next Steps

1. Replace `href` values in `TOOLS` with your real affiliate links
2. Add UTM parameters to track clicks
3. Integrate an email service (Mailchimp / ConvertKit) in `Newsletter.jsx`
4. Sign up for affiliate programmes: Jasper (Impact), Midjourney, GitHub, Synthesia
