<div align="center">

<img src="public/logo-squircle.svg" alt="TrypSSG" width="160" height="160" />

# TrypSSG

*A static site generator written entirely in the Trypillia language.*

[![TrypSSG CI Workflow](https://github.com/trypillia/trypssg/actions/workflows/ci.yml/badge.svg)](https://github.com/trypillia/trypssg/actions/workflows/ci.yml)
[![Test Coverage](https://img.shields.io/codecov/c/github/trypillia/trypssg?label=Test%20Coverage&logo=codecov)](https://app.codecov.io/gh/trypillia/trypssg)
[![License: CSSM Unlimited License v2.0](https://img.shields.io/badge/License-CSSM%20Unlimited%20License%20v2.0-blue.svg?logo=opensourceinitiative)](LICENSE)

[Features](#features) · [Quick Start](#quick-start) · [Configuration](#configuration-trypssgjson) · [Contributing](#contributing)

---

</div>

**TrypSSG** transforms Markdown content, structured frontmatter, and external JSON data sources into fast, deterministic static websites. Built natively in Trypillia, it combines an object-tree HTML component system, extensible content transformers, incremental caching, and a built-in live-reload development server with zero external runtime dependencies.

## Features

- **Content & Metadata:** Markdown (headings, GFM tables, lists, fenced code blocks, blockquotes, inline formatting) and Frontmatter in **YAML** (`---`), **TOML** (`+++`), and **JSON** (`{ ... }`) formats.
- **File-based Routing:** Clean URLs (`content/guide/start.md` → `dist/guide/start/index.html`) with support for `slug`, `order`, and `draft`.
- **AST HTML Object Tree & Components:** Full AST Markdown-to-HTML pipeline built on Trypillia OOP (`Element`, `Text`, `H`, `abstract class Component`) with automatic HTML escaping and pluggable layouts (`docs`, `page`, `blog`, or custom via `LayoutRegistry`).
- **Navigation & Collections:** Nested sidebar tree, breadcrumbs, previous/next pagination, grouping by `tags` and `category`, and automatic tag archive pages (`dist/tags/<slug>/index.html`).
- **Plugins & Transformers:**
  - `toc` — generates a table of contents from page headings;
  - `heading-anchors` — adds anchor links to headings;
  - `highlight` — built-in syntax highlighting (including Trypillia, JS, JSON, and Bash);
  - lifecycle hooks (`onBeforeBuild`, `onPageParsed`, `onAfterRender`, `onBuildComplete`) via `Hooks` and `interface Plugin`.
- **Data Sources (`abstract class DataSource`):** Local `.md` files (`MarkdownFileSource`) and external JSON files or HTTP(S) APIs (`JsonDataSource`).
- **Dev Server:** Built-in HTTP server using native `Socket` with automatic rebuilds on file changes and live reload.
- **Optimization & SEO:** Incremental page caching (`.trypssg-cache.json`), HTML and CSS minification, deterministic atomic builds, and automatic `404.html`, `robots.txt`, `sitemap.xml`, and `rss.xml`.

## Quick Start

Initialize a new site:

```bash
trypillia main.try init my-site
```

Build the site into `my-site/dist/`:

```bash
trypillia main.try build my-site
```

Start the local dev server with live reload:

```bash
trypillia main.try serve my-site --port 8000
# or
trypillia main.try dev my-site --port 8000
```

## Configuration (`trypssg.json`)

All fields are optional:

```json
{
  "title": "My Docs",
  "description": "Project documentation",
  "lang": "en",
  "baseUrl": "https://example.org/docs",
  "contentDir": "content",
  "assetsDir": "static",
  "outDir": "dist",
  "stylesheets": ["/style.css"],
  "plugins": ["toc", "heading-anchors", "highlight"],
  "defaultLayout": "docs",
  "minify": false,
  "cache": true,
  "dataSources": [
    { "type": "json", "path": "data.json", "prefix": "api" }
  ]
}
```

## Frontmatter Formats

**YAML:**
```markdown
---
title: Getting Started
order: 1
tags: [trypillia, guide]
draft: false
---
# Page content
```

**TOML:**
```markdown
+++
title = "Getting Started"
order = 1
tags = ["trypillia", "guide"]
+++
# Page content
```

**JSON:**
```markdown
{
  "title": "Getting Started",
  "order": 1,
  "tags": ["trypillia", "guide"]
}
# Page content
```

## Layouts & Components

Pages pick their layout from Frontmatter (`layout: docs | page | blog`) or fall back to `defaultLayout` in `trypssg.json`:

- `docs` — header, nested sidebar navigation, breadcrumbs, tags, table of contents, article, and prev/next pager;
- `page` — clean standalone page without sidebar or pagination;
- `blog` — article layout with `date`, `author`, tags, table of contents, and pager.

Custom layouts and reusable partials can be built by subclassing `abstract class Component` and registering them with `LayoutRegistry`:

```try
class LandingLayout < Component {
    let title;
    fn init(title) { this.title = title; }
    fn build() {
        return H::main([], [H::h1([], [H::text(this.title)])]);
    }
}
```

## Deploying to GitHub Pages

1. Set `baseUrl` in `trypssg.json` (for project sites, include the repository path, e.g. `"https://username.github.io/my-site"`).
2. Enable **Settings → Pages → Source: GitHub Actions** in your site repository.
3. Add `.github/workflows/pages.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: trypillia/setup-trypillia@v2
        with:
          version: 'latest'

      - name: Fetch TrypSSG
        run: git clone --depth 1 https://github.com/trypillia/trypssg.git /tmp/trypssg

      - name: Build site
        run: trypillia /tmp/trypssg/main.try build .

      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

TrypSSG automatically emits `.nojekyll` and `404.html` into `dist/`.

## Testing

Run the full unit and integration test suite with `trypillia-test`:

```bash
trypillia-test tests/
```

With LCOV coverage output:

```bash
trypillia-test --coverage --coverage-dir src/ tests/
```

## Project Structure

```
trypssg/
+-- main.try            # CLI entry point (init, build, serve, dev)
+-- tryp.json           # Trypillia package manifest
+-- src/
|   +-- content/        # Frontmatter, DataSource (Markdown, JSON/API)
|   +-- core/           # Config, Router, BuildCache
|   +-- html/           # Html (AST tree, escaping), H (tag helpers), Component
|   +-- markdown/       # Block and inline Markdown AST parsers
|   +-- optimize/       # Minifier (HTML, CSS)
|   +-- plugin/         # Hooks, Transformer, Toc, HeadingAnchors, SyntaxHighlighter
|   +-- site/           # Build, DevServer, DocLayout, Layouts, LayoutRegistry, Navigation, Collections, Seo, Initializer
|   \-- util/           # Fs, Shell, Slug
\-- tests/              # Unit and integration test suites mirroring src/
```

## Contributing

Contributions are welcome and appreciated! Here's how you can contribute:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing coding style.

## License

This project is licensed under the CSSM Unlimited License v2.0 (CSSM-ULv2). See the [LICENSE](LICENSE) file for details.
