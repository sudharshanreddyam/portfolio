# sreddyam — personal site

Static site, no build step, hosted on GitHub Pages.

- `index.html` — landing page: short intro, photo, links to resume, portfolio, works and socials (dark cyber-techno look with layered scroll and mouse parallax)
- `works.html` — works showcase; placeholder project cards to fill in later (copy one `<article class="card work">` block per project)
- `portfolio/index.html` — the previous one-page portfolio, kept as-is
- `img/photo.jpg` — 2:3 portrait used on the landing page
- `img/og.png` — 1200×630 link-preview thumbnail; `img/favicon.png` — tab icon
- `resume.pdf` — downloadable resume
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Local preview

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Pushing to `master` is enough — GitHub Pages serves directly from this repo.

If the site moves to a custom domain, update the `og:image` and `twitter:image` URLs in `index.html` to the new domain.
