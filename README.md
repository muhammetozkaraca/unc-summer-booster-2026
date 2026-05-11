# Summer Booster 2026

Source for the **UNC Political Science Summer Booster 2026** website. Built as a classic R Markdown website and deployed to GitHub Pages via GitHub Actions.

## Local development

You need R (≥ 4.2) and the following packages:

```r
install.packages(c("rmarkdown", "knitr", "bslib"))
```

To render the site locally:

```r
rmarkdown::render_site()
```

The rendered site is written to `_site/`. Open `_site/index.html` in a browser to preview.

## Deployment

The workflow at `.github/workflows/render-and-deploy.yml` renders the site on every push to `main` and publishes the output to the `gh-pages` branch. After the first successful run, enable Pages in the repository:

> **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `gh-pages` / `(root)`**

The site will then be available at `https://USERNAME.github.io/REPO/`.

## Editing content

| Page | File |
|---|---|
| Home | `index.Rmd` |
| Readings & Resources | `readings.Rmd` |
| R | `r.Rmd` |
| Contact | `contact.Rmd` |
| Site config (navbar, theme) | `_site.yml` |
| Styling | `styles.css` |
| Footer | `footer.html` |

Search the source for `TODO` to find spots that still need filling in (faculty names, Zoom URLs, a couple of resource links from the syllabus).

## Adding a page

1. Create `newpage.Rmd` at the root with a YAML header (`title:` line is enough).
2. Add a corresponding entry under `navbar.left` in `_site.yml`.
3. Commit and push — the Action will rebuild.
