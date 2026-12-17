# CHANGELOG ARCHIVE — page 3 of 4


- **`StorageConfig`** — added `nestgate_socket` and `nestgate_family_id` fields
- **`BraidStoreFactory`** — `"nestgate"` backend option (feature-gated)
- **`CAPABILITIES`** — 28→32 methods (4 composition health)
- **`DOMAIN_DESCRIPTIONS`** — added composition domain
- **`operation_dependencies()`** — added composition ops with cost estimates
- **`cost_estimates()`** — added composition domain tier

### Coverage 90%+, Smart Refactoring, async-trait Evolution (April 12, 2026)

Coverage push 87→90.3% (1,315→1,416 tests), braid/types.rs smart refactor
(1138→856 lines via braid_type.rs extraction), async-trait evolution
(IndexStore + Signer → native `impl Future + Send`), comprehensive deep debt
audit (all clean). 168 .rs files, 48,719 LOC.

### Added

- **101 new tests** across compression (analyzer strategy branches, engine Split/Hierarchical paths), store backends (redb/sled derived_from semantics, pagination, agent filter, corruption handling), core types (JSON serde roundtrips for BraidType, AgentType, EntityReference variants), config (XDG/HOME discovery paths), activity (From impls, Custom Display), and object memory (metadata, Default, derivation export)
- **Witness chain round-trip test** — store→witness→verify end-to-end validation per primalSpring audit action
- **BTSP write_frame oversized test** — verifies 16 MiB frame limit rejection
- **Dehydration coverage** — from_ed25519, is_signed, defaults, multi-witness round-trip

### Changed

- **`braid/types.rs` smart refactor** — extracted `BraidType` + `SummaryType` + dual-format serde machinery (JSON internally-tagged / bincode externally-tagged) into `braid/braid_type.rs` (275 lines); types.rs reduced 1138→856 lines. Semantic split by domain boundary, not mechanical line-count splitting
- **`IndexStore` trait** — removed `#[async_trait]`, migrated to native `impl Future<Output = T> + Send` (Rust 2024 edition); eliminates `Pin<Box<dyn Future>>` allocation overhead
- **`Signer` trait** — same native async migration; both `DiscoverySigner` and `LegacySigner` impls updated
- **Removed unused `async_trait` import** from `signer/discovery.rs`

### Deep Debt Audit (all clean)

- **Hardcoded primals/ports**: Zero violations — all capability-based, env-driven
- **Mocks in production**: All properly `#[cfg(test)]` / `feature = "test"` gated
- **Unsafe code**: Zero blocks, `#![forbid(unsafe_code)]` on all 11 crate roots
- **TODO/FIXME/HACK**: Zero markers
- **`cargo deny check`**: advisories ok, bans ok, licenses ok, sources ok
- **sqlx**: Confirmed pure Rust PostgreSQL wire protocol (no libpq)
- **Files >1000 lines**: Zero (max: 958 lines, test file)

### Smart Refactoring, Config Extraction, Clone Reduction (April 11, 2026)

Smart module splits: braids.rs (677→310), health.rs (579→294), config/mod.rs
(579→369 via subsystems.rs extraction), traits.rs (570→360), resilience.rs
(561→324). Sled store .clone() reduced 25→11. demo.rs `#![allow]` evolved to
`#![expect]`. All production files ≤574 lines. 167 .rs files, 44,516 LOC.

### Trio IPC Hardening, SG-02 --socket, BTSP Mock, TCP Opt-in (April 11, 2026)

Provenance Trio audit response: `--socket` CLI flag (SG-02), TCP opt-in per
Tower Atomic standard, BTSP `perform_server_handshake_with` DI refactor with
mock BearDog integration tests, Postgres connection-refused tests, and
`ValidatedFilter` unit tests. All metrics: 1,315 tests, `cargo deny check`
fully clean.

### Added

- **`--socket` CLI flag** (SG-02) — explicit UDS path override, plumbed to `start_uds_listener_at`/`cleanup_socket_at`; env fallback via `SWEETGRASS_SOCKET`
- **`perform_server_handshake_with`** — DI-friendly BTSP handshake accepting explicit security-provider socket path (no `set_var` needed under `forbid(unsafe_code)`)
- **BTSP mock BearDog integration tests** — full handshake, verify-rejection, provider-unreachable, and serde roundtrip (4 tests in `btsp_mock_beardog.rs`)
- **Postgres connection-refused tests** — `connect` and `connect_url` error paths exercised without Docker
- **`ValidatedFilter` tests** — empty filter, hash filter, overflow timestamp boundary
- **`PostgresStore` Debug derive** — enables `unwrap_err()` in test assertions
- **`extract_str` unit tests** — missing field, success, non-string field edge cases

### Changed

- **TCP opt-in** — `--port` is now `Option<u16>` (omit for UDS-only); per Tower Atomic portability standard, TCP only starts when explicitly requested
- **BTSP `call_beardog` DI refactor** — extracted `call_beardog_at` with explicit socket path; internal functions (`receive_hello_and_create_session`, `exchange_challenge`) accept `security_socket` parameter; dead `call_beardog` wrapper removed

### Previous: IPC Stability, Deep Debt Cleanup, Coverage Expansion (April 11, 2026)

Trio IPC hardening (flush-on-write for UDS and TCP, TCP_NODELAY, default
`--port 0`), smart file refactoring (uds.rs 866→468, traversal.rs 766→256),
demo error type evolution (Box\<dyn Error\> → thiserror DemoError), security
advisory resolution (time v0.3.47, rustls-webpki v0.103.11), CLI integration
tests, concurrent UDS load test.

### Added

- **Concurrent UDS load test** — 8 clients × 5 requests verifying trio IPC stability under load
- **CLI integration tests** — 7 tests exercising `capabilities`, `socket`, `--version`, `--help`, invalid subcommand, `server --help` flags (incl. `--socket`) via `cargo run`
- **`DemoError` enum** in demo.rs — replaces `Box<dyn std::error::Error>` with typed `thiserror` variants (Store, Factory, Query, Compression, Json)

### Changed

- **UDS flush-on-write** — `writer.flush().await?` after every response in `handle_uds_connection_raw`, fixing intermittent connection failures reported by springs
- **TCP flush-on-write + TCP_NODELAY** — matching fix for `handle_tcp_connection_raw`; `set_nodelay(true)` in accept loop for lower latency
- **Smart refactoring: `uds.rs`** (866→468 lines) — tests extracted to `uds/tests.rs` with `#[path]` attribute
- **Smart refactoring: `traversal.rs`** (766→256 lines) — tests extracted to `traversal/tests.rs` via directory module
- **Security advisories resolved** — `time` v0.3.44→v0.3.47, `rustls-webpki` v0.103.8→v0.103.11
- **Max file size reduced** — 862→734 lines (largest: `server/tests.rs`)

### Previous: Deep Debt Evolution: BTSP Phase 2, Smart Refactoring, Proptest Expansion

Continued deep evolution: BTSP Phase 2 server-side handshake on accept for
UDS and TCP listeners, smart module refactoring (discovery, config), magic
number elimination, proptest expansion, and capability-based socket
resolution. All metrics verified: 1,238 tests, 161 .rs files, 44,036 LOC.

### Added

