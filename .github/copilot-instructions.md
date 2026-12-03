# Copilot Instructions

Personal blog (dasasathyan.github.io) built with Jekyll using the Hyde theme (on Poole), deployed by GitHub Pages (custom domain via `CNAME`). No tests or linters.

## Build / run

```
gem install jekyll jekyll-paginate jekyll-gist redcarpet jekyll-relative-links
jekyll build      # output to _site/
jekyll serve      # http://localhost:4000
```

Plugins are listed in `_config.yml`; `markdown: kramdown`, `highlighter: rouge`.

## Architecture

- `_layouts/default.html` is the base (includes `_includes/head.html` and `_includes/sidebar.html`); `page.html` and `post.html` extend it.
- `index.html` renders paginated posts (`paginate: 5`, `jekyll-paginate`) and shows each post's `excerpt`, which is everything before `<!--more-->` (`excerpt_separator` in `_config.yml`).
- `atom.xml` is the feed; `about.md`, `contact.md`, `404.html` are top-level pages.
- Posts live in `_posts/<category>/` (`tech`, `history`, `sanathana-dharma`). The folder is just organisation; the public URL comes from the explicit `permalink` front matter.
- Styles are in `assets/css/` (`poole.css`, `hyde.css`, `syntax.css`); images in `assets/`.

## Post conventions

- Filename: `YYYY-MM-DD-slug.md`.
- Front matter: `layout: post`, `title`, `date`, and `permalink: "/<category>/<slug>"` (always set explicitly, e.g. `/tech/gitops-in-kafka`).
- Put a short intro paragraph, then `<!--more-->` so the home page excerpt is sensible.
- Content is first-person; tech posts cover DevOps/Terraform/Kafka, others cover Indian history and Sanathana Dharma.
- `relative_links` is enabled for pages (not collections), so relative `.md` links work in pages.
