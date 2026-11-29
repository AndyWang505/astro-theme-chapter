---
title: 'Getting Started with Chapter'
description: 'Install the theme, make it yours in one config file, and publish your first post.'
pubDate: 'November 1 2026'
tags: ['Getting-Started', 'Astro']
category: 'Tooling'
---

Chapter is built for long-form technical writing. This post walks through setup; every `##` heading below becomes a numbered chapter in the table of contents.

## Install

```sh
pnpm create astro@latest --template AndyWang505/astro-theme-chapter
cd my-blog
pnpm dev
```

## Configure

Everything about you lives in `src/config/site.ts`: the site title, URL, author block and social links. Leave a link empty to hide it.

```ts title="src/config/site.ts"
export const SITE_CONFIG = {
  title: 'My Blog',
  description: 'Notes on the things I build.',
  author: 'Your Name',
  url: 'https://example.com',
} as const;
```

## Write

Add Markdown files to `src/content/blog/`. Each post needs a title, description, publish date, one category and one to three tags.

## Deploy

Run `pnpm build` and upload `dist/` to any static host.
