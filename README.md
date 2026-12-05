# data-science-portfolio

Source of my portfolio website, published with GitHub Pages at
**https://miowengkei.github.io/data-science-portfolio/**.

The site is written in plain HTML and CSS inside Markdown files, so every page is readable
as text and GitHub Pages only has to convert `index.md`; there is no theme, no plugin, no
JavaScript and no build step on my side.

## Pages

| File | URL | What is on it |
|---|---|---|
| `index.md` | `/` | Name, introduction, technical skills, project showcase with two visualisations, repo links, project status |
| `project.md` | `/project.html` | Full case study of the bike-share project: question, data, method, four findings, limitation |
| `assignment-01.md` | `/assignment-01.html` | Twelve regression and data-wrangling notebooks (King County house prices) |
| `assignment-02.md` | `/assignment-02.html` | Ten visualisation notebooks (Matplotlib, Seaborn, Plotly, Folium) |
| `cv.md` | `/cv.html` | One-page CV |

## Structure

```
.
├── _config.yml          # Jekyll: title, description, excludes this README
├── _layouts/
│   └── default.html     # doctype, head, nav, footer, {{ content }}
├── index.md             # ← entry point required by GitHub Pages
├── project.md
├── assignment-01.md
├── assignment-02.md
├── cv.md
└── assets/
    ├── css/style.css
    └── img/             # figures from the project
```

## Publishing

Settings → Pages → Build and deployment → **Deploy from a branch** → branch `main`,
folder `/ (root)` → Save. GitHub builds `index.md` with Jekyll and serves it at
`https://miowengkei.github.io/data-science-portfolio/`.

Each `.md` file starts with YAML front matter (`layout: default`, `title`, `description`);
`_layouts/default.html` supplies the surrounding page. Links use relative paths, so the site
also works when opened from the filesystem after conversion.

## Related repositories

- [`data-science-project`](https://github.com/miowengkei/data-science-project) — the bike-share pipeline, results, figures and report
- [`cisc7204-assignment-01`](https://github.com/miowengkei/cisc7204-assignment-01) — data wrangling and regression notebooks
- [`cisc7204-assignment-02`](https://github.com/miowengkei/cisc7204-assignment-02) — visualisation notebooks

## Licence

Text and figures: CC BY 4.0. Code snippets: MIT.
