# just-func.com

Personal blog built with [Astro](https://astro.build) and Markdown.

## Stack

- **Content**: Markdown in `src/content/blog/`
- **Framework**: Astro (static output)
- **Deploy**: Cloudflare Pages

## Local development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output goes to `dist/`.

## Deploy to Cloudflare Pages

1. Connect this GitHub repo in Cloudflare dashboard.
2. Build command: `npm run build`
3. Output directory: `dist`
4. Framework preset: Astro (or None)

## Writing posts

Create a `.md` file in `src/content/blog/` with frontmatter:

```markdown
---
title: Post Title
description: Optional short summary
date: 2026-12-25
tags: [tech, math]
---

Content here. Supports Markdown and math via remark plugins if added later.
```

Tags are automatically available.
