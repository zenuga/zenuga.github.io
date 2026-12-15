# Zenuga — Dario's Game Development Portfolio

A lightweight, framework-free portfolio built with semantic HTML, CSS, inline SVG, and vanilla JavaScript.

## Pages

- `index.html` is the five-chapter, scroll-snapping portfolio. Its side dial tracks the active chapter; the project menu, project preview, workbench toggle, and favorites tabs are interactive.
- `portfolio.html` is the project archive.
- `project-1.html` is the detailed Dungeons and Gungeons case study.
- `contact.html` collects email and social links.
- `style.css` contains shared page styles and the five chapter themes.

## Updating the site

Edit the chapter content in `index.html` and keep the chapter sections numbered `1` through `5` with matching `data-chapter` values and IDs. Add verified projects to `portfolio.html`; update the game summary and technical notes on its project page. The homepage artwork is inline SVG/CSS, and the featured game screenshot is the local `Images/startscreen.png` asset. No build step or JavaScript framework is required.