- **BTSP Phase 2 — server handshake on accept** — New `btsp/` module in `sweet-grass-service` implementing the full 4-step BearDog Secure Tunnel Protocol handshake (ClientHello → ServerHello → ChallengeResponse → HandshakeComplete). Wire framing uses 4-byte big-endian length-prefixed frames (16 MiB max) per `BTSP_PROTOCOL_STANDARD`. Crypto delegated to security provider via JSON-RPC (`btsp.session.create`, `btsp.session.verify`, `btsp.negotiate`). Integrated into both UDS and TCP accept loops, gated by `is_btsp_required()` (activates when `FAMILY_ID` set and `BIOMEOS_INSECURE` not `1`). Post-handshake connections use length-prefixed JSON-RPC instead of newline-delimited.
- **Capability-based security socket resolution** — BTSP server connects to `security.sock` (not `beardog.sock`) following capability-domain convention. Resolution: `SECURITY_PROVIDER_SOCKET` env → `BIOMEOS_SOCKET_DIR/security.sock` → fallback chain.
- **Proptest for `QueryFilter`** — Serialization roundtrip and pagination invariant property tests in `sweet-grass-store`
- **`DEFAULT_BATCH_CONCURRENCY` constant** — Named constant replacing magic `20` in `get_batch`
- **`DEFAULT_CURATOR_ROLE_WEIGHT` constant** — Named constant replacing magic `0.1` in `weight_for_role`

### Changed

- **Smart refactoring: `discovery/mod.rs`** (613→250 lines) — Extracted `capabilities.rs` (capability list parsing), `cached.rs` (`CachedDiscovery`), `registry.rs` (`RegistryRpc`/`RegistryDiscovery`) while maintaining cohesive public API via re-exports
- **Smart refactoring: `config/mod.rs`** (648→567 lines) — Extracted `Capability` enum to `config/capability.rs`

### Previous: Deep Debt Evolution: License, Zero-Copy, API Hardening, Safety

Three-phase deep evolution: comprehensive audit and debt resolution, license
evolution to AGPL-3.0-or-later (scyBorg standard), zero-copy hot paths,
static error variants, `#[non_exhaustive]` API hardening, and `deny.toml`
tightening. All metrics verified against measured state.

### Added (prior sessions)

- **BTSP Phase 1 compliance (GAP-MATRIX-12)** — `validate_insecure_guard()` enforces `BTSP_PROTOCOL_STANDARD` §Security Model: refuses startup when both `FAMILY_ID` (non-default) and `BIOMEOS_INSECURE=1` are set. Family ID resolution expanded to `SWEETGRASS_FAMILY_ID` → `BIOMEOS_FAMILY_ID` → `FAMILY_ID` chain per standard. 5 DI-based unit tests. Guard called in `run_server()` before any socket binding.
- **Wire Standard L3 (Composable)** — `capabilities.list` now includes `provided_capabilities` grouping (12 domain groups with type, methods, version, description), per-method `cost_estimates` with `{cpu, latency_ms}` for all 28 methods, and `operation_dependencies` flat map (13 prerequisite chains). Backward-compatible: legacy `capabilities`, `domains`, and `operations` fields retained.
- **`identity.get` Wire Standard L2** — returns `{primal, version, domain, license}` per `CAPABILITY_WIRE_STANDARD.md` v1.0 §4. Domain is `attribution`, license is `AGPL-3.0-or-later`.
- **`OperationMeta.latency_ms`** — estimated latency per method for biomeOS scheduling and AI routing (Squirrel cost planning)
- **`niche::PRIMARY_DOMAIN`** — canonical domain constant (`"attribution"`) for `identity.get`
- **`niche::DOMAIN_DESCRIPTIONS`** — human-readable descriptions for all 12 capability domains
- **`sweet-grass-service::cli` module** — extracted testable CLI logic from `bin/service.rs` (capabilities report, address parsing, health check); 7 unit tests
- **7 new anchor integration tests** — `AnchorManager` discovery, reconnect (success + failure), multiple operations (anchor/verify/get_anchors), `AnchorInfo`/`AnchorReceipt` serialization roundtrips
- **`identity::DEFAULT_SOURCE_PRIMAL`** — centralized constant in `sweet-grass-core`; replaces duplicate definitions in compression and factory crates
- **`RetryPolicy::from_env()`** — env-configurable retry policy via `SWEETGRASS_RETRY_MAX`, `SWEETGRASS_RETRY_INITIAL_MS`, `SWEETGRASS_RETRY_MAX_MS`; testable `from_env_with()` constructor
- **`.cursor/rules/`** — `ecosystem-standards.mdc` (always-apply) and `rust-patterns.mdc` (Rust files) for persistent AI development guidance
- **`IntegrationError::MissingTarpcAddress`** — zero-allocation unit variant replacing 3 sites of `.to_string()` on static message
- **`CompressionError::NoCommittedVertices`** — zero-allocation unit variant for common compression failure
- **`#[non_exhaustive]`** — added to 35+ public enums across all crates for forward-compatible API evolution
- **`deny.toml` bans** — `tonic-build`, `prost-build`, `quick-protobuf`, `pbjson` added to protobuf/gRPC ban list

### Changed

- **License: AGPL-3.0-only → AGPL-3.0-or-later** — all 154 `.rs` SPDX headers, 12 `Cargo.toml` files, `LICENSE` preamble, `deny.toml` allow-list, `scyborg.rs` `LicenseId` enum (`Agpl3Only` → `Agpl3OrLater`), all root docs, specs, config, and `.cursor/rules`
- **`unsafe_code` promoted from `deny` to `forbid`** — at workspace level in `Cargo.toml`; all 10 crates inherit via `[lints] workspace = true`
- **Zero-copy traversal** — `ProvenanceGraphBuilder::traverse` now uses `HashSet<ContentHash>` for cycle detection (O(1) Arc clone) instead of `HashSet<String>` (heap alloc per node); parent hashes collected as `Vec<ContentHash>`
- **`QueryError::NotFound`** — now carries `ContentHash` (O(1) clone) instead of `String` (heap alloc)
- **`ActivityType` derives `Hash`** — `SessionAnalysis::activity_types` uses `HashMap<ActivityType, usize>` instead of `HashMap<String, usize>`, eliminating per-vertex `.to_string()` in analyzer
- **`bin/service.rs` refactored** — CLI logic extracted to `cli.rs` library module; `run_server` decomposed into `serve_all` helper
- **`fuzz/Cargo.toml`** — `edition = "2021"` → `edition = "2024"` for workspace consistency
- **Safe casts** — 8 lossy `timestamp() as u64` casts replaced with `u64::try_from().unwrap_or(0)`
- **`#![forbid(unsafe_code)]`** — added to all 3 fuzz targets
- **Cross-crate matches** — `QueryOrder` (3 store backends) and `CompressionResult` (service) now have forward-compatible wildcard arms
- **`Attestation` → `Witness`** — dehydration type renamed to `Witness` with `witnessed_at` field; generalized provenance events beyond attestation semantics; `WireWitnessRef` wire type for trio IPC
- **`Braid.signature` → `Braid.witness`** — evolved from W3C LD-Proof `BraidSignature` (sig_type / proof_value / proof_purpose) to `WireWitnessRef`-aligned `Witness` (kind / evidence / encoding / algorithm / tier); `BraidSignature` deprecated; `SigningClient::sign()` returns `Witness`; Postgres JSONB backward-compatible via fallback deserializer; `#[serde(alias = "signature")]` for wire compat; specs updated to match
- **`DEFAULT_MAX_PROVENANCE_DEPTH` unified** — single constant in `sweet-grass-core::config` replaces three independent `10` constants in query engine, attribution calculator, and traversal builder; prevents drift between components
- **`ProvenanceGraph.has_cycles`** — graph now records when cycle detection fires during traversal (was silently skipped); consumers can distinguish truncation from cycles
- **Witness string constants** — 8 named `&'static str` constants (`WITNESS_KIND_SIGNATURE`, `WITNESS_ENCODING_BASE64`, `WITNESS_ALGORITHM_ED25519`, `WITNESS_TIER_LOCAL`, etc.) replace scattered magic strings in constructors and Postgres legacy deserializer
- **`DEFAULT_CONTRIBUTION_MIME`** — named constant for `"application/octet-stream"` serde default
- **proptest added to `sweet-grass-query` and `sweet-grass-compression`** — graph entity count invariants, serialization roundtrip, session vertex/roots/tips/depth properties (standards requirement)
- **`MissingTarpcAddress` tests** — `from_primal()` error path now tested for signer, anchor, and listener tarpc clients

