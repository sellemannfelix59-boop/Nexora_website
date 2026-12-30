# NEXORA Website

A responsive, dark premium landing page for the NEXORA desktop-suite project.

## Run locally
Open `index.html` in a browser. For a local development server, you can use the VS Code Live Server extension.

## Deploy to Cloudflare Pages
This is a static website:
- Build command: leave empty (or use `exit 0` if the dashboard requires a command)
- Build output directory: `/` for direct upload workflows, or the repository root `.` for Git-connected Pages projects depending on the selected setup.
- No framework preset is required.

## Before publishing
Update the GitHub link in `index.html` to your actual repository.
Replace `hello@example.com` with a contact address only if you want to publish one.
Add real screenshots and the actual download URL only after a tested NEXORA release exists.
Do not claim features are available until they are implemented and verified.

## Files
- `index.html` — page structure and content
- `styles.css` — responsive visual design and animations
- `app.js` — mobile navigation, reveal animations and interactions
- `assets/favicon.svg` — NEXORA favicon

The page uses Google Fonts when online and falls back to system fonts if unavailable.
