# David Vicuna — Personal Portfolio

Investment analyst and builder working at the intersection of **public markets**, **applied AI**,
and **software**. This repo is the source of my personal site.

**Live:** https://davidvicunap.github.io/PersonalPortfolio/

- 𝕏 — [@VicunaInvest](https://x.com/VicunaInvest)
- Substack — [Investment Edge](https://davidvicuna.substack.com)
- LinkedIn — [davidvicunap](https://www.linkedin.com/in/davidvicunap/)
- GitHub — [davidvicunap](https://github.com/davidvicunap)

---

## What's on the site

**`index.html` — the main portfolio**

| Section | What it is |
| --- | --- |
| **Hero** | Who I am at a glance: Apple, Investment Edge, Capilano BBA, CFA Level I |
| **About** | Where finance, technology and client advisory meet |
| **Experience** | SMB Account Manager at Apple Retail; Founder & Analyst at Investment Edge |
| **Investment Edge** | My research venture, its framework, and the three Yahoo Finance-syndicated reports |
| **Projects** | Markets Lab, Investor Hub, AI second brain, LearnOnChain, modeling tools, Project VAM |
| **Mindset** | The entrepreneurial principles behind the work |
| **Education** | BBA (Capilano University), CFA Level I, certifications and skills |
| **Contact** | Email, LinkedIn, X, Substack, GitHub |

**`lab.html` — Markets Lab** (the previous site, kept intact): portfolio dashboard, TradingView
charts, second-brain diagram and command palette.

### Filling in placeholders

Anything still to confirm is wrapped in `<span class="todo">…</span>` and shows as a dashed yellow
tag. Search `index.html` for `class="todo"`.

- Add `headshot.jpg` next to `index.html` to replace the "DV" monogram.
- Add `resume.pdf` next to `index.html` and the Résumé buttons appear automatically.

---

## Tech

Static HTML (`index.html` + `lab.html`) — no framework, no build step, no trackers. Deployed straight to
GitHub Pages. External dependencies are Google Fonts and TradingView chart embeds; every icon
is an inline SVG sprite, so the page ships no icon font.

Features worth knowing about:

- **Light / dark theme** — follows `prefers-color-scheme`, overridable, persisted to `localStorage`
- **Command palette** — <kbd>⌘K</kbd> / <kbd>Ctrl+K</kbd> to jump to any section, holding or link
- **Accessible by default** — keyboard-operable throughout, ARIA state on every control,
  honours `prefers-reduced-motion`, and readable with JavaScript disabled

---

## Editing the Markets Lab portfolio

Everything the Portfolio section renders — cards, table, allocation donut, summary stats, and the
command-palette entries — is driven by a single `HOLDINGS` array in the `<script>` block of
`lab.html`. Search for `PORTFOLIO DATA`.

```js
{
    ticker: 'TSLA', tv: 'NASDAQ:TSLA', name: 'Tesla, Inc.',
    cls: 'Equity', theme: 'AI & Autonomy', tags: ['equity', 'ai'],
    weight: 22,        // target allocation %, across all entries should total 100
    conviction: 5,     // 1–5
    color: '#15596F',  // donut segment
    thesis: 'One-paragraph summary shown on the card.',
    why:       ['Bullet points — why I own it'],
    catalysts: ['What could re-rate it'],
    risks:     ['What would prove me wrong'],
    link: 'https://davidvicuna.substack.com/p/...'   // '' hides the thesis link
}
```

Add, remove or reorder entries and the whole section follows. Two conventions:

- `isCash: true` marks a cash entry — it sorts last, shows no conviction rating, and is excluded
  from "largest position" and "average conviction".
- `tags` drive the filter chips, defined in the `FILTERS` array just below `HOLDINGS`.

> **Weights are self-reported and updated by hand.** They are not wired to a brokerage feed.
> Update them when the book changes.

The Second Brain stages (`BRAIN`) and the Markets benchmarks (`BENCHMARKS`) are configured the
same way, in arrays right below `HOLDINGS`.

## Running locally

```sh
python3 -m http.server 8000     # then open http://localhost:8000
```

---

*Nothing published here is investment advice.*