### Removed

- **Duplicate `DEFAULT_SOURCE_PRIMAL`** — removed from compression and factory crates
- **`clippy::cast_sign_loss` suppression** — no longer needed after safe cast evolution
- **Unused `OrExit` import** — removed from `bin/service.rs` after CLI extraction
- **`serial_test` dev-dep** — removed from `sweet-grass-service` (unused)
- **`tower` workspace dep** — removed (zero member usage)
- **Duplicate depth constants** — `DEFAULT_MAX_DEPTH` in query, `DEFAULT_ATTRIBUTION_MAX_DEPTH` in factory replaced by re-exports from core config

### Dependency Hygiene & Attribution Evolution

- **Workspace dependency centralization** — `async-trait`, `clap`, `tempfile`, `axum-test`, `testcontainers`, `testcontainers-modules` moved into `[workspace.dependencies]`; all 7 affected member crates switched to `{ workspace = true }` for single source of truth on versions. Removed unused `tower` and `serial_test` workspace slots. Cleaned stale `RUSTSEC-2026-0049` advisory from `deny.toml`.
- **Attribution API now derivation-aware** — `attribution_chain()` delegates to `full_attribution_chain()` so all JSON-RPC/REST/tarpc callers get decay-weighted derivation traversal instead of single-braid-only attribution
- **17 unused dependencies removed** — `chrono`, `tokio`, `tracing`, `uuid`, `serde`, `serial_test`, `futures`, `tower`, `sweet-grass-query` (dev) pruned from 10 crates where unused
- **`create_app_state_from_env` gated to `#[cfg(test)]`** — hardcoded `did:primal:test` no longer in production builds; reads `SWEETGRASS_AGENT_DID` env var with test fallback
- **Derivation test strengthened** — `test_calculate_rewards_with_derived_braid` asserts parent creators receive inherited credit via `was_derived_from`

### Deployment: musl-static (ecoBin / plasmidBin)

- **musl-static x86_64 build verified** — `cargo build --profile release-static --target x86_64-unknown-linux-musl` produces 4.5 MB statically linked, stripped binary
- **`.cargo/config.toml`** — musl target profiles with `+crt-static`, aarch64 cross-linker config, `release-static` profile (LTO + strip + opt-level z)
- **`deploy.sh`** — now defaults to musl-static binary path; configurable via `SWEETGRASS_TARGET` env var
- **CI** — `musl-static` job added to GitHub Actions: builds, verifies `ldd` static linkage, smoke tests capabilities
- **Aliases** — `cargo build-musl` and `cargo build-musl-arm` for quick musl builds

### Phase 10: Comprehensive Coverage Expansion

- **`identity.get` dispatch test** — completeness list + Wire Standard L2 response validation
- **Wire Standard L3 tests** — `provided_capabilities` grouping, per-method `cost_estimates`, `operation_dependencies` flat map
- **`RegistryError` variant tests** — Display for all 3 variants + serialization roundtrip
- **`IntegrationError` full variant coverage** — all-variant Display sweep + `From<Store/Core/Compression>` tests
- **`CompressionError` gaps filled** — `NoCommittedVertices`, `Factory`, `Core` variant Display tests
- **`FactoryError::Core` + `QueryError::Store` variant tests** — previously untested `From` conversions
- **`ServiceError` From-variant IntoResponse tests** — `Query`, `Factory`, `Compression`, `Core` HTTP status mapping
- **Router tests expanded** — 2 → 4 (construction parity check)

### Metrics

- 1,218 tests passing (up from 1,132)
- 90.90% region coverage (llvm-cov)
- 0 clippy warnings (pedantic + nursery)
- 0 unsafe blocks, `#![forbid(unsafe_code)]` workspace-level + all crate roots + fuzz targets
- 151 .rs files, 42,684 LOC
- proptest in 5 crates (core, factory, integration, query, compression)
- AGPL-3.0-or-later across all SPDX headers, Cargo.toml, LICENSE, deny.toml
- cargo deny: advisories ok, bans ok, licenses ok, sources ok

## [0.7.27] - 2026-03-24

### Deep Debt: Coordinated Shutdown, Zero-Copy Phase 3, Type Safety, Structured Errors

Comprehensive debt resolution across 11 audit items: coordinated graceful
shutdown, zero-copy BraidMetadata, JSON-LD version type safety, structured
registry errors, discoverable vocab URIs, and store error surfacing.

### Added

- **Coordinated shutdown** — `tokio::sync::watch` channel coordinates HTTP,
  tarpc, and UDS graceful shutdown; spawned servers drain in-flight requests
  before process exit (was fire-and-forget)
- **`JsonLdVersion` type** — replaces `f32` for `BraidContext.version`;
  always serializes to `1.1`, validates on deserialization (eliminates float
  precision drift in content-addressed hashing)
- **`RegistryError` enum** — structured error type for `RegistryRpc` tarpc
  service (`NotFound`, `RegistrationFailed`, `Internal`); replaces `String`
- **Discoverable vocab URIs** — `ecop_vocab_uri()` / `ecop_base_uri()`
  resolve from `ECOP_VOCAB_URI` / `ECOP_BASE_URI` env vars with fallback
  defaults; `BraidContext::default()` uses discoverable functions
- **`Display` impl for `AttributionNotice`** — single source of truth for
  notice text generation (removed `notice_text` field to prevent drift)

### Changed

- **Zero-copy Phase 3: `BraidMetadata`** — `title: Option<String>` →
  `Option<Arc<str>>`, `description` → `Option<Arc<str>>`, `tags: Vec<String>`
  → `Vec<Arc<str>>`; cross-crate migration across all 10 crates + 4 store
  backends + tests
- **Tag index evolved** — `HashMap<String, HashSet<BraidId>>` →
  `HashMap<Arc<str>, HashSet<BraidId>>` in memory store (zero-copy tags)
- **`get_batch` returns errors** — changed from `Vec<Option<Braid>>` to
  `(Vec<Option<Braid>>, Vec<StoreError>)` matching `put_batch` pattern;
  store errors are now visible instead of silently swallowed as "not found"
- **`CachedDiscovery.find_one`** — sorts by `last_seen` (most recent first)
  before selecting; deterministic instead of hash-map iteration order
- **Health check parsing** — replaced fragile `response.contains("200 OK")`
  with numeric status code parsing; accepts any 2xx response
- **`println!` → `tracing::info!`** — 2 chaos test diagnostics migrated
- **`RewardShare` documented** — `share`/`amount` fields documented as
  informational ratios with evolution path to integer basis points

### Verified

- `cargo fmt` — 0 diffs
- `cargo clippy` (pedantic + nursery, `-D warnings`) — 0 warnings
- `cargo doc` — 0 warnings
- `cargo test` — 1,181 tests, 0 failures
- `cargo llvm-cov` — **90.90% region coverage**
- 0 TODOs, 0 unsafe, 0 production unwraps, all files under 1000 LOC

