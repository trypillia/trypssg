# TrypSSG

A static site generator (SSG) written entirely in the **Trypillia** programming language.

## Features

- **Content & Metadata:** Markdown (headings, GFM tables, lists, fenced code blocks, blockquotes, inline formatting) and Frontmatter in **YAML** (`---`), **TOML** (`+++`), and **JSON** (`{ ... }`) formats.
- **File-based Routing:** Clean URLs (`content/guide/start.md` → `dist/guide/start/index.html`) with support for `slug`, `order`, and `draft`.
- **HTML Object Tree & Components:** Declarative HTML generation built on Trypillia OOP (`Element`, `Text`, `H`) with automatic HTML escaping.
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

## Project Structure

```
trypssg/
+-- src/
|   +-- content/                             # Content loading and metadata parsing
|   |   +-- DataSource.try                   # Abstract DataSource, MarkdownFileSource, and JsonDataSource
|   |   \-- Frontmatter.try                  # YAML, TOML, and JSON frontmatter parser
|   +-- core/                                # Core configuration, routing, and caching
|   |   +-- BuildCache.try                   # SHA-1 content-addressed incremental build cache
|   |   +-- Config.try                       # Site configuration loader (trypssg.json)
|   |   \-- Router.try                       # Clean URL and output path routing
|   +-- html/                                # Declarative HTML object tree
|   |   +-- H.try                            # Short tag helper constructors (div, nav, ul, ...)
|   |   \-- Html.try                         # Element, Text, Raw, and HTML escaping
|   +-- markdown/                            # Markdown conversion pipeline
|   |   +-- InlineMarkdown.try               # Inline formatting (links, code spans, emphasis)
|   |   \-- Markdown.try                     # Block-level Markdown parser and heading extractor
|   +-- optimize/                            # Output optimization
|   |   \-- Minifier.try                     # HTML and CSS minifier preserving code/pre blocks
|   +-- plugin/                              # Extensibility and content transformers
|   |   +-- HeadingAnchors.try               # Adds self-linking anchors to headings
|   |   +-- Hooks.try                        # Build lifecycle hook registry and Plugin interface
|   |   +-- SyntaxHighlighter.try            # Built-in syntax highlighter (Trypillia, JS, JSON, Bash)
|   |   +-- TocTransformer.try               # Table of contents generator
|   |   \-- Transformer.try                  # Transformer interface and execution chain
|   +-- site/                                # Site generation, layout, and dev server
|   |   +-- Build.try                        # Main build pipeline and atomic dist/ publishing
|   |   +-- Collections.try                  # Tag and category grouping and archive builders
|   |   +-- DevServer.try                    # Native Trypillia HTTP server with live reload
|   |   +-- DocLayout.try                    # Default documentation layout and 404 page
|   |   +-- Initializer.try                  # Project scaffolding (init command)
|   |   +-- Navigation.try                   # Sidebar flattening, breadcrumbs, and prev/next pager
|   |   \-- Seo.try                          # sitemap.xml, robots.txt, and rss.xml generators
|   \-- util/                                # Low-level utilities
|       +-- Fs.try                           # Filesystem helpers
|       +-- Shell.try                        # Safe POSIX shell argument quoting
|       \-- Slug.try                         # URL-safe ASCII slug generator with transliteration
+-- main.try                                 # CLI entry point (init, build, serve, dev)
+-- README.md
\-- tryp.json                                # Trypillia package manifest
```
