# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio website built with **Hugo** (static site generator, v0.157.0+). Bilingual (Portuguese default, English secondary). Deployed automatically to GitHub Pages via GitHub Actions on every push to `main`.

## Commands

```bash
# Start local development server
hugo server

# Production build (matches CI)
hugo --gc --minify --baseURL "https://afcavalcanti.github.io/"
```

No npm, Node.js, or other build tools: pure Hugo (extended, for WebP).

## Architecture

- **Content:** `data/pt.yaml` and `data/en.yaml` hold all page text (chapters, companies, education, publications, products, contact). Update both files together.
- **Configuration:** `hugo.yaml` holds only site settings, languages and the Google Analytics ID.
- **Layout:** own layout, no theme. `layouts/index.html` is the page, `layouts/404.html` the error page, `layouts/partials/` the shared pieces, `assets/css/site.css` the styles.
- **Photos:** `assets/percurso/`, referenced by file name in the data files; Hugo generates resized WebP versions.
- **Languages:** Portuguese at `/` (`content/pt/`), English at `/en/` (`content/en/`).
- **Static files:** resumes at `static/resume.pdf` and `static/en/resume.pdf`; favicons and social cards (`og-pt.png`, `og-en.png`) in `static/images/`.

### Resumes

Sources in `docs/cv/`: `curriculo.tex` (PT), `resume.tex` (EN), `estilo.tex` (shared style), `fontes/` (Barlow, OFL). Compile from `docs/cv/` with `xelatex -output-directory=build <file>.tex` and copy the PDFs to `static/resume.pdf` and `static/en/resume.pdf`. Keep them consistent with `data/*.yaml`.

## Deployment

`.github/workflows/deploy.yml` builds and publishes to GitHub Pages on every push to `main`.
