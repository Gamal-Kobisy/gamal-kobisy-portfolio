# Gamal Kobisy — Portfolio

Premium dark, work-first static portfolio for Gamal Kobisy, ready for GitHub Pages.

Live: https://gamal-kobisy.github.io/gamal-kobisy-portfolio/
Repo: https://github.com/Gamal-Kobisy/gamal-kobisy-portfolio

## Design notes

Inspired by patterns from famous developer portfolios (without copying design or text):
- Brittany Chiang: clear one-page structure, sticky identity/nav, experience + projects + contact.
- Tania Rascia: timeline and source links for projects.
- Backend portfolios: narrative around systems, contribution, stack, code links.
- Grouped skills/tools, proof near the top, work before biography, one clear contact CTA.

## Files

- `index.html` — content, SEO/Open Graph meta, structured data
- `styles.css` — responsive dark design, sticky side nav on desktop
- `script.js` — reveal animations, active nav highlighting, footer year
- `.nojekyll` — serve files as-is on GitHub Pages

## Preview locally

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

Push these files to the repository root on `main`, then in GitHub:
**Settings → Pages → Deploy from a branch → main → / (root) → Save.**