## [0.7.26] - 2026-03-23

### Ecosystem Absorption: scyBorg License, Sled Deprecation, Lint Evolution

See ROADMAP.md for full details.

## [0.7.25] - 2026-03-23

### Coverage Push and Test Hygiene

Pushed line coverage from ~78% to **90.47%** (`cargo llvm-cov`), refactored
oversized test files, added ecoPrimals footer per `PUBLIC_SURFACE_STANDARD`,
and ran PII audit (Layer 4).

### Added

- **15 new tests** across error variants, provenance traversal edge cases,
  handler coverage (`create_provenance_braid`, list filters, agent/tag/offset),
  and sled config/constants — total: 1,121 tests passing
- **README ecoPrimals footer** — per `PUBLIC_SURFACE_STANDARD` Layer 2

### Changed

- **Sled tests smart refactor** — split 922-line monolithic `store/tests.rs`
  into `tests/mod.rs` (core CRUD, 230 lines), `tests/query.rs` (419 lines),
  and `tests/edge.rs` (257 lines) organized by functional concern
- **Max file size** reduced from 922 to 826 lines

### Verified

- **PII scan (Layer 4)**: no email leaks, no home paths, no private IPs,
  no API keys; git authors use project identities
- **Coverage artifacts**: cleaned phantom 0% entries from stale profraw data
- `cargo fmt` — 0 diffs
- `cargo clippy` (pedantic + nursery, `-D warnings`) — 0 warnings
- `cargo doc` — 0 warnings
- All 1,121 tests passing, 0 failures

## [0.7.24] - 2026-03-23

### Deep Debt: Zero-Copy Phase 2, Public Surface, Comprehensive Audit

Cross-crate `Arc<str>` migration for zero-copy provenance attributes,
public surface standard compliance, and full audit remediation.

### Added

- **`CONTEXT.md`** — AI-readable context block per wateringHole `PUBLIC_SURFACE_STANDARD` (Layer 3)
- **`CONTRIBUTING.md`** — contributor guide with code standards, PR checklist, and ecosystem principles

### Changed

- **Zero-copy Phase 2: `EcoPrimalsAttributes.source_primal`** — `Option<String>` → `Option<Arc<str>>` across all 10 crates; every Braid created by a factory/engine instance now shares the source primal string via O(1) atomic refcount clone instead of O(n) heap allocation
- **Zero-copy Phase 2: `EcoPrimalsAttributes.niche`** — `Option<String>` → `Option<Arc<str>>` (same pattern)
- **Zero-copy Phase 2: `LoamCommitRef.spine_id`** — `String` → `Arc<str>`
- **Zero-copy Phase 2: `BraidFactory` internals** — `source_primal: String` → `Arc<str>`, `niche: Option<String>` → `Option<Arc<str>>`
- **Zero-copy Phase 2: `LoamEntryParams`** — `spine_id: String` → `Arc<str>`, `mime_type: String` → `Arc<str>`
- **Zero-copy Phase 2: `CompressionEngine.source_primal`** — `String` → `Arc<str>`
- **README metrics** — test count 1,106 (was 1,099), accurate coverage 78% (was overstated at 90%+), max file 922 lines, LOC 39,574

### Verified

- 1,106 tests passing, 0 failures
- 0 clippy warnings (pedantic + nursery, `-D warnings`)
- 0 doc warnings (`cargo doc --all-features --no-deps`)
- 0 format issues (`cargo fmt --all -- --check`)
- 0 unsafe blocks (`#![forbid(unsafe_code)]` all crates)
- 0 TODOs/FIXMEs/HACKs in source
- 0 production unwraps (`unwrap_used`/`expect_used` = `deny`)
- All 133 .rs files under 1000 lines (max 922)
- All 133 .rs files have SPDX headers
- All mocks test-gated (`#[cfg(any(test, feature = "test"))]`)
- All dependencies pure Rust in production (`sled` feature-gated as legacy)

## [0.7.23] - 2026-03-23

### Ecosystem Absorption & MCP Tool Exposure

Absorbed patterns from ecosystem springs and primals: MCP tool exposure
(airSpring v0.10), canonical `capabilities.list` naming (wateringHole v2.1),
and `DispatchOutcome` error classification alignment (rhizoCrypt v0.13.0).

### Added

- **MCP `tools.list` + `tools.call`** — expose braid operations as MCP tools for Squirrel AI coordination (airSpring v0.10 pattern); includes `McpTool` schema descriptors with JSON Schema `inputSchema` for each tool
- **`capabilities.list` canonical method** — registered as the wateringHole SEMANTIC_METHOD_NAMING v2.1 canonical name; `capability.list` retained as alias for backward compatibility
- **8 new protocol tests** — `capabilities.list` canonical/alias equivalence, `tools.list` structure/contents, `tools.call` dispatch/error/missing-name, `DispatchOutcome` classification tests
- **Niche self-knowledge expanded** — `niche.rs` now declares `capabilities.list`, `tools.list`, `tools.call` in CAPABILITIES, operation_dependencies, cost_estimates, and semantic_mappings

### Changed

- **JSON-RPC dispatch table** — 24 → 27 methods (added `capabilities.list`, `tools.list`, `tools.call`)
- **`find_handler` visibility** — `fn` → `pub(super) fn` to support `tools.call` cross-module dispatch
- **README** — updated method count (27), test count (1,099), added MCP tool exposure to protocol stack

## [0.7.22] - 2026-03-17

### Sovereignty + Deep Debt Resolution

Eliminated the last cross-primal compile-time coupling. sweetGrass now owns
all its wire types — no shared crates. Communication with trio partners
(rhizoCrypt, loamSpine) is via JSON-RPC only, as sovereign architecture demands.

Comprehensive audit and debt resolution sprint: dependency advisory fix,
error propagation hardening, type safety evolution, idiomatic Rust patterns,
store implementation completion, and documentation overhaul.

### Security

- **RUSTSEC-2026-0049 fixed** — `rustls-webpki` 0.103.8 → 0.103.10 (CRL matching logic flaw)
- **Stale advisory ignore removed** — `RUSTSEC-2024-0387` pruned from `deny.toml`

### Removed

- **`provenance-trio-types` dependency** — removed from workspace, `sweet-grass-core`, and `sweet-grass-service` Cargo.toml files. ~80 lines of `From` impls and wire type re-exports deleted from `dehydration.rs`.
- **`#[allow(clippy::missing_errors_doc)]`** — removed from 3 store crate roots (redb, sled, postgres)
- **`#[allow(dead_code)]`** — removed from pipeline wire types (now actively used), `MockAnchoringClient::with_health`, and `MockSessionEventsClient` impl block
- **Stale RUSTSEC ignore** — `RUSTSEC-2024-0387` removed from `deny.toml`

### Added

- **`PipelineRequest` / `PipelineResult` / `AgentContribution`** — inline wire types in `contribution.rs`, scoped to the handler that uses them. Only `Deserialize` or `Serialize` derived per direction (minimum necessary).
- **`provenance-trio-types` banned in `deny.toml`** — prevents future re-introduction of shared cross-primal crates.
- **`#[serde(default)]` on `SessionOperation.timestamp` and `Witness.witnessed_at`** — wire tolerance for payloads that omit optional timing fields.
- **`# Errors` documentation** — all public `Result`-returning methods in redb, sled, and postgres store crates now have `# Errors` doc sections
- **`publish = false`** on all 10 workspace crates — not published to crates.io; fixes cargo-deny wildcard warnings
- **`activities_for_braid` real implementations** — sled and redb stores now return the braid's generating activity (was returning empty `Vec`)
- **Pipeline handler attribution** — `weight`, `description`, and `session_agent` fields now actively stored in braid metadata (were deserialized but unused)

