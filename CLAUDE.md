# grafbase-grpc-extension

Grafbase Extensions monorepo — Rust/Wasm extensions for the Grafbase Gateway that add gRPC, REST, Kafka, NATS, Postgres, Snowflake, auth, and other data source integrations without additional subgraph infrastructure.

## What This Is

Extensions allow the Grafbase federated gateway to connect directly to data sources (gRPC services, REST APIs, Kafka, Postgres, etc.) by compiling Rust code to WASM (`wasm32-wasip2`) and loading it at gateway startup. This repo is the official Grafbase extensions marketplace.

## Project Structure

```
grafbase-grpc-extension/
├── extensions/       ← Individual extension crates (grpc, rest, kafka, nats, postgres, etc.)
├── crates/           ← Shared library crates (sdk wrappers, sql-ast, etc.)
├── cli/              ← CLI tooling for extension development
├── publish-extensions/ ← Publishing automation
├── test-matrix/      ← Cross-extension test matrix
├── docker/           ← Docker configs for integration tests
├── devenv.nix        ← Nix dev environment (rustup, openssl, protobuf, cargo-nextest, taplo)
└── rust-toolchain.toml ← Rust 1.89.0, target: wasm32-wasip2
```

## Commands

```bash
# Build all extensions
cargo build --release

# Build specific extension
cargo build -p grafbase-extension-grpc --release

# Run tests (uses cargo-nextest)
cargo nextest run

# Run tests for specific crate
cargo nextest run -p grafbase-extension-grpc

# Format code
cargo fmt

# Lint
cargo clippy --all-targets

# Format TOML files
taplo fmt
```

## Available Extensions

| Extension | Purpose |
|-----------|---------|
| `grpc` | Connect GraphQL fields to gRPC service methods |
| `rest` | Connect GraphQL fields to REST API endpoints |
| `kafka` | Publish/subscribe to Kafka topics |
| `nats` | NATS messaging integration |
| `postgres` | Direct Postgres query execution |
| `snowflake` | Snowflake data warehouse queries |
| `authenticated` | Auth check via `@authenticated` directive |
| `jwt` | JWT validation and claims extraction |
| `requires-scopes` | OAuth scope enforcement |
| `oauth-protected-resource` | OAuth resource server metadata |
| `tag` | Tag-based field filtering |

## Rust Code Conventions

- Do NOT write comments that merely describe the code. Only comment on _why_ code is written a certain way, non-obvious implementation details, or caveats.
- Always use named interpolation in `format!()` and related macros. `format!("Hello, {name}!")` not `format!("Hello, {}!", name)`.
- `unwrap()` only in tests — production code uses `?` or explicit error handling.
- Every `unsafe` block must have a `// SAFETY:` comment explaining why it's sound.
- Errors wrapped with `fmt::Display` impl or `thiserror` — not ad-hoc string errors.

## Integration with 2r-backend

This repo provides the `grpc` extension used in `2r-backend/apps/gateway-grafbase/`. The extension is compiled to WASM and referenced in the gateway's `grafbase.toml`. When modifying the extension, rebuild and update the WASM artifact in the gateway project.

## Gotchas

- Target is `wasm32-wasip2` — not all Rust crates support WASM; avoid crates with OS threading or filesystem access.
- `protobuf` must be installed for the gRPC extension (included in `devenv.nix`).
- Clippy is set to `deny` for all lints — warnings are errors. Opt-outs are documented in `Cargo.toml`.
- Integration tests in `test-matrix/` require Docker services from `docker/`.
