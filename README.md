# Wadley Moise Portfolio

Static portfolio site for wadwarp.ca.

- `site/` is the deployable static root (index.html, assets/). No build step.
- `npm install && npm start` serves it locally on http://localhost:3000.
- Hosting: on every push to `main`, `.github/workflows/deploy.yml` copies
  `site/` into the public repo `Moisekenge/wadwarp.ca`, which GitHub Pages
  serves at https://wadwarp.ca. This source repo stays private.
- `netlify.toml` and `vercel.json` are kept as zero-config fallbacks for
  those hosts (publish directory `site`, no build).
- `Wadley Moise Portfolio.html` is the original single-file bundle the site was unpacked from.
