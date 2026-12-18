# LINKUP Public Website — Prototype v1.0

This is a static, public-facing website prototype based on the LINKUP brief and the supplied starter ZIP.

## Pages
- `index.html` — homepage
- `about.html` — mission, vision, values and privacy principles
- `projects.html` — public project explorer with search, category filter and sorting
- `project.html?id=...` — illustrative project detail page
- `discovery.html` — public people discovery with search and area filter
- `communities.html` — illustrative future community concepts
- `how-it-works.html` — Discover → Connect → Collaborate → Build
- `login.html` / `signup.html` — honest entry pages; authentication is not implemented

## Run locally
Open `index.html` in a browser, or serve this folder with any static HTTP server.

## Important product boundaries
- Sample projects, profiles and communities are fictional illustrative content.
- The public website is separate from the authenticated LINKUP application.
- Login and registration are deliberately not simulated. No credentials are collected.
- Configure the actual, separately deployed application URL in `assets/js/site.js` (`authBaseUrl`) when the authentication service exists.
- Standalone communities are presented as a future direction, not a confirmed MVP capability.
- The site uses remote Unsplash image URLs and Google Fonts; internet access is required for those assets.

## Technology
Vanilla HTML, CSS and JavaScript. No build step or framework required.