### Changed

- **`ContributionRecord.content_hash`** — evolved from `String` to `ContentHash` newtype for type safety across core, factory, and all tests
- **`Capability::from_string`** — evolved from `to_lowercase()` allocation to `eq_ignore_ascii_case` — zero allocation for known capability variants
- **`hex_encode`** — evolved from `fold` + `write!` to const lookup table — branchless, pre-allocated, zero-copy per byte
- **Postgres count query** — `unwrap_or(0)` on `Result` → proper `map_err` error propagation
- **Postgres `row_to_activity`** — 4 `serde_json::from_value().unwrap_or_default()` → proper error propagation with descriptive context
- **`bin/service.rs` CLI output** — `println!` → `writeln!(stdout.lock(), ...)` — locked stdio, no macro overhead
- **`Vec::new()` → `Vec::with_capacity()`** — pipeline and dehydration handlers pre-allocate based on known input size

### Fixed

- **`specs/PRIMAL_SOVEREIGNTY.md`** — tarpc version reference 0.34 → 0.37 (matches workspace)

### Metrics

- 1,084 tests passing (up from 1,077)
- 90.0% line coverage (llvm-cov)
- 0 clippy warnings (pedantic + nursery)
- 0 `#[allow(dead_code)]` in non-test production code
- 0 `#[allow(missing_errors_doc)]` remaining
- cargo deny: advisories ok, bans ok, licenses ok, sources ok

- **`handle_record_dehydration`** — now deserializes directly into sweetGrass's own `DehydrationSummary` (was: wire type → `From` → internal type). Two lines became one.
- **Module docs** — `dehydration.rs` updated to document JSON-RPC wire contract instead of shared crate dependency.
- **wateringHole registry** — `PRIMAL_REGISTRY.md` and `genomeBin/manifest.toml` updated to v0.7.22 with current metrics and capabilities.

### Metrics

- 1,077 tests passing (unchanged)
- 0 clippy warnings (pedantic + nursery)
- 0 external cross-primal compile-time dependencies
- `provenance-trio-types` banned in deny.toml

## [0.7.21] - 2026-03-17

### Deep Audit: Zero-Copy, Handler Coverage, Test Refactor

Comprehensive audit execution: zero-copy `Arc<str>` for `Braid.mime_type` across
all crates, hardcoded primal name eliminated, 28 new JSON-RPC handler tests, and
smart refactor of 1448-line test file into domain-organized submodules.

### Added

- **28 new JSON-RPC handler tests** — Extended coverage across `anchoring.*`, `attribution.*`, `braid.commit`, `compression.*`, `provenance.*`, `contribution.*`, and `pipeline.*` methods. Total: 1,077 tests (up from 1,049).
- **5 domain test modules** — `tests_anchoring`, `tests_attribution`, `tests_compression`, `tests_contribution`, `tests_provenance` — smart refactor of `jsonrpc/tests.rs` (was 1,448 lines, violated 1,000-line limit).

### Changed

- **`Braid.mime_type: String` → `Arc<str>`** — Zero-copy optimization across all crates: `sweet-grass-core` (braid, builder), `sweet-grass-store` (memory indexes), `sweet-grass-store-sled`, `sweet-grass-store-redb`, `sweet-grass-store-postgres` (bind), `sweet-grass-query` (engine, `AgentContributions.by_mime_type`).
- **Hardcoded `"sweetgrass"` → `PRIMAL_NAME`** — `jsonrpc/contribution.rs` now uses canonical `sweet_grass_core::identity::PRIMAL_NAME` constant.
- **`#[must_use]` on test port allocators** — `allocate_test_port()` and `allocate_test_ports()` in `sweet-grass-integration` annotated per clippy pedantic.
- **Float comparison** — `assert_eq!` on `f64` replaced with epsilon-based `assert!` to satisfy clippy `float_cmp`.

### Metrics

- 1,077 tests passing (up from 1,049 — +28 new)
- 133 .rs files (up from 128 — +5 domain test modules)
- 0 clippy warnings (pedantic + nursery)
- 0 unsafe blocks
- Max file size: 808 lines (was 1,448 — refactored)
- All files under 1,000 lines

## [0.7.20] - 2026-03-16

### Ecosystem Absorption: IPC Timeout, extract_rpc_error, Capability Parsing, Proptest

Deep debt solutions: IPC timeout variant, JSON-RPC error extraction, dual-format
capability parsing for ecosystem interop, property-based testing, smart refactoring
of duplicated query logic and braid-lookup patterns. All `#[allow(unused_imports)]`
eliminated via cfg alignment.

### Added

- **`IpcErrorPhase::Timeout` variant** — Explicit timeout phase aligned with neuralSpring S160. Integrated into `is_retriable()` (true) and `is_timeout_likely()` (true) classification helpers.
- **`extract_rpc_error()` helper** — Extracts `(code, message)` from JSON-RPC 2.0 error responses. Handles missing message (defaults to "unknown error"). Aligned with airSpring v0.8.7 and neuralSpring S160 ecosystem patterns.
- **`extract_capabilities()` dual-format parser** — Parses both flat array (`{"methods": [...]}`) and structured domain (`{"domains": {"braid": ["create"]}}`) formats from `capability.list` responses. Handles `result` wrapper, `capabilities` alias, deduplication, and sorting.
- **Proptest properties (6)** — `extract_rpc_error` roundtrip + never-panics, `IpcErrorPhase` display/retriable consistency, `extract_capabilities` flat roundtrip + never-panics.
- **19 new tests** — IpcErrorPhase::Timeout (3), extract_rpc_error (4), extract_capabilities (6), proptest properties (6). Total: 1,049 tests.

### Changed

- **`deny.toml` `yanked = "deny"`** — Yanked crates now block builds (was `"warn"`). Aligned with airSpring v0.8.7 ecosystem standard.
- **`require_braid_by_hash()` refactor** — Server RPC: 4 methods (`attribution_chain`, `calculate_rewards`, `top_contributors`, `export_provo`) deduplicated via shared helper method.
- **`ValidatedFilter` + `bind_filter!` macro** — store-postgres: eliminated duplicated WHERE clause building and parameter binding between main query and count query. Single source of truth for filter conditions.
- **`#[allow(unused_imports)]` removed (2)** — `lib.rs` mock re-exports aligned to `#[cfg(any(test, feature = "test"))]`, removing need for `#[allow]` on listener/mod.rs and anchor/mod.rs re-exports.
- **`discovery` module public** — Enables direct path `discovery::extract_capabilities`. Doc fields added to `DiscoveryError::ConnectionFailed`.
- **`error` module public** — Enables direct path `error::extract_rpc_error` and `error::IpcErrorPhase`.

### Metrics

- 1,049 tests passing (up from 1,030 — +19 new)
- 0 clippy warnings (pedantic + nursery)
- 0 unsafe blocks
- 2 `#[allow]` attributes remaining (both `dead_code` on test-feature-gated mock impls — correct pattern)

## [0.7.19] - 2026-03-16

### Ecosystem Absorption: Health Probes, IPC Helpers, DispatchOutcome, OrExit

