---
title: Authoring pages
order: 2
---
# Authoring pages

Create a Markdown file under `content/`. For example, `content/guide/classes.md` becomes `dist/guide/classes/index.html`. An `index.md` file becomes the index of its directory.

## Page metadata

Place a metadata block before the first heading:

```yaml
---
title: Classes
slug: classes
order: 3
draft: false
---
```

The sidebar uses the page title and groups pages by source directory. Use a smaller order to place a page earlier. Mark a page as a draft to omit it from the build.

## Assets and output

Put files such as images or stylesheets under `static/`. The build copies them into `dist/` at the same relative paths. Rebuild after editing content or assets.
