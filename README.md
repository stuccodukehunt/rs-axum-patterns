# Async Rust, Axum & Tokio Production Service Patterns

Async Rust, Axum & Tokio Production Service Patterns — curated by Stucco Duke Hunt (@stuccodukehunt) covering axum, rust, tokio, rust-kit.

- **Repository**: `stuccodukehunt/rs-axum-patterns`
- **Skills**: 12 domain-native Agent Skills
- **Stacks**: C++20 / RAII Ownership, std::span Bounds Safety, std::stop_token & Bounded Queues (1), Go 1.23+ / net/http, context.Context, errgroup Bounded Concurrency & slog (1), Java 21 LTS / Virtual Threads, Sealed Domain Types, Records & Bounded Concurrency (1), Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain (1), OpenAPI 3.1.0 / JSON Schema 2020-12, RFC 9457 Problem Details & Strict Schemas (1), PostgreSQL SQL / Keyset Seek Pagination, FOR UPDATE SKIP LOCKED & Window Analytics (1), Python 3.12+ / Strict Typing, asyncio.TaskGroup, Protocols & Cancellation Safety (1), Rust / Axum 0.8 Router, Typed State, Tower Timeout/Limit Layers & IntoResponse Errors (1), Rust / Tokio Bounded MPSC, Semaphore Backpressure, CancellationToken & thiserror (1), Rust / Tokio Structured Concurrency (`JoinSet`, `Semaphore` & `CancellationToken`) (1), Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math (1), TypeScript / Resource Modeling, Cursor Pagination, If-Match ETags & RFC 9457 Problem JSON (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add stuccodukehunt/rs-axum-patterns
```

List available skills or install specific skills selectively:

```bash
npx skills add stuccodukehunt/rs-axum-patterns --list
npx skills add stuccodukehunt/rs-axum-patterns --skill axum
npx skills add stuccodukehunt/rs-axum-patterns --skill axum --skill rust
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`axum`](./skills/axum/SKILL.md) | Axum | Rust Web Frameworks | Rust / Axum 0.8 Router, Typed State, Tower Timeout/Limit Layers & IntoResponse Errors | [`check-axum.mjs`](./skills/axum/scripts/check-axum.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill axum` |
| 2 | [`rust`](./skills/rust/SKILL.md) | Rust | Memory-Safe Systems Backend Languages | Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill rust` |
| 3 | [`tokio`](./skills/tokio/SKILL.md) | Tokio | Rust Backend | Rust / Tokio Structured Concurrency (`JoinSet`, `Semaphore` & `CancellationToken`) | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill tokio` |
| 4 | [`rust-kit`](./skills/rust-kit/SKILL.md) | Rust Kit | Systems & Async Rust | Rust / Tokio Bounded MPSC, Semaphore Backpressure, CancellationToken & thiserror | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill rust-kit` |
| 5 | [`sql`](./skills/sql/SKILL.md) | SQL | ORMs And Relational Databases | PostgreSQL SQL / Keyset Seek Pagination, FOR UPDATE SKIP LOCKED & Window Analytics | [`check-sql.mjs`](./skills/sql/scripts/check-sql.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill sql` |
| 6 | [`rest-api`](./skills/rest-api/SKILL.md) | REST API | HTTP API Architecture | TypeScript / Resource Modeling, Cursor Pagination, If-Match ETags & RFC 9457 Problem JSON | [`check-rest-api.mjs`](./skills/rest-api/scripts/check-rest-api.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill rest-api` |
| 7 | [`java`](./skills/java/SKILL.md) | Java | JVM Backend Languages | Java 21 LTS / Virtual Threads, Sealed Domain Types, Records & Bounded Concurrency | [`check-java.mjs`](./skills/java/scripts/check-java.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill java` |
| 8 | [`python`](./skills/python/SKILL.md) | Python | Python Backend Engineering | Python 3.12+ / Strict Typing, asyncio.TaskGroup, Protocols & Cancellation Safety | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill python` |
| 9 | [`openapi`](./skills/openapi/SKILL.md) | OpenAPI | API Specifications & Contracts | OpenAPI 3.1.0 / JSON Schema 2020-12, RFC 9457 Problem Details & Strict Schemas | [`check-openapi.mjs`](./skills/openapi/scripts/check-openapi.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill openapi` |
| 10 | [`nodejs`](./skills/nodejs/SKILL.md) | Node.js | JavaScript & TypeScript Server Runtimes | Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill nodejs` |
| 11 | [`golang`](./skills/golang/SKILL.md) | Go (Golang) | Systems & Concurrent Backend Languages | Go 1.23+ / net/http, context.Context, errgroup Bounded Concurrency & slog | [`check-golang.mjs`](./skills/golang/scripts/check-golang.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill golang` |
| 12 | [`cpp`](./skills/cpp/SKILL.md) | C++ | High-Performance Systems Languages | C++20 / RAII Ownership, std::span Bounds Safety, std::stop_token & Bounded Queues | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns --skill cpp` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`axum`](./skills/axum/SKILL.md) | Production Rust Axum 0.8 HTTP service engineering covering `Arc<AppState>` extractors, `tower::ServiceBuilder` body/timeout/concurrency middleware, `IntoResponse` errors, and graceful drain. | [Architecture](./skills/axum/references/architecture-rules.md) · [Checklist](./skills/axum/references/verification-checklist.md) |
| [`rust`](./skills/rust/SKILL.md) | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, checked integer arithmetic, structured `Error` enums, and clippy lint hygiene. | [Architecture](./skills/rust/references/architecture-rules.md) · [Checklist](./skills/rust/references/verification-checklist.md) |
| [`tokio`](./skills/tokio/SKILL.md) | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency backpressure, cancellation-safe `select!`, and graceful shutdown drains. | [Architecture](./skills/tokio/references/architecture-rules.md) · [Checklist](./skills/tokio/references/verification-checklist.md) |
| [`rust-kit`](./skills/rust-kit/SKILL.md) | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurrency limits, `CancellationToken` graceful drain, and panic-free `thiserror` domains. | [Architecture](./skills/rust-kit/references/architecture-rules.md) · [Checklist](./skills/rust-kit/references/verification-checklist.md) |
| [`sql`](./skills/sql/SKILL.md) | Production relational SQL engineering covering keyset seek pagination, concurrent transactional outbox claiming with `FOR UPDATE SKIP LOCKED`, sargable predicates, `CREATE INDEX CONCURRENTLY`, and window functions. | [Architecture](./skills/sql/references/architecture-rules.md) · [Checklist](./skills/sql/references/verification-checklist.md) |
| [`rest-api`](./skills/rest-api/SKILL.md) | Production HTTP REST API architecture covering opaque cursor pagination, optimistic concurrency via `ETag`/`If-Match`, request-hashed `Idempotency-Key` guards, and RFC 9457 Problem Details. | [Architecture](./skills/rest-api/references/architecture-rules.md) · [Checklist](./skills/rest-api/references/verification-checklist.md) |
| [`java`](./skills/java/SKILL.md) | Production Java 21 LTS backend engineering covering virtual-thread fanout with semaphore backpressure, ReentrantLock pinning avoidance, sealed algebraic outcomes, and strict interrupt hygiene. | [Architecture](./skills/java/references/architecture-rules.md) · [Checklist](./skills/java/references/verification-checklist.md) |
| [`python`](./skills/python/SKILL.md) | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout` deadlines, structural `Protocol` contracts, and exception-group resilience. | [Architecture](./skills/python/references/architecture-rules.md) · [Checklist](./skills/python/references/verification-checklist.md) |
| [`openapi`](./skills/openapi/SKILL.md) | Contract-first OpenAPI 3.1.0 API specification engineering with JSON Schema 2020-12 typing, RFC 9457 Problem Details error models, idempotent write headers, and breaking-change lint gates. | [Architecture](./skills/openapi/references/architecture-rules.md) · [Checklist](./skills/openapi/references/verification-checklist.md) |
| [`nodejs`](./skills/nodejs/SKILL.md) | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLocalStorage correlation IDs, bounded body streaming, and zero-drop SIGTERM draining. | [Architecture](./skills/nodejs/references/architecture-rules.md) · [Checklist](./skills/nodejs/references/verification-checklist.md) |
| [`golang`](./skills/golang/SKILL.md) | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadline propagation, bounded `errgroup` fanout, wrapped errors, and graceful drain. | [Architecture](./skills/golang/references/architecture-rules.md) · [Checklist](./skills/golang/references/verification-checklist.md) |
| [`cpp`](./skills/cpp/SKILL.md) | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning buffer views, cooperative `std::stop_token` cancellation, and bounded queues. | [Architecture](./skills/cpp/references/architecture-rules.md) · [Checklist](./skills/cpp/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
rs-axum-patterns/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── axum/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-axum.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/axum/scripts/check-axum.mjs
node skills/axum/scripts/check-axum.mjs --json --cwd .
node skills/axum/scripts/check-axum.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Stucco Duke Hunt. See [LICENSE](./LICENSE).
