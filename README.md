# Yusuf Ojo Raifu — Portfolio

A fast, accessible, dependency-free personal portfolio site. Plain HTML and CSS with about 20 lines of JavaScript for the light/dark theme toggle.

## Contents
- About, experience, projects, education, skills and certifications, contact.
- All copy comes from the approved LinkedIn profile draft; nothing is invented (no metrics, no unconfirmed dates).

## Features
- Responsive layout (desktop and mobile), semantic landmarks, skip link, visible focus states.
- Light and dark themes: follows the system setting, with a manual toggle remembered in `localStorage`.
- Respects `prefers-reduced-motion`; print stylesheet included.
- No frameworks, build step, trackers or external requests (system font stack).

## Structure
```
index.html   page content
styles.css   design tokens and layout
script.js    theme toggle
assets/      portrait and favicon
screenshots/ desktop and mobile previews
```

## Run locally
```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying
This repository is private and the site is not deployed. It is static, so it can be hosted by GitHub Pages, Vercel or Netlify when the owner decides to publish it.
