# Chapter

**English** | [繁體中文](./README.zh-TW.md)

A three-column Astro theme for developers who write long-form technical posts and series, with first-class CJK typography.

![Chapter on desktop and phone: an article with numbered chapters and a chapter list with reading progress, in light and Tokyo Night dark mode](./.github/assets/preview.webp)

## Why Chapter

A technical post works more like a short book than a status update. Readers skim the outline, jump to the part they need and come back later for one detail. Chapter is designed around that:

- **Headings are the outline.** Every `##` heading becomes a numbered chapter, and the same numbers appear in a table of contents that follows you down the page.
- **Everything stays within reach.** Categories and tags on the left, the post in the middle, chapters on the right, like a documentation site.
- **Quiet by default.** Neutral greys and one accent colour in light mode, Tokyo Night in dark mode, and code blocks that match both.
- **Chinese and Japanese read well too.** Line height, font fallbacks, reading time and URLs are tuned for CJK text, not just English.

## Design

Chapter started as the design of my personal blog, [andywangtw.dev](https://andywangtw.dev), and was extracted into a theme so anyone can use it.

**Layout**

- Three columns from 1440px: author, categories and tags on the left (280px); the content in the middle; the chapter list on posts, or random posts, archive and RSS on list pages, on the right (320px). Below 1440px, list pages move the right column under the content, while posts hide the left column so the chapter list stays beside the text. Below 1024px the left column turns into a menu and a scrolling category bar, and the chapter list into a bar under the header.
- The side columns sit flush against the screen edges and are separated from the content by hairlines, not cards.
- Article text is capped at 720px (880px on screens from 1920px) for a comfortable line length in both English and CJK.
- Post lists switch between one, two and three columns based on the width of the content column, using container queries rather than screen size.

**Style**

- **Light mode**: Apple-like neutral greys (`#1d1d1f` text on white and `#f5f5f7`) with one blue accent (`#0066cc`).
- **Dark mode**: the Tokyo Night palette (`#1a1b26` background, `#c0caf5` text, `#7aa2f7` accent), the same palette as the code blocks, so code and prose feel like one page.
- **Typography first**: large, tightly set headings; chapter numbers (`01`, `02`) are the main ornament; hairlines instead of cards and shadows. Body text uses a loose 1.9 line height that suits CJK.
- **Glass only for navigation**: the sticky header and mobile bars are translucent; content surfaces are solid.

All of this is expressed as design tokens in `src/styles/tokens/`, so it can be changed in one place (see [Customizing the design](#customizing-the-design)).

## Features

- Numbered chapters with a sticky table of contents, current-chapter highlight, reading progress and a `3 / 6` counter
- Series: group posts by tag; each post lists every part of its series, and so does the newest post on the home page
- Three-column layout that becomes two columns and then one on smaller screens
- CJK typography: self-hosted Noto Sans TC split by Unicode range, CJK-aware reading time, CJK tags and categories in URLs
- Code blocks by [Expressive Code](https://expressive-code.com/): github-light and Tokyo Night themes, file titles, terminal frames, line numbers, highlighted lines, diffs and collapsible sections
- Math rendered to SVG at build time with MathJax
- Archive page with a yearly topic chart and a timeline
- Search with <kbd>⌘</kbd>/<kbd>Ctrl</kbd> + <kbd>K</kbd>
- Light and dark mode, page transitions with [swup](https://swup.js.org/)
- Drafts, RSS, sitemap, Open Graph and JSON-LD for articles
- Every interface string in one file, ready to translate
- No requests to third-party font or analytics services

| Home | Archive | Dark mode |
| --- | --- | --- |
| ![Home page](./.github/assets/home.webp) | ![Archive page](./.github/assets/archive.webp) | ![A post in dark mode](./.github/assets/post-dark.webp) |

## Quick start

You need [Node.js](https://nodejs.org/) 22.23.4 or later.

```sh
# pnpm (recommended)
pnpm create astro@latest --template AndyWang505/astro-theme-chapter

# npm
npm create astro@latest -- --template AndyWang505/astro-theme-chapter
```

Or press **Use this template** on GitHub to create a repository from it.

Then start the dev server:

```sh
cd my-blog
pnpm install
pnpm dev
```

The theme uses pnpm 12 (set in `packageManager`). If you have Corepack, run `corepack enable` once and the right version is used automatically.

## Make it yours

Everything you are expected to change lives in `src/config/` and `src/content/`:

| File | What it controls |
| --- | --- |
| `src/config/site.ts` | Site title, URL, time zone, author block and links, footer, categories, tags and series |
| `src/config/banner.ts` | Home page banner images and credits (a pattern is drawn when empty) |
| `src/config/ui.ts` | Every interface string, the page language and the date format |
| `src/config/pagination.ts` | Posts per page |
| `src/content/blog/` | Your posts |
| `src/content/about.md` | The text of the about page |
| `public/` | Avatar, favicon and the default social image |

Set `url` in `site.ts` to your domain before you deploy: the sitemap, RSS feed, canonical links and `robots.txt` are built from it.

The demo posts double as documentation. [Configuring Chapter](./src/content/blog/configuring-chapter.md) walks through every setting, [Writing Long-Form Posts with Chapters](./src/content/blog/writing-long-form-posts.md) explains chapters, series and drafts, and the others cover [images](./src/content/blog/images-and-covers.md), [colours and fonts](./src/content/blog/customizing-the-design.md) and [deployment](./src/content/blog/deploying.md). Delete them when you are ready.

## Writing posts

Posts are Markdown files in `src/content/blog/`. The file name becomes the URL: `hello-world.md` is served at `/post/hello-world/`.

```md
---
title: 'Hello, world'
description: 'Shown in lists, search and link previews.'
pubDate: 'December 1 2026'
heroImage: '/covers/hello.webp'
tags: ['Writing']
category: 'Notes'
---

## First chapter
```

| Field | Required | Notes |
| --- | --- | --- |
| `title` | Yes | |
| `description` | Yes | |
| `pubDate` | Yes | Any format `Date` can parse |
| `updatedDate` | No | Shown next to the date when it differs |
| `heroImage` | No | Path under `public/` |
| `category` | Yes | One of the categories in `ARCHIVE_THEMES` |
| `tags` | Yes | One to three tags from `ALLOWED_TAGS` |
| `isDraft` | No | `true` shows the post in `pnpm dev` only |

- **Chapters**: `##` headings are numbered chapters; `###` headings are listed under them.
- **Series**: add a tag to `SITE_SERIES` in `site.ts` and give each post in the series that tag.
- **Categories and tags** must be listed in `site.ts`. `pnpm test` fails on unknown ones, so a typo cannot create a one-off tag.

## Commands

| Command | Action |
| --- | --- |
| `pnpm dev` | Start the dev server at `localhost:4321` |
| `pnpm build` | Type-check and build the site to `dist/` |
| `pnpm preview` | Serve the built site locally |
| `pnpm test` | Run the tests (post taxonomy, design tokens, styling rules) |

## Deploy

`pnpm build` produces a static site in `dist/`. Any static host works. On Vercel, Netlify or Cloudflare Pages, connect the repository and use:

- Build command: `pnpm build`
- Output directory: `dist`
- Node.js version: 22.23.4 or later

## Customizing the design

Colours, spacing, type sizes and radii are CSS variables in `src/styles/tokens/`, in three layers: raw palette, semantic tokens (light and dark) and component sizes. Change the accent colour or a dark-mode colour in one place and every component follows. Components only use semantic tokens; tests check that the layers stay consistent.

## Updating the theme

Your blog is a copy of the theme, so updates are not applied automatically. To pull in a new version:

```sh
git remote add theme https://github.com/AndyWang505/astro-theme-chapter.git
git fetch theme
git merge theme/main --allow-unrelated-histories
```

Expect conflicts in `src/config/` and `src/content/`, where your changes live. Release notes are on the [releases page](https://github.com/AndyWang505/astro-theme-chapter/releases).

## Credits

Built with [Astro](https://astro.build/), [Tailwind CSS](https://tailwindcss.com/), [Expressive Code](https://expressive-code.com/), [swup](https://swup.js.org/), [MathJax](https://www.mathjax.org/) and [PhotoSwipe](https://photoswipe.com/). Fonts: [Noto Sans TC](https://fonts.google.com/noto/specimen/Noto+Sans+TC) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/), both under the SIL Open Font License, served through [Fontsource](https://fontsource.org/).

## License

[MIT](./LICENSE)
