# Rust Axum Tokio Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-stuccodukehunt%2Frust-axum-tokio-skills-0A66C2?logo=github)](https://skills.sh/stuccodukehunt/rust-axum-tokio-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/stuccodukehunt/rust-axum-tokio-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/stuccodukehunt/rust-axum-tokio-skills)

Production-ready AI coding agent skills for **Rust Axum Tokio Skills** (`axum`, `cpp`, `golang`, `grpc`, `java`, `kotlin`, `nodejs`, `openapi`, `python`, `rest-api`, `rust`, `rust-kit`, `sql`, `sqlx`, `tokio`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add stuccodukehunt/rust-axum-tokio-skills@axum -y
node .agents/skills/axum/scripts/check-axum.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add stuccodukehunt/rust-axum-tokio-skills -y
node .agents/skills/axum/scripts/check-axum.mjs --json
```

## Included Skills (15)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`axum`](./skills/axum/SKILL.md)** | Rust Web Frameworks | [`check-axum.mjs`](./skills/axum/scripts/check-axum.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@axum -y` | Production Rust Axum 0.8 HTTP service engineering covering `Arc<AppState>` extractors, `tower::ServiceBuilder` body... |
| 2 | **[`cpp`](./skills/cpp/SKILL.md)** | High-Performance Systems Languages | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@cpp -y` | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning ... |
| 3 | **[`golang`](./skills/golang/SKILL.md)** | Systems & Concurrent Backend Languages | [`check-golang.mjs`](./skills/golang/scripts/check-golang.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@golang -y` | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadlin... |
| 4 | **[`grpc`](./skills/grpc/SKILL.md)** | Systems & Concurrent Backend Languages | [`check-grpc.mjs`](./skills/grpc/scripts/check-grpc.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@grpc -y` | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadlin... |
| 5 | **[`java`](./skills/java/SKILL.md)** | JVM Backend Languages | [`check-java.mjs`](./skills/java/scripts/check-java.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@java -y` | Production Java 21 LTS backend engineering covering virtual-thread fanout with semaphore backpressure, ReentrantLoc... |
| 6 | **[`kotlin`](./skills/kotlin/SKILL.md)** | Multiplatform & JVM Languages | [`check-kotlin.mjs`](./skills/kotlin/scripts/check-kotlin.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@kotlin -y` | Production Kotlin 2 engineering covering structured concurrency, cooperative cancellation preservation, sealed type... |
| 7 | **[`nodejs`](./skills/nodejs/SKILL.md)** | JavaScript & TypeScript Server Runtimes | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@nodejs -y` | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLoca... |
| 8 | **[`openapi`](./skills/openapi/SKILL.md)** | API Specifications & Contracts | [`check-openapi.mjs`](./skills/openapi/scripts/check-openapi.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@openapi -y` | Contract-first OpenAPI 3.1.0 API specification engineering with JSON Schema 2020-12 typing, RFC 9457 Problem Detail... |
| 9 | **[`python`](./skills/python/SKILL.md)** | Python Backend Engineering | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@python -y` | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout`... |
| 10 | **[`rest-api`](./skills/rest-api/SKILL.md)** | HTTP API Architecture | [`check-rest-api.mjs`](./skills/rest-api/scripts/check-rest-api.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@rest-api -y` | Production HTTP REST API architecture covering opaque cursor pagination, optimistic concurrency via `ETag`/`If-Matc... |
| 11 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@rust -y` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 12 | **[`rust-kit`](./skills/rust-kit/SKILL.md)** | Systems & Async Rust | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@rust-kit -y` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 13 | **[`sql`](./skills/sql/SKILL.md)** | ORMs And Relational Databases | [`check-sql.mjs`](./skills/sql/scripts/check-sql.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@sql -y` | Production relational SQL engineering covering keyset seek pagination, concurrent transactional outbox claiming wit... |
| 14 | **[`sqlx`](./skills/sqlx/SKILL.md)** | Systems & Async Rust | [`check-sqlx.mjs`](./skills/sqlx/scripts/check-sqlx.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@sqlx -y` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 15 | **[`tokio`](./skills/tokio/SKILL.md)** | Rust Backend | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@tokio -y` | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency ba... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/axum/scripts/check-axum.mjs --json
node skills/axum/scripts/check-axum.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
