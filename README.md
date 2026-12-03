# TrypSSG

Генератор статичних сайтів (SSG), повністю написаний мовою програмування **Trypillia**.

## Можливості

- **Контент і метадані:** Markdown (заголовки, таблиці GFM, списки, блоки коду, цитати, інлайн-форматування) та Frontmatter у форматах **YAML** (`---`), **TOML** (`+++`) і **JSON** (`{ ... }`).
- **Файлова маршрутизація:** чисті URL (`content/guide/start.md` → `dist/guide/start/index.html`), підтримка `slug`, `order` і `draft`.
- **HTML-дерево та компоненти:** декларативна побудова HTML на базі ООП Trypillia (`Element`, `Text`, `H`) з автоматичним екрануванням.
- **Навігація та колекції:** дерево сайдбару, хлібні крихти, переходи «Попередня / Наступна», групування за `tags` і `category`, автоматичні сторінки тегів (`dist/tags/<slug>/index.html`).
- **Плагіни та трансформери:**
  - `toc` — генерація змісту сторінки з заголовків;
  - `heading-anchors` — автоматичні якірні посилання на заголовки;
  - `highlight` — вбудована підсвітка синтаксису (зокрема для Trypillia, JS, JSON, Bash);
  - хуки життєвого циклу (`onBeforeBuild`, `onPageParsed`, `onAfterRender`, `onBuildComplete`) через `Hooks` і `interface Plugin`.
- **Джерела даних (`abstract class DataSource`):** локальні `.md`-файли (`MarkdownFileSource`) та зовнішні JSON-файли або HTTP(S) API (`JsonDataSource`).
- **Dev-сервер:** вбудований HTTP-сервер на нативному `Socket` з автоматичною перезбіркою при змінах і live reload.
- **Оптимізація та SEO:** інкрементальне кешування сторінок (`.trypssg-cache.json`), мініфікація HTML і CSS, детермінована атомарна збірка, автоматичні `404.html`, `robots.txt`, `sitemap.xml` та `rss.xml`.

## Швидкий старт

Створити новий сайт:

```bash
trypillia main.try init my-site
```

Зібрати сайт у `my-site/dist/`:

```bash
trypillia main.try build my-site
```

Запустити локальний dev-сервер із live reload:

```bash
trypillia main.try serve my-site --port 8000
# або
trypillia main.try dev my-site --port 8000
```

## Конфігурація (`trypssg.json`)

Усі поля необов’язкові:

```json
{
  "title": "My Docs",
  "description": "Документація проєкту",
  "lang": "uk",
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

## Формати Frontmatter

**YAML:**
```markdown
---
title: Швидкий старт
order: 1
tags: [trypillia, guide]
draft: false
---
# Контент сторінки
```

**TOML:**
```markdown
+++
title = "Швидкий старт"
order = 1
tags = ["trypillia", "guide"]
+++
# Контент сторінки
```

**JSON:**
```markdown
{
  "title": "Швидкий старт",
  "order": 1,
  "tags": ["trypillia", "guide"]
}
# Контент сторінки
```

## Структура проєкту

```text
trypssg/
├── main.try            # Точка входу CLI (init, build, serve, dev)
├── tryp.json           # Маніфест пакета Trypillia
└── src/
    ├── content/        # Frontmatter, DataSource (Markdown, JSON/API)
    ├── core/           # Config, Router, BuildCache
    ├── html/           # Html (DOM-дерево, екранування), H (хелпери тегів)
    ├── markdown/       # Блоковий та інлайн-парсери Markdown
    ├── optimize/       # Minifier (HTML, CSS)
    ├── plugin/         # Hooks, Transformer, Toc, HeadingAnchors, SyntaxHighlighter
    ├── site/           # Build, DevServer, DocLayout, Navigation, Collections, Seo, Initializer
    └── util/           # Fs, Shell, Slug
```
