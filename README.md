# Yusuf Ojo Raifu — Portfolio

A fast, accessible, dependency-free personal portfolio site. Plain HTML and CSS with a small script for the theme toggle and mobile menu. Typography is self-hosted (Fraunces and Inter, SIL OFL).

## Contents
- About, experience, projects, education, skills and certifications, contact.
- All copy comes from the approved LinkedIn profile draft; nothing is invented (no metrics, no unconfirmed dates).

## Features
- Editorial design: ivory and ink palette with a verdigris accent, serif display type, arch-framed portrait, timeline, featured project card and a closing contact panel.
- Responsive layout with a proper mobile menu (all links reachable; plain wrapped links if JavaScript is off), semantic landmarks, skip link, visible focus states.
- Light and dark themes: follows the system setting, with a manual toggle remembered in `localStorage`.
- Portrait is a head-and-shoulders crop of the original photo with a soft fade, with no retouching of the face.
- Respects `prefers-reduced-motion`; print stylesheet included.
- No frameworks, build step, trackers, CDNs or external requests.

## Structure
```
index.html   page content
styles.css   design tokens and layout
script.js    theme toggle and mobile menu
assets/      portrait, favicon, self-hosted fonts (assets/fonts)
screenshots/ desktop and mobile previews
```

## Run locally
```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying
This repository is private and the site is not deployed. It is static, so it can be hosted by GitHub Pages, Vercel or Netlify when the owner decides to publish it.
