# Conflict-Safe REST API

![CI](https://github.com/Hauckjf/conflict-safe-rest-api/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/github/license/Hauckjf/conflict-safe-rest-api?color=blue) ![Last commit](https://img.shields.io/github/last-commit/Hauckjf/conflict-safe-rest-api)

> Production-grade CRUD reference: ETag optimistic locking, keyset pagination, and Redis cache-aside — all in one runnable repo.

A Fastify + TypeScript REST API demonstrating ETag-based optimistic locking to prevent lost updates, cursor-based pagination with stable sort, JWT with refresh-token rotation, Zod request validation pipelines, and Redis cache-aside. Fastify is chosen over Express for its native JSON schema serialization (via fast-json-stringify) and measurably lowe

## Table of contents

- [About](#about)
- [Tech](#tech)
- [Installation](#installation)
- [Usage](#usage)
- [Architecture](#architecture)
- [Contributing](#contributing)
- [License](#license)

## About

A Fastify + TypeScript REST API demonstrating ETag-based optimistic locking to prevent lost updates, cursor-based pagination with stable sort, JWT with refresh-token rotation, Zod request validation pipelines, and Redis cache-aside. Fastify is chosen over Express for its native JSON schema serialization (via fast-json-stringify) and measurably lowe

**What this demonstrates**

- ETag-based optimistic locking with If-Match header enforcement
- Cursor pagination using keyset encoding to avoid offset drift
- JWT refresh-token rotation with reuse-detection and family invalidation
- Zod schema pipelines for coercion, refinement, and error serialization
- Redis cache-aside with per-route TTL and explicit invalidation on mutation

## Tech

TypeScript · Node.js · Fastify · PostgreSQL · Redis · Zod · Vitest

## Installation

```bash
git clone https://github.com/Hauckjf/conflict-safe-rest-api.git
cd conflict-safe-rest-api
# install dependencies
```

## Usage

_Examples coming with the first feature release._

## Architecture

_High-level diagram and decision records in `docs/`._

## Definition of done

- Concurrent PUT on the same record with stale ETag returns 412 Precondition Failed — proven by Vitest integration test using real PostgreSQL via Testcontainers
- Cursor pagination returns stable results under concurrent inserts (no row skipped, no row duplicated) — verified by deterministic Vitest test inserting rows mid-page
- Refresh token reuse after rotation returns 401 and invalidates the entire token family — proven by Vitest integration test
- GET endpoints return 304 Not Modified on repeated requests while Redis entry is warm — verified by asserting response status and Redis hit counter in integration tests
- All routes covered by integration tests using real PostgreSQL + Redis via Testcontainers, with 90% line coverage on src/ enforced via coverageThreshold in vitest.config.ts
- tsc --strict exits 0 and ESLint reports zero warnings or errors — enforced as a required CI step that blocks merge on failure

## Contributing

See [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

<sub>Part of [@Hauckjf](https://github.com/Hauckjf)'s portfolio.</sub>

<sub>Built with [Claude Code](https://claude.com/claude-code) — reviewed, tested, and maintained by [@Hauckjf](https://github.com/Hauckjf).</sub>