Comprehensive absorption of ecosystem patterns: wateringHole protocol v3.0 health
probes, IpcErrorPhase retry/classification helpers from rhizoCrypt/loamSpine,
DispatchOutcome for protocol vs application error separation (rhizoCrypt/biomeOS),
and OrExit trait for zero-panic binary validation (biomeOS).

### Added

- **`health.liveness` + `health.readiness` JSON-RPC methods** — wateringHole `PRIMAL_IPC_PROTOCOL` v3.0, aligned with coralReef/healthSpring implementations. Liveness is zero-cost (no store query); readiness gates on store availability.
- **`health_liveness()` + `health_readiness()` tarpc methods** — Binary RPC equivalents of the JSON-RPC health probes.
- **`IpcErrorPhase` classification helpers** — `is_retriable()` (transport flakes), `is_timeout_likely()`, `is_method_not_found()`, `is_application_error()` for retry gating and circuit breaker integration.
- **`DispatchOutcome` enum** — Separates protocol errors (parse, method not found) from application errors (handler failures) in JSON-RPC dispatch. Aligned with rhizoCrypt/biomeOS `DispatchOutcome`.
- **`OrExit<T>` trait** — Zero-panic exit helpers for `UniBin` binaries. Replaces `unwrap()`/`expect()` with structured logging + exit codes. Implements for `Result<T, E>` and `Option<T>`. Aligned with biomeOS `OrExit` pattern.
- **`exit` module** — `exit_code` constants (SUCCESS, GENERAL_ERROR, CONFIG_ERROR, NETWORK_ERROR) centralized per wateringHole `UNIBIN_ARCHITECTURE_STANDARD`.
- **13 new tests** — IpcErrorPhase helpers (4), health.liveness/readiness dispatch (2), DispatchOutcome classification (3), OrExit (4). Total: 1,030 tests.

### Changed

- **Method count** — 22 → 24 JSON-RPC methods (added `health.liveness`, `health.readiness`)
- **`eprintln!` → `tracing::error!`** — Binary entrypoint uses structured logging throughout
- **`#[allow]` → `#[expect(reason)]`** — Migrated where lint expectations are compile-time stable; retained `#[allow]` only for conditionally-compiled items
- **`dispatch_classified()`** — New dispatch path using `DispatchOutcome` in `process_single`; old `dispatch()` retained for test compatibility
- **Binary (`service.rs`)** — Uses centralized `exit::exit_code` and `OrExit` trait for address parsing

### Metrics

- 24 JSON-RPC methods (up from 22)
- 1,030 tests passing (up from 1,017)
- 0 clippy warnings (pedantic + nursery)
- 0 `eprintln!` in production code

## [0.7.18] - 2026-03-16

### Deep Execution: tarpc 0.37 + Structured IPC + Pipeline Integration

Major ecosystem alignment: upgraded tarpc to 0.37 (matching rhizoCrypt, biomeOS,
barraCuda, coralReef), added structured IPC error phases for observability,
implemented NDJSON streaming types for pipeline coordination, and wired
provenance-trio-types pipeline into a new `pipeline.attribute` JSON-RPC handler.

### Added

- **`IpcErrorPhase` enum** — Structured IPC error phases (Connect, Write, Read, InvalidJson, HttpStatus, NoResult, JsonRpcError) with `IntegrationError::Ipc { phase, message }` variant, aligned with rhizoCrypt + healthSpring V28
- **`StreamItem` enum** — NDJSON streaming types (Data, Progress, End, Error) with `to_ndjson_line()` / `parse_ndjson_line()`, aligned with rhizoCrypt streaming module
- **`pipeline.attribute` JSON-RPC method** — Consumes `PipelineRequest` from provenance-trio-types, creates attribution braids per agent contribution, returns `PipelineResult` with `braid_ref`
- **`streaming` module** — New module in `sweet-grass-service` for NDJSON pipeline streaming
- **`row_mapping` module** — Extracted from `store-postgres/store/mod.rs` for row-to-domain conversions

### Changed

- **tarpc 0.34 → 0.37** — Major RPC framework upgrade, aligned with rhizoCrypt and ecosystem
- **All tarpc clients** — Signing, anchoring, listener clients migrated from flat `IntegrationError::Rpc(String)` to structured `IntegrationError::ipc(IpcErrorPhase::Read, ...)` errors
- **`store-postgres/store/mod.rs`** — Smart refactored from 714 → 516 lines (row mapping extracted to `row_mapping.rs`)
- **Method count** — 21 → 22 JSON-RPC methods (added `pipeline.attribute`)

### Metrics

- 1,017 tests passing (was 1,004), 0 failures
- 0 clippy warnings, 0 unsafe blocks, docs build clean
- tarpc version aligned with ecosystem (0.37)

### Upstream Impact

- rhizoCrypt: `pipeline.attribute` enables the rhizoCrypt → sweetGrass attribution step
- biomeOS: NDJSON streaming types enable future real-time pipeline monitoring
- provenance-trio-types: `PipelineRequest`/`PipelineResult` now consumed in production

## [0.7.17] - 2026-03-16

### Ecosystem Absorption + Lint Tightening + Capability Evolution

Absorbed patterns from hotSpring ecosystem review and wateringHole handoffs.
Tightened lint configuration to match provenance trio partners. Evolved
capability.list response for ecosystem compatibility. Smart-refactored four
more large files. Evolved primal_names to generic capability-based pattern.

### Added

- **`socket_env_var()` and `address_env_var()`** — Generic env var helpers replacing dead per-primal constants; works for any primal name without code changes
- **`"capabilities"` key in `capability.list`** — neuralSpring S156 ecosystem compatibility (alongside existing `"methods"`)
- **Test for ecosystem compat** — `test_capability_list_returns_all_methods` now verifies `capabilities == methods`

### Changed

- **`unwrap_used`/`expect_used`** — promoted from `warn` to `deny` (matches rhizoCrypt + loamSpine trio partners)
- **`deny.toml` wildcards** — `allow` → `deny` per airSpring V084 ecosystem standard
- **`provenance-trio-types`** — Edition 2021 → 2024, MSRV 1.87, version 0.1.1
- **Smart refactoring** — 4 files converted to directory modules with separate test files:
  - `anchor.rs` (687→446 production + 230 tests)
  - `activity.rs` (621→494 production + 130 tests)
  - `privacy.rs` (642→377 production + 268 tests)
  - `engine.rs` (586→300 production + 281 tests)
- **Storage path defaults** — `DEFAULT_REDB_PATH`, `DEFAULT_SLED_PATH`, `DEFAULT_DB_PATH` documented as self-config with env override guidance

### Removed

- **5 dead per-primal socket constants** — `RHIZOCRYPT_SOCKET`, `LOAMSPINE_SOCKET`, `BEARDOG_SOCKET`, `NESTGATE_SOCKET`, `SONGBIRD_SOCKET` replaced by generic `socket_env_var()`

### Metrics

- 1,004 tests (was 1,001), 0 failures, 0 clippy warnings, 0 doc warnings
- 125 .rs files (11 new from directory module splits), all with SPDX headers
- Max file 808 lines (limit: 1000)
- `unwrap_used`/`expect_used` = `deny` (previously `warn`)

## [0.7.16] - 2026-03-16

### Deep Audit Remediation + Smart Refactoring

Comprehensive audit remediation including SPDX header fix, production mock
isolation, smart refactoring of large files, and documentation of testing
constants and zero-copy status.

### Added

- **SPDX header** on `memory/tests.rs` (was the only file missing it)

### Changed

