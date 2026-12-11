<p align="center">
  <img src="./logo.png" alt="Macroly logo" width="120">
</p>

<h1 align="center">Macroly</h1>
<p align="center"><strong>Jurnal Makan Indonesia · Indonesian Food Journal</strong></p>
<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Project status: prototype" src="https://img.shields.io/badge/Status-Prototype-2e7d32">
</p>
<p align="center">
  <a href="https://dawgselmo651.github.io/macroly-app/"><strong>Open web app</strong></a> ·
  <a href="./privacy.html">Privacy notice</a> ·
  <a href="https://github.com/dawgselmo651/macroly-app/issues">Feedback</a>
</p>

## Product overview

Macroly is a mobile-first food journaling web application designed around everyday Indonesian eating habits. It brings meal logging, hydration, food expenses and personal insights into a single interface, without requiring an account.

### Problem & solution

| Product challenge | Macroly's approach |
| --- | --- |
| Local foods can be difficult to find in generic food trackers. | Searchable Indonesian food references with example serving sizes. |
| Daily logging can feel time-consuming. | Free-text food matching, quick entries, favorites and reusable meal combinations. |
| Food records can be difficult to interpret. | Daily summaries, food group visualization, and 7- and 30-day charts. |
| Food spending is often recorded separately. | Optional price input and weekly food expense summary. |

## Key features

- **Food journal:** record, edit and delete meals, with estimated calories, protein, carbohydrates and fat.
- **Localized search:** Indonesian foods and drinks, typo-tolerant search, and rule-based everyday-language food input.
- **Hydration and spending:** log water intake and optional meal prices.
- **Interactive insights:** daily dashboard, calendar history, and energy and macronutrient charts.
- **Habit support:** streaks, badges, food-group visualization and Ramadan mode.
- **Personalization:** light and dark themes, optional personal goals, and adult nutrition estimates.
- **Local data:** browser storage, JSON backup and restore, CSV export, and automatic IndexedDB snapshots.
- **Web app integration:** web manifest and service worker for caching application assets.

## Product and business perspective

The intended audience is Indonesian users who want a convenient way to record their everyday meals. The product emphasizes localization, a low-friction onboarding experience and accessible visual feedback.

Potential validation metrics include task completion for first-time meal logging, time required to record a meal, search success rate, and repeat journaling activity. These are proposed evaluation criteria, not measured results.

## Technology stack

| Component | Technology |
| --- | --- |
| Interface | HTML5, CSS3, responsive layout |
| Application logic | Vanilla JavaScript |
| Local storage | LocalStorage and IndexedDB |
| Visualization | CSS, SVG and Canvas |
| Deployment | GitHub Pages |
| PWA integration | Web manifest and service worker |

## Run locally

No package installation or backend server is required.

```bash
git clone https://github.com/dawgselmo651/macroly-app.git
cd macroly-app
python -m http.server 8000
```

Open `http://localhost:8000/` in your browser. A local HTTP server is preferable to opening the HTML file directly when testing browser storage and service worker behavior.

## Repository structure

```text
macroly-app/
├── index.html       # Main application
├── manifest.json    # Web app metadata
├── sw.js            # Service worker
├── logo.png         # Brand artwork
├── icon-192.png     # App icon asset
├── icon-512.png     # App icon asset
├── privacy.html     # Privacy information
└── README.md        # Project documentation
```

## Future improvements

- Verify nutrition references and serving-size estimates against reliable sources.
- Conduct usability and accessibility testing with intended users.
- Improve natural-language matching and error handling.
- Review offline caching, backup integrity and installation behavior across browsers.

## Privacy and limitations

Macroly is a prototype for personal journaling, not a medical device or a substitute for professional nutrition advice. Nutrition values are estimates and vary with ingredients, portions and preparation. Records and profiles are stored in the browser; clearing site data can remove them. Exported backups may contain personal information.

See the [privacy notice](./privacy.html) for more details.

---

**Macroly · Jurnal Makan Indonesia** — a digital product exploration focused on local consumer needs.
