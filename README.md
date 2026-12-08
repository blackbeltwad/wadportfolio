# Wadley Moise Portfolio

Static portfolio site for wadwarp.ca.

- `site/` is the deployable static root (a single `index.html`). No build step.
- `npm install && npm start` serves it locally on http://localhost:3000.
- Hosting: GitHub Pages. On every push to `main` that touches `site/`,
  `.github/workflows/deploy.yml` publishes `site/` with the official Pages
  actions. The custom domain `www.wadwarp.ca` is set in the repo's
  Settings → Pages, and DNS is managed in Squarespace (apex A records to
  GitHub Pages, `www` CNAME to `blackbeltwad.github.io`).
- `vercel.json` is kept as a zero-config fallback host (publish directory `site`, no build).
- `Wadley Moise Portfolio.html` is the original single-file bundle the site was unpacked from.
