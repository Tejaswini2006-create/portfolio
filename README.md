# Teju — Portfolio

A clean, modern, single-page personal portfolio built with vanilla HTML, CSS, and JavaScript. No frameworks, no build step — just open it in a browser.

![Status](https://img.shields.io/badge/status-live-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![No dependencies](https://img.shields.io/badge/dependencies-none-success)

---

## Preview

Open `index.html` in your browser, or serve it locally (see [Getting Started](#getting-started)).

## Features

- **Dark theme** with gradient accents and a glassy sticky navbar
- **Hero section** with availability badge and call-to-action buttons
- **About** section with animated stat cards
- **Skills** tag cloud with hover interactions
- **Projects** grid with 4 cards and subtle hover lift
- **Contact** card with mailto link
- **Scroll-reveal animations** via `IntersectionObserver`
- **Fully responsive** — mobile, tablet, and desktop
- **Accessible** — semantic HTML, respects `prefers-reduced-motion`
- **Zero dependencies** — a single self-contained file
- Auto-updating copyright year

## Tech Stack

| Layer      | Technology                                  |
| ---------- | ------------------------------------------- |
| Markup     | HTML5                                       |
| Styling    | CSS3 (custom properties, grid, flexbox)     |
| Behavior   | Vanilla JavaScript                          |
| Typography | Inter (Google Fonts)                        |

## Project Structure

```
portfolio/
├── index.html   # The entire portfolio (HTML + CSS + JS)
└── README.md    # This file
```

## Getting Started

### Option 1 — Open directly

Just double-click `index.html`, or open it in your browser:

```bash
xdg-open index.html      # Linux
open index.html          # macOS
start index.html         # Windows
```

### Option 2 — Serve locally

Using Python (no install needed on most systems):

```bash
python3 -m http.server 8080
```

Then visit <http://127.0.0.1:8080>.

Using Node.js:

```bash
npx serve .
```

## Customization

Open `index.html` and edit the following:

| What to change        | Where                                          |
| --------------------- | ---------------------------------------------- |
| Name / logo           | `.logo` in the `<header>`                      |
| Headline & intro      | `<h1>` and `.lede` inside `.hero-inner`        |
| About text            | `#about` section                               |
| Statistics            | `.stat` blocks in `#about`                     |
| Skills                | `.tag` elements in `#skills`                   |
| Projects              | `<article class="project">` blocks in `#projects` |
| Email                 | `mailto:` link in `#contact`                   |
| Colors / theme        | `:root` custom properties at the top of `<style>` |

### Theme colors

```css
:root {
  --bg: #0b0d12;       /* page background   */
  --card: #161a24;     /* card background   */
  --text: #e8eaf2;     /* primary text      */
  --muted: #9aa3b8;    /* secondary text    */
  --accent: #6c8cff;   /* blue accent       */
  --accent-2: #a855f7; /* purple accent     */
}
```

## Deployment

Because it's a single static file, it deploys anywhere:

- **GitHub Pages** — Settings → Pages → deploy from `main`, root folder
- **Netlify** — drag and drop the folder, or connect the repo
- **Vercel** — import the repo, no build command needed
- **Cloudflare Pages** — same as above

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). `IntersectionObserver` degrades gracefully in very old browsers — content stays visible.

## Contributing

This is a personal portfolio, but suggestions are welcome. Open an issue or a pull request.

## License

Released under the [MIT License](https://opensource.org/licenses/MIT).

---

Made with ☕ and care by **Teju**.
