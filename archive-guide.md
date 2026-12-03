---
layout: default
title: "Adding an Archive Page"
permalink: /archive-guide/
---

This guide uses the repository's existing `_templates/page-template.html` starter to create an archive page with the site's shared styles, header, and footer.

## 1. Copy the page template

Copy `_templates/page-template.html` to a new `.html` file in the repository root, for example `research-archive.html`. The template is kept under `_templates`, so Jekyll does not publish it directly.

Keep `layout: default` in its front matter, and change `title` and `permalink` to match the new page. This layout loads `assets/css/site.css` and includes the shared header and footer; do not copy their markup into the page.

## 2. Replace the sample content with the archive

Replace the template's placeholder `<article>` with the existing archive include:

```liquid
{% raw %}{% include archive.html %}{% endraw %}
```

The partial iterates over `site.posts` and renders their dates and links. Add page-specific material after the include if needed.

## 3. Add page-specific styles and math

Prefer the existing content classes, such as `blog-page` and `blog-article`. If the page needs new styling, add its selectors to `assets/css/site.css` rather than duplicating header/footer or inline styles.

If the page contains formulas, add `mathjax: true` to the front matter so the shared layout loads MathJax. Use `$...$` for inline formulas and `$$...$$` on separate lines for display formulas.

## 4. Link and build

Link to the new page from Markdown with Jekyll's `relative_url` filter:

```liquid
{% raw %}[Archive]({{ '/archive/' | relative_url }}){% endraw %}
```

Build the site with `bundle exec jekyll build`, then check the corresponding page under `_site/` and confirm it has the shared chrome and styles.