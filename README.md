# Rust Axum Tokio Skills

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-stuccodukehunt%2Frust-axum-tokio-skills-0A66C2?logo=github)](https://skills.sh/stuccodukehunt/rust-axum-tokio-skills)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/stuccodukehunt/rust-axum-tokio-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/stuccodukehunt/rust-axum-tokio-skills)

Production-ready AI coding agent skills for **Rust Axum Tokio Skills** (`rust`, `axum`, `tokio`, `rust-kit`, `sqlx`, `grpc`, `java`, `kotlin`, `golang`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add stuccodukehunt/rust-axum-tokio-skills@rust -y
node .agents/skills/rust/scripts/check-rust.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add stuccodukehunt/rust-axum-tokio-skills -y
node .agents/skills/rust/scripts/check-rust.mjs --json
```

## Included Skills (9)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@rust -y` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 2 | **[`axum`](./skills/axum/SKILL.md)** | Rust Web Frameworks | [`check-axum.mjs`](./skills/axum/scripts/check-axum.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@axum -y` | Production Rust Axum 0.8 HTTP service engineering covering `Arc<AppState>` extractors, `tower::ServiceBuilder` body... |
| 3 | **[`tokio`](./skills/tokio/SKILL.md)** | Rust Backend | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@tokio -y` | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency ba... |
| 4 | **[`rust-kit`](./skills/rust-kit/SKILL.md)** | Systems & Async Rust | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@rust-kit -y` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 5 | **[`sqlx`](./skills/sqlx/SKILL.md)** | Systems & Async Rust | [`check-sqlx.mjs`](./skills/sqlx/scripts/check-sqlx.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@sqlx -y` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 6 | **[`grpc`](./skills/grpc/SKILL.md)** | Systems & Concurrent Backend Languages | [`check-grpc.mjs`](./skills/grpc/scripts/check-grpc.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@grpc -y` | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadlin... |
| 7 | **[`java`](./skills/java/SKILL.md)** | JVM Backend Languages | [`check-java.mjs`](./skills/java/scripts/check-java.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@java -y` | Production Java 21 LTS backend engineering covering virtual-thread fanout with semaphore backpressure, ReentrantLoc... |
| 8 | **[`kotlin`](./skills/kotlin/SKILL.md)** | Multiplatform & JVM Languages | [`check-kotlin.mjs`](./skills/kotlin/scripts/check-kotlin.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@kotlin -y` | Production Kotlin 2 engineering covering structured concurrency, cooperative cancellation preservation, sealed type... |
| 9 | **[`golang`](./skills/golang/SKILL.md)** | Systems & Concurrent Backend Languages | [`check-golang.mjs`](./skills/golang/scripts/check-golang.mjs) | `npx -y skills add stuccodukehunt/rust-axum-tokio-skills@golang -y` | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadlin... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/rust/scripts/check-rust.mjs --json
node skills/rust/scripts/check-rust.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
