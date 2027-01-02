# Rs Axum Patterns

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-stuccodukehunt%2Frs-axum-patterns-0A66C2?logo=github)](https://skills.sh/stuccodukehunt/rs-axum-patterns)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/stuccodukehunt/rs-axum-patterns)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/stuccodukehunt/rs-axum-patterns)

Production-ready AI coding agent skills for **Rs Axum Patterns** (`axum`, `rust`, `tokio`, `rust-kit`, `sql`, `rest-api`, `java`, `python`, `openapi`, `nodejs`, `golang`, `cpp`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add stuccodukehunt/rs-axum-patterns@axum
```

Or install the complete repository pack:

```bash
npx skills add stuccodukehunt/rs-axum-patterns
npx skills add stuccodukehunt/rs-axum-patterns --skill axum --skill rust
```

## Included Skills (12)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`axum`](./skills/axum/SKILL.md)** | Rust Web Frameworks | [`check-axum.mjs`](./skills/axum/scripts/check-axum.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@axum` | Production Rust Axum 0.8 HTTP service engineering covering `Arc<AppState>` extractors, `tower::ServiceBuilder` body... |
| 2 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@rust` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 3 | **[`tokio`](./skills/tokio/SKILL.md)** | Rust Backend | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@tokio` | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency ba... |
| 4 | **[`rust-kit`](./skills/rust-kit/SKILL.md)** | Systems & Async Rust | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@rust-kit` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 5 | **[`sql`](./skills/sql/SKILL.md)** | ORMs And Relational Databases | [`check-sql.mjs`](./skills/sql/scripts/check-sql.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@sql` | Production relational SQL engineering covering keyset seek pagination, concurrent transactional outbox claiming wit... |
| 6 | **[`rest-api`](./skills/rest-api/SKILL.md)** | HTTP API Architecture | [`check-rest-api.mjs`](./skills/rest-api/scripts/check-rest-api.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@rest-api` | Production HTTP REST API architecture covering opaque cursor pagination, optimistic concurrency via `ETag`/`If-Matc... |
| 7 | **[`java`](./skills/java/SKILL.md)** | JVM Backend Languages | [`check-java.mjs`](./skills/java/scripts/check-java.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@java` | Production Java 21 LTS backend engineering covering virtual-thread fanout with semaphore backpressure, ReentrantLoc... |
| 8 | **[`python`](./skills/python/SKILL.md)** | Python Backend Engineering | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@python` | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout`... |
| 9 | **[`openapi`](./skills/openapi/SKILL.md)** | API Specifications & Contracts | [`check-openapi.mjs`](./skills/openapi/scripts/check-openapi.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@openapi` | Contract-first OpenAPI 3.1.0 API specification engineering with JSON Schema 2020-12 typing, RFC 9457 Problem Detail... |
| 10 | **[`nodejs`](./skills/nodejs/SKILL.md)** | JavaScript & TypeScript Server Runtimes | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@nodejs` | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLoca... |
| 11 | **[`golang`](./skills/golang/SKILL.md)** | Systems & Concurrent Backend Languages | [`check-golang.mjs`](./skills/golang/scripts/check-golang.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@golang` | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadlin... |
| 12 | **[`cpp`](./skills/cpp/SKILL.md)** | High-Performance Systems Languages | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx skills add stuccodukehunt/rs-axum-patterns@cpp` | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning ... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/axum/scripts/check-axum.mjs --json
node skills/axum/scripts/check-axum.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
