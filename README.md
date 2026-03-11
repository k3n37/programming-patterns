# programming-patterns

Curated implementation patterns for maintainable TypeScript services and applications.

## Purpose

This repo captures reusable programming patterns that show up across the rest of the ecosystem: adapters, repositories, factories, boundary mapping, and safe error handling.

## Role in the ecosystem

- Provides implementation references for `service-template`
- Influences module design in `master-platform` and `saas-platform`
- Complements algorithmic repos with architecture-at-code-level patterns

## Status

Starter reference repo with one real pattern and clear expansion path.

## Tech stack

- TypeScript
- Node.js

## Structure

```text
programming-patterns/
├── docs/
│   └── catalog.md
├── src/
│   └── result.ts
├── .editorconfig
├── .gitignore
├── README.md
├── ROADMAP.md
└── package.json
```

## Getting started

```bash
npm install
npm run typecheck
```

## Related repositories

- `service-template`
- `master-platform`
- `saas-platform`

## Future direction

Grow slowly into a pattern catalog grounded in actual usage from the other repositories instead of collecting generic examples.
