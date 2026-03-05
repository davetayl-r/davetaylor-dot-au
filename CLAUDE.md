# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A personal academic website for Dave Taylor (Research Fellow, Monash University) built with [Quarto](https://quarto.org/). Deployed to GitHub Pages via the `docs/` output directory at `www.davetaylor.au`.

## Common Commands

```bash
# Preview site locally (port 22222, auto-reloads)
quarto preview

# Render the full site to docs/
quarto render

# Render a single file
quarto render posts/my-post/index.qmd

# R: install a package and update lockfile
Rscript -e 'renv::install("packagename"); renv::snapshot()'

# R: restore packages from lockfile
Rscript -e 'renv::restore()'

# Python: activate venv and install packages
source .venv/bin/activate
pip install packagename
pip freeze > requirements.txt
```

## Architecture

**Site structure** is defined in `_quarto.yml`. Content lives in:
- `index.qmd` — home/about page (uses `about: jolla` template)
- `projects/` — grid listing; each project is a subfolder with `index.qmd`
- `research/` — academic publications and reports
- `posts/` — blog posts
- `photos/` — photo gallery
- `_metadata.yml` files in each content subfolder set `freeze: auto` and `title-block-banner: true`

**Execution freezing**: `_quarto.yml` sets `freeze: true` globally, meaning code chunks are not re-executed unless you explicitly render with `--no-freeze` or set `freeze: false` in a document. Frozen outputs are stored in `_freeze/`.

**Extensions** (in `_extensions/`):
- `fontawesome` — `{{< fa brands r-project >}}` shortcodes
- `mcanouil/iconify` — `{{< iconify fa6-brands bluesky size=1.1em >}}` shortcodes with sizing

**Styling**: Custom SCSS at `html/styles.scss`. Fonts are Montserrat (h1) and Roboto (body). Brand colours: burnt-orange `#E06632` (h1), light-orange `#FB9E07` (links). Code blocks use Merbivore Soft theme.

## Deployment

Push to `main` — GitHub Pages serves from the `docs/` directory. The `CNAME` file is copied into `docs/` on render (configured in `_quarto.yml` under `project.resources`). No CI/CD pipeline; deployment is manual (`quarto render` then commit and push `docs/`).

## Environments

- **R**: managed by `renv`. The `.Rprofile` auto-activates it. Run `renv::snapshot()` after installing packages to update the lockfile.
- **Python**: `.venv/` virtual environment (Python 3.14). Activate with `source .venv/bin/activate`. Dependencies tracked in `requirements.txt`.
