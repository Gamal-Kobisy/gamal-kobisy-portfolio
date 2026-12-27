# Gamal Kobisy — Portfolio

A polished, single-page static portfolio for Gamal Kobisy, ready for GitHub Pages.

## Files

- `index.html` — page content and structure
- `styles.css` — responsive, accessible styling
- `script.js` — mobile navigation and footer year
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Preview locally

Open `index.html` in a browser, or run a small static server from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a GitHub repository, for example `portfolio` under the `Gamal-Kobisy` account.
2. Push these files to the repository root on the `main` branch.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. GitHub will publish the site at a URL like:
   `https://gamal-kobisy.github.io/portfolio/`

If the repository is named `Gamal-Kobisy.github.io`, the site will instead be published at:
`https://gamal-kobisy.github.io/`

## Custom domain (optional)

1. In **Settings → Pages → Custom domain**, enter the domain.
2. Add the DNS records GitHub shows at the domain registrar.
3. Wait for DNS verification, then enable **Enforce HTTPS** when available.
