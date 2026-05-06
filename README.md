# Angel — personal website

Static portfolio site for **Angel**: full-stack and AI-focused engineer profile, built with plain HTML, CSS, and a small amount of JavaScript (no build step).

## Contents

| Path | Purpose |
|------|---------|
| `index.html` | Page structure, copy, and metadata |
| `css/style.css` | Layout, typography, and theme |
| `js/main.js` | Mobile menu and light UX behavior |
| `assets/portfolio/` | Portfolio images and related assets |

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server, for example:

```bash
# Python 3
python -m http.server 8080

# Node (npx)
npx serve .
```

Then visit `http://localhost:8080` (port may vary by tool).

## Customize

Replace placeholders in `index.html` (name, initials in the sidebar mark, email, links, and title/meta description) so the live site matches Angel’s details. Adjust styles in `css/style.css` and add or swap images under `assets/portfolio/` as needed.
