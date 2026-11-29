---
title: 'REST API, Part 2: Validation and Errors'
description: 'Validate at the edge, pick status codes clients can branch on, and return error bodies a person can read and a program can parse.'
pubDate: 'May 24 2025'
tags: ['REST-API', 'Error-Handling', 'HTTP']
category: 'Backend'
---

[Part 1](/post/rest-api-resources/) named the resources. This part is about requests that go wrong, which in practice is most of the work.

## Validate at the edge

Check the request once, where it enters the system, and pass typed data inward. With a schema library the check and the type come from one definition:

```ts title="src/posts/schema.ts"
import { z } from 'zod';

export const CreatePost = z.object({
  title: z.string().trim().min(1).max(120),
  body: z.string().min(1),
  tagIds: z.array(z.number().int().positive()).max(3).default([]),
});

export type CreatePost = z.infer<typeof CreatePost>;
```

```ts title="src/posts/routes.ts" {3-6}
app.post('/posts', async (req, res) => {
  const parsed = CreatePost.safeParse(req.body);
  if (!parsed.success) {
    return res.status(422).json(validationProblem(parsed.error));
  }
  const post = await posts.create(parsed.data);
  res.status(201).location(`/posts/${post.id}`).json(post);
});
```

Code behind the route never sees unvalidated input.

## Status codes clients can branch on

Clients branch on the status code before they read the body, so pick the code by what the client should do next:

| Code | Meaning | What the client does |
| --- | --- | --- |
| `400` | The request cannot be parsed | Fix the code that sent it |
| `401` | Not signed in | Sign in, then retry |
| `403` | Signed in, not allowed | Show a message; retrying will not help |
| `404` | No such resource | Remove the link or show "not found" |
| `409` | Conflicts with the current state | Reload, then decide |
| `422` | Parsed, but the values are invalid | Show the field errors to the user |
| `429` | Too many requests | Wait for `Retry-After`, then retry |

Reserve `500` for bugs. If a client can cause it on purpose, it is a `4xx`.

## Error bodies

Use one error shape across the API. [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem details is a good default, and clients may already know how to read it:

```json title="422 Unprocessable Content"
{
  "type": "https://api.example.com/problems/validation",
  "title": "The request has invalid fields.",
  "status": 422,
  "errors": [
    { "field": "title", "message": "Must be 120 characters or fewer." },
    { "field": "tagIds", "message": "At most 3 tags." }
  ]
}
```

`title` is for people, `type` is for programs. Keep messages specific enough to act on: "Must be 120 characters or fewer" rather than "Invalid title".

## Next

The API rejects bad requests consistently. [Part 3](/post/rest-api-testing/) makes sure it keeps doing so.
