---
title: 'Writing a Series'
description: 'Group related posts into a series so readers can follow them in order.'
pubDate: 'November 2 2026'
tags: ['Getting-Started', 'Writing']
category: 'Tooling'
---

A series is a set of posts that share a tag listed in `SITE_SERIES`. The home page and each post in the series show where the reader is: "Series · Part N".

## Mark a tag as a series

```ts title="src/config/site.ts"
export const SITE_SERIES: readonly string[] = ['Getting-Started'];
```

## Tag the posts

Give every post in the series that tag. Posts are ordered by publish date.

## Keep chapters short

Each `##` heading is a chapter. Short chapters make the table of contents easier to scan and the reading progress more useful.
