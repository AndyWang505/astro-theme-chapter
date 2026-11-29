---
title: 'REST API, Part 3: Testing the Contract'
description: 'Test the API the way clients use it: over HTTP, against a real database, with tests that describe the contract rather than the implementation.'
pubDate: 'June 7 2025'
tags: ['REST-API', 'Testing', 'Node.js']
category: 'Backend'
---

[Part 1](/post/rest-api-resources/) modeled the resources and [part 2](/post/rest-api-errors/) defined the errors. Together they are a contract with every client. This part tests that contract.

## Test over HTTP

Unit tests of handlers miss the parts clients depend on most: routing, status codes, headers, serialization. Start the app in the test and send real requests:

```ts title="test/posts.test.ts"
import { afterAll, beforeAll, describe, expect, it } from 'vitest';
import { createApp } from '../src/app';

let base: string;
let close: () => Promise<void>;

beforeAll(async () => {
  ({ url: base, close } = await createApp().listen(0)); // random free port
});
afterAll(() => close());

describe('POST /posts', () => {
  it('creates a post and points to it', async () => {
    const res = await fetch(`${base}/posts`, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ title: 'Hello', body: 'World' }),
    });
    expect(res.status).toBe(201);
    expect(res.headers.get('location')).toMatch(/^\/posts\/\d+$/);
  });
});
```

## Use a real database

Mocked repositories agree with whatever the test expects. A real database disagrees when your SQL is wrong, which is the point. Run one in a container and reset it between tests:

```sql
TRUNCATE posts, comments, post_tags RESTART IDENTITY CASCADE;
```

Truncating is fast enough to do before every test file. Wrapping each test in a transaction that rolls back is faster still, if your framework lets the app share the test's connection.

## Test the errors too

The error contract from part 2 deserves the same coverage as the happy path. A table of cases keeps those tests short:

```ts
it.each([
  [{ title: '' }, 'title'],
  [{ title: 'x'.repeat(121) }, 'title'],
  [{ title: 'Hi', body: 'x', tagIds: [1, 2, 3, 4] }, 'tagIds'],
])('rejects %o with a field error on %s', async (input, field) => {
  const res = await post('/posts', input);
  expect(res.status).toBe(422);
  const problem = await res.json();
  expect(problem.errors.map((e: { field: string }) => e.field)).toContain(field);
});
```

## What to leave out

Do not assert on things clients must not depend on: the order of keys in JSON, the exact wording of messages, internal IDs in error bodies. Tests that pin those down break on harmless changes, and people learn to update them without reading them.

## Wrapping up

The series built an API in three steps: name the nouns, make failures predictable, and test the result the way a client would see it. None of it is specific to one framework, which is the point: a contract outlives its implementation.
