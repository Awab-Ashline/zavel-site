# Zavel

One-page scrolling site for Zavel: the vision, the companies (Platinum Education Services, Study Now and new ventures) and the board, with a 3D Zavel mark built in three.js.

## View it

- **Live:** served by GitHub Pages from the `main` branch. The link is in the repository's About panel.
- **On your computer:** open `index.html` in Chrome, Edge or Safari. Serve the folder locally (for example `npx serve`) so the fonts load; opening the file directly also works.

The page is marked `noindex`, so search engines are asked not to list it.

## What's in the repo

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: layout, styles and the 3D scene |
| `assets/platinum-logo-light.png` | Platinum logo, recoloured for dark backgrounds |
| `assets/team/` | Board photos, cropped to the slanted frame |
| `assets/vendor/` | three.js r147 (with RoomEnvironment and RoundedBoxGeometry) and Lenis 1.1.13, bundled so the site has no outside dependencies |
| `assets/fonts/` | Montserrat variable font (SIL Open Font License) |
| `assets/og-image.jpg` | Preview image shown when the link is shared |

Everything the page needs is in this repository, so it works offline and on any static host.

## Making changes

1. Edit `index.html`. Each section's copy sits in plain HTML under its own `<section>`.
2. Commit and push to `main`. GitHub Pages republishes within a minute or two.

Facts on the page come from Zavel's LinkedIn page, the Platinum and Study Now websites, and the board. Check any figure with the person who owns it before changing it.
