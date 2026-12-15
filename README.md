# Imanul Aiman · Portfolio

Static site (HTML, CSS, vanilla JS). No build step.

```
index.html            page content
styles.css            design tokens, light/dark themes, layout
main.js               theme toggle, scroll reveal, JomSG screen switcher
assets/               résumé PDF, favicon, social preview image, JomSG screenshots
.nojekyll             tells GitHub Pages to serve files as-is
```

## Preview locally

```
python -m http.server 8000
```
Open http://localhost:8000.

## Deploy to GitHub Pages

1. Create a public repo named **`aymanlerr.github.io`** (serves at `https://aymanlerr.github.io/`).
2. Push this folder to `main`:
   ```
   git init -b main
   git add .
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/aymanlerr/aymanlerr.github.io.git
   git push -u origin main
   ```
3. Repo **Settings → Pages → Source: Deploy from a branch → `main` / root**.

If you use a different repo name (e.g. `portfolio`), the site lives at
`https://aymanlerr.github.io/portfolio/`; update the `og:image` URL in `index.html` to match.

## Updating

- New résumé: replace `assets/Imanul-Aiman-Resume.pdf` (keep the filename).
- New project: copy the `#work` section's `.case` block in `index.html`.
