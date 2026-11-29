---
title: 'REST API, Part 1: Modeling Resources'
description: 'Start an API from the nouns, not the screens: naming resources, nesting them, and choosing what each response contains.'
pubDate: 'May 10 2025'
heroImage: '/covers/rest-api.svg'
tags: ['REST-API', 'API-Design', 'HTTP']
category: 'Backend'
---

This series builds a small blogging API and the decisions behind it. Part 1 is about resources: the nouns of the API. Part 2 covers validation and errors, and part 3 covers testing.

## Start from the nouns

It is tempting to design endpoints around screens: `/homepage-data`, `/post-page`. Screens change every redesign; the things they show do not. List the nouns instead:

- **Post**: a title, a body, a status (`draft` or `published`) and an author.
- **Author**: a name and a profile.
- **Comment**: belongs to a post, written by someone.
- **Tag**: a label shared by many posts.

Each noun becomes a collection and an item:

```http
GET    /posts          # list
POST   /posts          # create
GET    /posts/{id}     # read
PATCH  /posts/{id}     # update some fields
DELETE /posts/{id}     # delete
```

## Naming

Use plural nouns, lowercase and hyphens: `/posts`, `/reading-lists`. Keep verbs out of paths; the HTTP method is the verb. When an action does not map onto a method, model the result as a resource:

```http
# Instead of
POST /posts/42/publish

# create the thing the action produces
POST /posts/42/publications
```

Both work. The second gives you a place to store when and by whom a post was published, which you will want eventually.

## Nesting, but only one level

Nest a resource under its parent when it cannot exist without it:

```http
GET  /posts/42/comments
POST /posts/42/comments
```

Stop at one level. `/authors/7/posts/42/comments/3` repeats information the comment already knows. Once a comment exists, give it its own address: `GET /comments/3`.

## Shaping responses

Return the same shape for an item everywhere it appears, and include the IDs of related resources rather than embedding them by default:

```json title="GET /posts/42"
{
  "id": 42,
  "title": "Modeling resources",
  "status": "published",
  "publishedAt": "2025-05-10T09:00:00Z",
  "authorId": 7,
  "tagIds": [3, 11]
}
```

Lists wrap the items so you can add paging later without breaking clients:

```json title="GET /posts?limit=20"
{
  "items": [{ "id": 42, "title": "Modeling resources" }],
  "nextCursor": "eyJpZCI6NDF9"
}
```

## What is next

The resources are named and shaped. [Part 2](/post/rest-api-errors/) looks at what happens when a request is wrong: validation, status codes and error bodies that clients can act on.
