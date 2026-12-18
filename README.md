# IngriKatherine.github.io

Personal website of Ingri Katherine Quevedo Rocha, live at **https://ingrikatherine.github.io**.

Built with [al-folio](https://github.com/alshedivat/al-folio) (MIT license) and deployed by GitHub Actions to the `gh-pages` branch.

## Where to edit

| What | File |
| --- | --- |
| Bio and front page | `_pages/about.md` |
| Projects (one page each) | `_projects/*.md`, images in `assets/img/projects/` |
| Publications | `_bibliography/papers.bib` |
| CV page | `_data/cv.yml` |
| Social links | `_data/socials.yml` |
| Repositories page | `_data/repositories.yml` |
| Site name, URL, settings | `_config.yml` |

To add a downloadable CV, put the PDF in `assets/pdf/` and set `cv_pdf:` in `_pages/cv.md` and `_data/socials.yml`.

## Run locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

Template documentation is in `docs/`.