- **`sign_placeholder`** — gated behind `#[cfg(test)]`, import moved inside function body
- **`provo.rs`** — smart-refactored (842→320 production + 522 tests)
- **`session.rs`** — smart-refactored (759→329 production + 430 tests)
- **`test_health_check`** — renamed to `test_store_connectivity_via_count` with accurate docs
- **Testing constants** — `TEST_REST_URL`, `TEST_TARPC_ADDR`, `TEST_TARPC_URI` documented as mock fixture data
- **`rustfmt.toml`** — documented Edition 2024 mismatch (stable rustfmt limitation)

### Metrics

- 1,001 tests, 0 failures, 0 clippy warnings
- Zero C/C++ deps in production; ring/cc dev-only via testcontainers

## [0.7.15] - 2026-03-16

### Deep Debt Evolution + Coverage Expansion + Convergence Specification

Systematic completion of all remaining unsafe test code via DI pattern migration.
Comprehensive coverage expansion across redb errors, entity decode paths, session
DAG traversal, PROV-O export, and PostgreSQL integration. Smart refactoring of
memory store module. Content Convergence specification for collision-preserving
provenance indexing.

### Added

- **`SweetGrassConfig::load_with_reader()`** — DI-friendly config loading with injected env reader
- **`BraidStoreFactory::config_from_reader()`** — Synchronous config builder from reader (separates non-Send reader from async boundary)
- **`BraidStoreFactory::from_config_with_name()`** — Async factory from pre-built config
- **`PostgresConfig::from_reader()`** — DI-friendly database config from reader
- **PostgreSQL integration tests** — 4 new modules: `queries`, `schema`, `activities`, `concurrency` via `testcontainers`
- **Coverage tests** — `RedbError` all variants + conversions, `EntityReference` decode paths, `Session` DAG traversal + max_depth, `ProvoExport` builder + graph + serialization
- **`specs/CONTENT_CONVERGENCE.md`** — Specification for collision-preserving content hash indexing
- **ISSUE-013** in `wateringHole/SPRING_EVOLUTION_ISSUES.md` — Content convergence ecosystem experiment
- **`wateringHole/CONTENT_CONVERGENCE_EXPERIMENT_GUIDE.md`** — Spring participation guide

### Changed

- **`memory/mod.rs`** smart-refactored — tests extracted to `memory/tests.rs` (717→246 LOC production)
- **`deploy.sh`** — removed hardcoded `DATABASE_URL` default, fail-fast on missing env, default port `0` (auto-allocate)
- **`BraidStoreFactory`** — consolidated redundant `create_*_backend()` methods into `from_config_with_name()`
- **`specs/00_SPECIFICATIONS_INDEX.md`** — added CONTENT_CONVERGENCE to document map

### Removed

- **All remaining `unsafe` blocks in tests** — factory, server, config, postgres, discovery tests migrated to DI
- **All remaining `#![allow(unsafe_code)]`** — zero unsafe in entire workspace
- **Redundant factory methods** — `create_postgres_backend()`, `create_redb_backend()`, `create_sled_backend()` consolidated

### Metrics

- 1,001 tests (was 933), 0 failures, 0 clippy warnings, 0 doc warnings
- 0 unsafe blocks in entire workspace (production AND all tests)
- 11 specification documents (was 10)
- All files under 1000 LOC (max: 842)
- Net +68 tests, refactored memory module from 717→246 LOC

## [0.7.14] - 2026-03-16

### DI Pattern + Unsafe Elimination + Dynamic Reconnection

Dependency Injection pattern applied across all environment-reading code paths.
All unsafe `std::env::set_var`/`remove_var` eliminated from tests. Dynamic
client reconnection for resilient inter-primal communication.

### Added

- **`SelfKnowledge::from_reader()`** — DI-friendly constructor accepting env reader closure
- **`infant_bootstrap_with_config_and_reader()`** — Full DI bootstrap (config + env reader)
- **`check_integrations_with_reader()`** — DI-friendly health integration checks
- **`start_uds_listener_at()`** — Explicit-path UDS listener (bypasses env lookup)
- **`cleanup_socket_at()`** — Explicit-path UDS socket cleanup
- **`AnchorManager::reconnect()`** — Hot-swap anchoring client via capability discovery
- **`EventHandler::reconnect()`** — Hot-swap session events client via capability discovery
- **`try_once()` helper** — Compile-time safe first-attempt for `with_resilience()`

### Changed

- **`AnchorManager::anchoring_client`** → `parking_lot::RwLock<Arc<dyn AnchoringClient>>`
  for dynamic client replacement during reconnection
- **`EventHandler::session_client`** → `parking_lot::RwLock<Arc<dyn SessionEventsClient>>`
  for dynamic client replacement during reconnection
- **`with_resilience()`** refactored to eliminate `unwrap()` and `#[allow(clippy::unwrap_used)]`
  via separate first-attempt handling with `try_once()` helper
- **`resolve_socket_path()`** now delegates to `resolve_socket_path_with()` internally

### Removed

- **All `unsafe { std::env::set_var }` / `remove_var`** from `primal_info.rs`, `bootstrap.rs`,
  `health.rs`, `uds.rs` test modules — replaced by DI reader injection
- **All `#[serial_test::serial]`** from refactored test modules — tests now thread-safe
- **8 redundant env-based tests** in `uds.rs` — consolidated into DI-based equivalents

### Metrics

- 933 tests (was 941), 0 failures, 0 clippy warnings, 0 doc warnings
- 0 unsafe blocks in tests or production (was ~20 unsafe env mutations in tests)
- 0 `#[serial]` attributes in refactored modules (was ~15)
- Net -197 LOC (333 added, 530 removed — cleaner, more robust code)

## [0.7.13] - 2026-03-16

### Niche Architecture + Resilience + Cross-Spring Absorption

Full niche compliance with biomeOS deploy graph and capability registry.
Resilience patterns for trio partner IPC. DI socket resolution for safe
parallel tests. Error enum hardening across entire workspace.

### Added

- **`niche.rs` self-knowledge module** — 21 capabilities, 8 consumed capabilities,
  4 dependencies, `operation_dependencies()`, `cost_estimates()`, `semantic_mappings()`
  for biomeOS/Neural API integration
- **`primal_names.rs`** — centralized external primal identifiers (8 primals)
  and environment variable constants (groundSpring V106 / wetSpring V119 pattern)
- **`config/capability_registry.toml`** — biomeOS-compatible capability registry
  with all 21 methods across 8 domains
- **`graphs/sweetgrass_deploy.toml`** — BYOB deploy graph with dependency ordering
- **UniBin subcommands** — `sweetgrass capabilities` (offline dump) and
  `sweetgrass socket` (print resolved socket path)
- **`SocketConfig` DI pattern** — `resolve_socket_path_with(config)` for env-free
  socket resolution in tests (airSpring V082 / biomeOS V239 pattern)
- **Resilience module** — `CircuitBreaker` (lock-free atomics), `RetryPolicy`
  (base-2 exponential backoff), `with_resilience()` async helper for trio IPC
- **`ServiceError::Transport`** and **`ServiceError::Discovery`** IPC error variants
- **9 DI-based socket resolution tests** (no `#[serial]`, no `unsafe`)

### Changed

- **`#[non_exhaustive]`** added to all 10 error enums across workspace
- **`capability.list`** delegates to `niche.rs` single source of truth; response
  now includes `consumed_capabilities` and `cost_estimates`
- **UDS module** uses `primal_names::env_vars` constants instead of string literals

### Metrics

