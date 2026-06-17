# SCT_WD_1 — Interactive Navigation Menu | SkillCraft Technology

A responsive landing page for a fictional company, **SkillCraft Technology**, built for the SkillCraft Web Development internship (Task 1).

🔗 **Live demo:** _add your deployed link here after Step 4 below_

## Task brief

> Create an interactive navigation menu that changes color or style when scrolled or when hovering over a menu item. The navigation menu should have a fixed position and be visible on all pages.

## Features

- **Fixed navigation bar** — stays pinned to the top of the viewport at all scroll positions.
- **Scroll-reactive style change** — the nav starts transparent over the hero and switches to a solid, blurred background with a shadow once the page is scrolled past 40px.
- **Hover micro-interaction** — each menu item draws in an animated underline with a glowing node, evoking a circuit trace.
- **Active-section highlighting** — the current section is detected with `IntersectionObserver` and highlighted in the nav as you scroll.
- **Mobile navigation** — below 800px the links collapse into a hamburger-triggered dropdown menu.
- **Fully responsive layout** — hero, about, program tracks, process, showcase, and contact sections all adapt down to small mobile screens.
- Built with plain **HTML, CSS, and vanilla JavaScript** — no frameworks or build step required.

## Tech stack

| Layer | Choice |
|---|---|
| Structure | Semantic HTML5 |
| Styling | CSS3 (custom properties, Flexbox, Grid) |
| Behavior | Vanilla JavaScript (`IntersectionObserver`, scroll & click listeners) |
| Fonts | Space Grotesk, Inter, IBM Plex Mono (Google Fonts) |

## Project structure

```
SCT_WD_1/
├── index.html      # Page structure and content
├── styles.css      # All styling, including the nav's scroll/hover states
├── script.js       # Scroll detection, mobile menu, active-link tracking
└── README.md
```

## Running locally

No build tools or dependencies are required.

1. Clone the repo: `git clone https://github.com/<your-username>/SCT_WD_4.git`
2. Open `index.html` directly in a browser, **or** serve it locally:
   ```
   cd SCT_WD_1
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Deployment

This project is deployed with **GitHub Pages** directly from the `main` branch. See the full write-up in the accompanying guide for step-by-step setup.

## Author

Built as part of the **SkillCraft Technology** internship program.
