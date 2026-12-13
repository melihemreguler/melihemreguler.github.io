# melihemre.dev

Personal site and resume of Melih Emre Güler, backend developer.
Built with [Hugo](https://gohugo.io) and served by GitHub Pages.

- Site: https://melihemre.dev
- Resume as JSON ([JSON Resume](https://jsonresume.org/schema) format): https://melihemre.dev/resume.json

```sh
curl https://melihemre.dev/resume.json
```

## How it works

```
data/resume.yaml ──► Hugo templates ──► index.html    (for people)
                 └─► JSON output    ──► resume.json   (for curl)
```

All content lives in `data/resume.yaml`. The page has no JavaScript,
no web fonts and no external requests.

## Project layout

```
hugo.toml                     site config and the resume.json output format
data/resume.yaml              resume content (JSON Resume + project card fields)
layouts/home.html             page layout
layouts/home.resume.json      renders /resume.json
layouts/_partials/            sidebar and sections
assets/css/main.css           styles, light and dark theme
static/CNAME                  custom domain
static/cv/                    resume PDF (web version: no phone number, no references)
.github/workflows/pages.yml   build and deploy
```

## Run locally

Requires Hugo 0.172.2 (`brew install hugo`).

```sh
hugo server              # http://localhost:1313
hugo --gc --minify       # builds into public/
```

## Update the resume

Edit `data/resume.yaml` and set `meta.lastModified`. Projects with
`featured: true` show as cards with `problem`, `design` and `result`;
the others are listed under Earlier projects.

The PDF comes from the LaTeX resume on Overleaf. Set `\webversiontrue`,
recompile, download the PDF, save it as
`static/cv/melih-emre-guler-cv.pdf`, then set `\webversionfalse` again.

## Deploy

Pushes to `main` build and deploy through GitHub Actions; pull requests
only build. The Hugo version is pinned in the workflow (`HUGO_VERSION`),
so keep it in step with your local Hugo.

## History

The previous Next.js version, served from Kubernetes, is tagged
[`v2.0.0`](https://github.com/melihemreguler/melihemreguler.github.io/tree/v2.0.0).