- 941 tests (was 903), 0 failures, 0 clippy warnings, 0 doc warnings
- 3 new modules: `niche`, `primal_names`, `resilience`
- 4 UniBin subcommands (was 2)
- 2 biomeOS config files (was 0)

## [0.7.12] - 2026-03-15

### Edition 2024 Migration + Spring Absorption + Chaos Tests

Edition 2024 migration with MSRV 1.87. Let-chains for idiomatic pattern matching.
Unsafe env var handling in tests properly wrapped per Edition 2024 semantics.
Capability descriptors evolved with dependency/cost metadata per airSpring niche pattern.
11 chaos/fault tests for attribution weight calculations. Remaining hardcoded
storage paths extracted to identity constants.

### Changed

- **Edition 2024 + MSRV 1.87** — Workspace edition evolved from 2021 to 2024,
  resolver from 2 to 3, `rust-version = "1.87"` set
- **Let-chains adoption** — 8 collapsible `if let` patterns modernized across
  factory/attribution, store/filter, store/indexes, query/provo, query/traversal,
  store-postgres, store-redb, store-sled, service/uds
- **Test env var safety** — All `set_var`/`remove_var` in tests wrapped in
  `unsafe { }` blocks. Production crates use `cfg_attr(not(test), forbid(unsafe_code))`
  with `cfg_attr(test, deny(unsafe_code))` to allow test opt-out
- **`capability.list` evolved** — Now returns `protocol`, `transport`, and
  per-operation `operations` metadata with `depends_on` and `cost` hints
  (per airSpring niche architecture pattern)
- **`#[expect(reason)]`** adopted for bench lint suppressions (self-cleaning)
- **Hardcoded paths eliminated** — `DEFAULT_REDB_PATH`, `DEFAULT_SLED_PATH`
  constants in `identity` module replace inline `"./data/sweetgrass.redb"` and
  `"./data/sweetgrass"` in factory

### Added

- **11 chaos/fault tests** for attribution: zero-weight config, extreme decay
  factors (0.0, 1.0), zero min_share, max_depth=0, empty contributors,
  zero-share normalize, zero/large reward values, 100 contributors, 20-deep
  derivation chain
- **`identity::DEFAULT_REDB_PATH`** — `"./data/sweetgrass.redb"`
- **`identity::DEFAULT_SLED_PATH`** — `"./data/sweetgrass"`

### Metrics

- 903 tests (was 892), 0 failures, 0 unsafe in production, 0 clippy warnings
- Max file: 808 lines (limit: 1000)
- Edition 2024, MSRV 1.87, resolver 3

---

## [0.7.11] - 2026-03-15

### JSON-RPC 2.0 Spec Compliance + Deep Debt + Coverage Push

Full JSON-RPC 2.0 spec compliance with batch request and notification support.
Hardcoded magic strings extracted to named identity constants. Property-based
testing with proptest. Significant coverage push across health, memory store,
and capability handlers. Smart test refactoring to maintain the 1000-line limit.

### Added

- **JSON-RPC 2.0 batch requests** — Array of requests returns array of responses
  (spec Section 6). Empty batch returns `Invalid Request` error
- **JSON-RPC 2.0 notifications** — Absent `id` field = notification, server returns
  no response. `id: null` correctly treated as valid request (not notification).
  All-notification batches return `204 No Content`
- **`identity::UNKNOWN_AGENT_DID`** — Named constant replacing `"did:key:unknown"`
- **`identity::MIME_MERKLE_ROOT`** — Named constant for `"application/x-merkle-root"`
- **`identity::MIME_OCTET_STREAM`** — Named constant for `"application/octet-stream"`
- **`identity::DEFAULT_STORAGE_BACKEND`** — Named constant for `"memory"`
- **`DEFAULT_DB_PATH`** constants in redb and sled crates
- **6 proptest strategies** — `BraidId`, `ContentHash`, `Did` roundtrips, hex
  encode/decode, Braid builder invariants, Arc clone equality
- **4 capability.list tests** — Domain grouping, method count, expected domains
- **8 health handler tests** — Error paths, `PrimalStatus`, integration status
- **18 MemoryStore tests** — Batch ops, edge cases, error paths, indexing

### Changed

- **`handle_jsonrpc` returns `Response`** — Supports single, batch, and notification
  semantics with appropriate HTTP status codes
- **`JsonRpcResponse` now `Serialize + Deserialize`** — `jsonrpc` field evolved from
  `&'static str` to `Cow<'static, str>` for deserialization support
- **UDS transport uses `process_single`** — Notification-aware, no response written
  for notification requests
- **`jsonrpc/tests.rs` smart-refactored** — 1053→768 LOC + `tests_protocol.rs` 302 LOC

### Metrics

- 892 tests (was 847), 0 failures, 0 unsafe, 0 clippy warnings
- 112 .rs files, 34,445 LOC total
- Max file: 804 lines (limit: 1000)

---

## [0.7.10] - 2026-03-15

### Typed Error Evolution + Lint Hardening + Platform-Agnostic IPC

Comprehensive typed error migration replacing all `Result<_, String>` with
dedicated error enums. Workspace lints evolved from `allow` to `warn` for
`missing_errors_doc` and `missing_const_for_fn`, with all resulting warnings
resolved across the full workspace. UDS paths made platform-agnostic.
Placeholder signature renamed for clarity.

### Changed

- **`hex_decode_strict()` → typed `HexDecodeError`** — `OddLength(usize)` and
  `InvalidChar { position }` replace opaque `String` errors. `DecodeError::Hex`
  now wraps `HexDecodeError` via `#[from]`
- **`SelfKnowledge::from_env()` → typed `BootstrapEnvError`** —
  `InvalidPort { var_name, value }` replaces `String`. `BootstrapError::SelfKnowledge`
  wraps via `#[from]`, call sites simplified to `?`
- **`http_health_check()` → typed `HealthCheckError`** — `Io` and `Unhealthy`
  variants replace `String` in the UniBin status subcommand
- **UDS paths platform-agnostic** — Fallback resolution uses `std::env::temp_dir()`
  instead of hardcoded `/tmp`, correct on macOS/NixOS/non-standard layouts
- **`BraidFactory::sign()` → `sign_placeholder()`** — Name communicates intent;
  doc comment directs to capability-based signing discovery
- **Workspace lints evolved** — `missing_const_for_fn` and `missing_errors_doc`
  promoted from `allow` to `warn`; ~40 resulting warnings resolved
- **`config/tests.rs` flattened** — Redundant inner `mod tests` wrapper removed
  (was triggering `module_inception`)
- **`doc_markdown` cleanup** — Backticked identifiers in doc comments across
  integration, postgres, service, and benchmark crates
- **`const fn` evolution** — ~20 functions marked `const` across query,
  compression, integration, and service crates

### Added

- **`HexDecodeError`** — Typed error in `sweet-grass-core::hash`, exported from lib
- **`BootstrapEnvError`** — Typed error in `sweet-grass-core::primal_info`, exported
- **`HealthCheckError`** — Typed error in UniBin binary
- **`# Errors` doc sections** — Added to all public `Result`-returning functions
  across query, compression, and service crates

### Metrics

```
Version:        0.7.10
Tests:          847 passing (was 857)
Region coverage: 91% (cargo llvm-cov)
Line coverage:  89% (cargo llvm-cov)
Clippy:         0 warnings (pedantic + nursery + missing_errors_doc + missing_const_for_fn)
Max file:       830 lines (limit: 1000)
TODOs:          0 in source
Unsafe:         0 (forbidden)
JSON-RPC:       21 methods
Source files:   111 .rs files
```

---

