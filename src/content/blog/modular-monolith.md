---
title: 'Drawing Boundaries in a Modular Monolith'
description: 'Most of the benefits people want from microservices come from boundaries, not from the network. Here is how to draw them inside one deployable.'
pubDate: 'February 16 2025'
updatedDate: 'April 2 2025'
tags: ['Modularity', 'SQL']
category: 'Architecture'
---

Teams reach for microservices to get independent modules: code that one team can change without breaking another. The network does not give you that; boundaries do. You can draw boundaries inside a single deployable and keep one build, one database connection pool and in-process calls.

## What a module is

A module is a folder with a public face and a private inside:

```
src/modules/
  billing/
    index.ts        # the only file other modules may import
    invoices.ts
    tax.ts
  catalog/
    index.ts
    products.ts
```

`index.ts` exports functions and types. Everything else is private, even though the language would let another module import it.

## Enforcing the boundary

A rule nobody checks is a suggestion. Lint for it:

```js title="eslint.config.js"
export default [
  {
    rules: {
      'no-restricted-imports': ['error', {
        patterns: [{
          group: ['**/modules/*/*', '!**/modules/*/index'],
          message: 'Import other modules through their index.ts.',
        }],
      }],
    },
  },
];
```

Now `import { calculateTax } from '../billing/tax'` fails in CI, and the author has to ask whether `calculateTax` belongs in billing's public API.

## Data belongs to one module

Shared tables are where boundaries quietly dissolve. Give each table one owning module. Others read through that module's functions, never with their own SQL. You can still use one database; use a schema per module to make ownership visible:

```sql
CREATE SCHEMA billing;
CREATE SCHEMA catalog;

CREATE TABLE billing.invoices (id bigint PRIMARY KEY, product_id bigint NOT NULL);
-- no foreign key into catalog: billing stores the ID and asks catalog for details
```

## Where the lines go

Draw boundaries around parts of the business that change for different reasons, not around technical layers. "Billing" and "catalog" change for different reasons; "controllers" and "repositories" change together every time.

A useful test: describe a typical feature request. If it touches four modules, the lines are in the wrong place.

## Update: extracting a service later

*Added April 2025.* We have since moved one module, search, into its own service because it needed a different scaling profile. Because callers already used `search/index.ts`, the change was replacing function bodies with HTTP calls behind the same signatures. That is the payoff: a module boundary is a service boundary you have not deployed yet.
