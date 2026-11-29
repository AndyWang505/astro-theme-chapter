---
title: 'Container Queries for Component Layouts'
description: 'Media queries ask how wide the screen is. Container queries ask how much room the component has, which is usually the question you meant.'
pubDate: 'September 14 2025'
tags: ['CSS', 'Layout']
category: 'Frontend'
---

A card that sits in a wide main column and in a narrow sidebar needs two layouts. With media queries, the card can only ask about the viewport, which says nothing about where the card ended up. Container queries let it ask about its own container.

## The problem with media queries

```css
/* The card switches to a row layout on wide screens... */
@media (min-width: 900px) {
  .card { display: grid; grid-template-columns: 160px 1fr; }
}
```

On a wide screen, the copy of the card in the 300px sidebar switches to a row layout too, and the text gets squeezed into a 140px column. The usual fixes are a modifier class per placement or a second component. Both leak layout knowledge into every place the card is used.

## Declaring a container

Mark the element whose width should drive the layout:

```css
.feed,
.sidebar {
  container-type: inline-size;
}
```

`inline-size` means "measure my width". Elements inside can now query it.

## Querying it

```css {1}
@container (min-width: 480px) {
  .card {
    display: grid;
    grid-template-columns: 160px 1fr;
    gap: 1rem;
  }
}
```

The same card now lays itself out by the space it actually has: a row in the feed, stacked in the sidebar, whatever the screen size.

### Named containers

When containers nest, a query matches the nearest one. Name a container to target it explicitly:

```css
.shell-center { container: center / inline-size; }

@container center (min-width: 820px) {
  .post-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
```

This theme uses exactly this: the center column is a container named `center`, and post lists switch between one, two and three columns by its width. Open or close the side rails and the list adapts without any media query.

## Container units

Inside a container, `cqi` is 1% of the container's inline size. It is useful for type that should scale with the component:

```css
.hero-title {
  font-size: clamp(1.75rem, 6cqi, 3.75rem);
}
```

## When to still use media queries

Container queries describe components. Media queries still describe the page: the overall grid, whether a sidebar exists at all, `prefers-reduced-motion`, `prefers-color-scheme`, hover capability. A good rule is media queries for the shell and container queries for everything inside it.
