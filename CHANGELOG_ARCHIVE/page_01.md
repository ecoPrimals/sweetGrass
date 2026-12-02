# CHANGELOG ARCHIVE — page 1 of 4

# Changelog

All notable changes to SweetGrass will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Wave 157k Deep Interstadial — rootPulse + Deep Debt Sweep

#### Added
- **rootPulse trio step handlers (P2 #10)** — `rootpulse.attribute` creates
  provenance attribution braids from the `rootpulse_commit` graph executor
  (ledger_ref + cas_ref + build metadata). `rootpulse.query` queries rootPulse
  braids by wave, target, primal, graph name. `braid.attribute` wire-name alias
  routes graph operation to handler.
- **13 rootPulse tests** — full attribution, minimal/null inputs, deterministic
  hashing, alias routing, multi-filter queries, limit enforcement, metadata
  round-trip.
- **49 coverage tests** — `braid_verify.rs` (21 tests, 33.8%→97.2%),
  `backend.rs` (8 tests, 63.6%→93.4%), `server/mod.rs` (health, convergence,
  store errors — 57.6%→86.3%).

#### Changed
- **Registry: 48→50 methods** across niche CAPABILITIES, dispatch table, and
  `capability_registry.toml` — all three sources in sync.
- **3 hardcoded timeouts → env-configurable** — `SWEETGRASS_LEDGER_TIMEOUT_MS`,
  `SWEETGRASS_ANNOUNCE_TIMEOUT_MS`, `SWEETGRASS_PROBE_TIMEOUT_MS`. Operators
  can tune without recompile.
- **Zero-copy graph traversal** — eliminate unnecessary `Braid`/`Activity`
  clones in provenance traversal (move-insert, `entry().or_insert()`).
- **Smart refactoring (3 large files)** — `handlers/jsonrpc/tests.rs`
  (799L→9 domain modules), `uds.rs` (752L→mod+resolution), `btsp/transport.rs`
  (743L→transport+encrypted_stream). All files ≤710L.
- **Clippy pedantic** — 6 `#[must_use]` annotations, 8 formatting diffs resolved.
- **Coverage** — overall 88.09%→89.62% line, 89.26%→90.70% branch.
- **Tests** — 1,684→1,746 (pure Rust, 0 failures).

### Stadial Shift — G72 + Deep Debt (Wave 157g)

#### Added
- **`braid.verify` behavioral tests** — 5 tests covering unsigned braids, content
  integrity format, crypto-down permissive, not-found error, attribution metadata.
  P2 CLOSED.

#### Changed
- **G72 Dependency Pandemic Tier 1** — tokio trimmed from `["full"]` to exact
  features (`rt-multi-thread`, `net`, `io-util`, `sync`, `time`, `signal`, `macros`).
  Removed `axum` macros feature, `tracing-subscriber` env-filter feature. Excised
  dead `bincode` and `chrono` from `sweet-grass-integration`. 155 unique transitive
  crates (down from ~165).
- **Smart refactoring** — `braid.rs` (959L) split into `braid.rs` (504L) +
  `braid_batch.rs` (268L) + `braid_verify.rs` (218L). Zero production files >800L.

### G68 + Neural API + Vertebrate + braid.verify (Wave 157a–e)

#### Added
- **`braid.verify` atomic method** — P1 SHIPPED. Content integrity + Ed25519
  signature + ledger confirmation in single call. Method #48.
- **`capability.call` handler** — Neural API routing envelope for biomeOS dispatch.
- **`CryptoDelegate::verify`** — Ed25519 verification delegation to crypto provider.

#### Changed
- **G68 platform substrate** — `platform_link()` for cross-platform symlink/hardlink;
  `enforcement_mode()` rename clears sourDough scanner L2 false positive.
- **Vertebrate self-audit** — RPC surface aligned across dispatch table,
  `niche::CAPABILITIES`, and `capability_registry.toml`. MCP tool schemas corrected
  for `provenance.graph` and `braid.query`.

### G66 Transport Abstraction (Wave 156s)

#### Added
- **`TransportEndpoint::platform_default()`** — silicon-agnostic endpoint
  resolution. Unix → UDS, non-Unix → TCP localhost (deterministic port).
- **`TransportEndpoint::from_env_or_default()`** — transport injection from
  `TRANSPORT_ENDPOINT` env var with platform-aware fallback.
- **`TransportListener`** — server-side transport abstraction. `bind()` on a
  `TransportEndpoint`, `accept()` yields `TransportStream`. UDS or TCP
  without `#[cfg]` in the caller.
- **`CryptoDelegate::with_endpoint()`** — G66 constructor for transport-injected
  crypto delegation.

#### Changed
- **`perform_client_handshake`** — now generic `<S: AsyncRead + AsyncWrite + Unpin>`
  instead of `&mut UnixStream`. Works on any transport stream.
- **`CryptoDelegate`** — stores `TransportEndpoint`, uses `connect_transport()`
  instead of raw `tokio::net::UnixStream::connect`. Silicon-agnostic.
- **Zero unconditional Unix imports** in production code — all `#[cfg(unix)]`
  confined to the transport layer (`transport_connect.rs`).

### G65 Protocol Negotiation (Wave 156m)

#### Added
- **G65 protocol negotiation** — single-socket protocol selection replaces C2
  dual-socket. Clients send `PROTOCOLS: tarpc,jsonrpc\n`, server responds with
  `PROTOCOL: tarpc\n`. Backward compatible: existing riboCipher-signalled and
  BTSP clients work unchanged. After negotiation selects tarpc, the connection
  uses length-delimited bincode framing directly on the stream.
- **`protocol_negotiation` module** — `IpcProtocol` enum, wire format parsing,
  `negotiate_server_from_partial` (server-side), `negotiate_client` (client-side),
  `select_protocol` (preference-based selection with JSON-RPC fallback).
- **Peek layer extended** — `DetectedProtocol::ProtocolNegotiation` variant
  triggers on first byte `P` (start of `PROTOCOLS:`), routing to G65 handler.
- **TCP + UDS support** — both transport layers support G65 negotiation.
- 14 new unit tests for protocol negotiation (wire format, round-trip, partial).

#### Changed
- C2 dual-socket remains operational for backward compatibility but G65 is the
  canonical entry point for new clients.

### Cephalization C2 + Backpressure (Wave 156j)

#### Added
- **Dual-socket UDS pattern (C2)** — `tarpc_uds` module serves tarpc binary RPC
  on `sweetgrass.tarpc.sock` alongside JSON-RPC on `sweetgrass.sock`. Sub-ms
  intra-gate composition for same-NUCLEUS primals. Uses `tarpc::serde_transport::unix`
  with length-delimited bincode framing. Socket resolution follows the same
  5-tier fallback as JSON-RPC: `SWEETGRASS_TARPC_SOCKET` → `BIOMEOS_SOCKET_DIR` →
  `XDG_RUNTIME_DIR` → `TMPDIR` → default.
- **`convergence.pressure`** — backpressure signal from convergence lag. Scans
  the braid store, reports depth distribution (backlog_by_depth[0..6]), pressure
  ratio (0.0–1.0), and throttle recommendation. Downstream pipelines (convoy,
  `bulk_braid.py`) use this to gate ingestion rate.
- tarpc trait additions: `convergence_check` and `convergence_pressure` methods
  now available over the binary RPC path as well as JSON-RPC.
- Dispatch table: 45 → 46 methods.

### Convergence + Observability (Wave 156e)

#### Added
- **`convergence.check`** — one-call provenance chain verification. Returns
  stage-by-stage status (CAS → DAG → Spine → Braid → Signed) for a given
  content hash. Trust gate for spring data consumption.
- **`convergence.batch_check`** — batch provenance verification for up to 1,000
  hashes. Returns convergence depth (0–5) and summary counts
  (converged/partial/primordial).
- **`braid.list`** — lightweight braid enumeration for observability and audit.
  Returns summary entries (id, hash, MIME, size, attribution, timestamps,
  anchored/signed status) instead of full braid objects.
- Niche module: added `convergence` domain descriptions, semantic mappings,
  operation dependencies, and cost estimates.
- Dispatch table: 42 → 45 methods.

### Trailer Pattern Alignment (Wave 155u/156b)

#### Changed
- **`braid.batch_commit` concurrent dispatch** — loamSpine commits now fire
  concurrently via `futures::future::join_all` instead of sequential iteration.
  Addresses the 12× throughput divergence (74 files/s → 6 files/s) by
  amortizing UDS RPC serialization across all payloads in parallel.
- **Batch size guard** — both `braid.batch_create` and `braid.batch_commit`
  now reject requests exceeding `MAX_BATCH_SIZE` (5,000) with a JSON-RPC
  `-32602` (Invalid Params) error. Prevents unbounded memory usage on
  large trailer-pattern ingestion runs; callers chunk into ≤5,000 batches.
- **`dispatch_commits` helper** — extracted concurrent commit logic from
  `handle_braid_batch_commit` to stay within clippy's 100-line function limit.

### G31: Batch Provenance Pipeline (Wave 155n)

#### Added
- **`braid.batch_create`** — bulk braid creation with bounded concurrency via
  `put_batch`. Accepts array of braid specs, returns per-item results. Targets
  10× throughput for PDB/dataset ingestion (~3ms/object vs ~30ms sequential).
- **`braid.batch_commit`** — bulk loamSpine commit with `get_batch` retrieval
  and pipelined forwarding. Mixed found/missing handling. Returns per-item
  commit status with `ledger_commit` refs.
- **`BraidId::to_uuid()`** — deterministic UUID v5 derivation for hash-based
  braid IDs. Resolves P2 braid_id→UUID mismatch on `braid.commit`.
- **`DEFAULT_BATCH_CONCURRENCY` re-export** from `sweet-grass-store`.
- **UUID v5 feature** added to workspace `uuid` dependency.
- Dispatch table: 40 → 42 methods.

### Debt Zero: Deep Evolution (Wave 155n+)

#### Changed
- **`braid/types.rs` refactored** — extracted 260-line test module to
  `braid/types_tests.rs`. Production code: 806 → 545 lines.
- **Hardcoded primal names eliminated** — `ledger_client.rs`, `btsp_client.rs`,
  `discovery.rs` now use `primal_names::names::*` constants and
  `primal_names::env_vars::*` instead of string literals.
- **`primal_names::names` module** — canonical lowercase primal identifiers
  (`LOAMSPINE`, `NESTGATE`, `BEARDOG`, `SONGBIRD`) for socket filename
  construction without hardcoding.
- **New env var constants** — `LOAMSPINE_SOCKET`, `BEARDOG_UDS_REQUIRE_BTSP`,
  `BTSP_STRICT_MODE` added to `primal_names::env_vars`.
- **BTSP dead_code consumed** — `ServerHello.version` now validated (protocol
  version mismatch rejected), `server_ephemeral_pub` traced,
  `HandshakeError.error` included in rejection messages. All three
  `#[expect(dead_code)]` annotations removed.
- **BTSP server test isolation** — `resolve_security_socket_default` wrapped
  with `temp_env` to prevent cross-test env pollution.
- **Zero-copy `Arc<str>` evolution** — `Witness` fields (`kind`, `evidence`,
  `encoding`, `algorithm`, `tier`, `context`), `LoamAnchor.spine_id`, and
  `EcoPrimalsAttributes.session_ref` evolved from `String` to `Arc<str>`.
  Eliminates per-clone allocations on every braid copy/serialization path.
- **`#[non_exhaustive]` added** — `TransportEndpoint` and
  `CrossGateTrustEvent` enums now forward-compatible (new variants won't
  break downstream match arms).

## [0.8.0] - 2026-07-29

### Nest Atomic G3: Provenance Trio Wiring (Wave 155i)

#### Added
- **`LedgerClient` module** — JSON-RPC 2.0 client over UDS/TCP for loamSpine
  ledger operations (`braid.commit`, `certificate.verify`). Capability-based
  socket resolution with env override, family-scoped, and standalone fallbacks.
- **`AppState::with_ledger_client()`** — builder method for attaching the ledger
  client to application state.
- **Bootstrap Phase 4c** — automatic loamSpine discovery at startup; graceful
  degradation to local-only mode when unavailable.
- **`braid.commit` → loamSpine forwarding** — payloads are forwarded to
  loamSpine when ledger client is available; response includes `committed` flag
  and `ledger_commit` reference.
- **`anchoring.verify` ledger proof** — cross-primal certificate verification
  via loamSpine; responses include `ledger_verified` status when loamSpine
  confirms anchor proof.

#### Changed
- **`anchoring.verify` doc comment** — updated from "will be wired in v0.8.0"
  to describe the now-active loamSpine ledger verification.

## [0.7.64] - 2026-07-28

### G3 Preparatory: CertificateRef Type (Wave 155d)

#### Added
- **`CertificateRef` structured type** — replaces bare `String` on
  `EcoPrimalsAttributes.certificate`. Carries `id`, `issuing_gate`,
  `sealed`, `minting_authority`, `content_hash` for cross-gate attestation.
- **Backward-compatible deserialization** — plain string `"cert-001"` still
  deserializes into `CertificateRef { id: "cert-001", .. defaults }`.
- **`CertificateRef::cross_gate()`** — constructor for cross-gate attestation
  braids linking to loamSpine certificates with gate + authority context.
- **`CertificateRef::with_sealed()`** — marks ledger-committed status.
- **`CertificateRef::with_content_hash()`** — CAS linkage for nestGate verify.

#### Changed
- **`BraidFactory::certificate_mint`** — now creates `CertificateRef` instead
  of bare `String`. API unchanged (still accepts `impl Into<String>`).

## [0.7.63] - 2026-07-26

### BTSP Client Handshake (Wave 151b)

#### Added
- **`btsp_client` module** — consumer-side BTSP 4-step handshake implementation
  (ClientHello → ServerHello → ChallengeResponse → HandshakeComplete).
  HMAC-SHA256 challenge-response using local `FAMILY_SEED`.
- **`CryptoDelegate` BTSP integration** — when `BEARDOG_UDS_REQUIRE_BTSP=1`,
  performs handshake before sending `crypto.sign` JSON-RPC. Transparent
  fallback to legacy plaintext when strict mode is not active.
- **`btsp_strict_mode_expected()`** — checks `BEARDOG_UDS_REQUIRE_BTSP` or
  `BTSP_STRICT_MODE` env vars.
- **10 new tests** — full roundtrip handshake, rejection handling, family seed
  resolution, HMAC computation, serialization.
- **`hmac` + `getrandom` dependencies** — pure Rust HMAC-SHA256 and secure
  random for ephemeral key generation.

## [0.7.62] - 2026-07-16

### Phase 2: TransportEndpoint Abstraction (Wave 142b)

#### Changed
- **`NestGateClient` evolved** — accepts `TransportEndpoint` (UDS/TCP/mesh_relay)
  instead of raw `PathBuf`. `from_socket_path()` retained for backward compat.
- **`neural_announce` evolved** — `announce_to_neural_api` accepts `&TransportEndpoint`;
  payload now includes structured `endpoint` field. Supports `NEURAL_API_ENDPOINT`
  env var (JSON) for TCP-based neural-api on non-Unix platforms.
- **Health/composition probes platform-agnostic** — no more `#[cfg(unix)]`/`#[cfg(not(unix))]`
  branches in probe logic. All dispatch via `resolve_capability_endpoint` + `try_liveness_probe`.

#### Added
- **`transport_connect::send_jsonrpc`** — transport-agnostic JSON-RPC utility (replaces
  3 duplicated raw UDS implementations).
- **`transport_connect::try_liveness_probe`** — shared liveness probe over any transport.
- **`transport_connect::resolve_capability_endpoint`** — discovery: checks
  `CAPABILITY_{DOMAIN}_ENDPOINT` env (JSON) first, then UDS socket dir fallback.
- **`transport_connect::PROBE_TIMEOUT`** — 3-second shared constant.
- **`NestGateClient::endpoint()`** — exposes structured endpoint for diagnostics.
- **TCP mock tests in neural_announce** — verifies platform-agnostic announce path.

#### Removed
- **`deny.toml` Zlib license** — removed unused allow entry (no deps use Zlib).

## [0.7.61] - 2026-07-07

### Removed — Pure Rust Dogma (Wave 133b)

#### Removed
- **`sweet-grass-store-postgres` crate** — entire crate deleted. PostgreSQL/sqlx
  violated pure Rust dogma: compile-time proc macros that connect to live external
  databases, 130+ transitive dependencies, and the only primal in the ecosystem
  with an external database requirement. `redb` is the sole persistent backend.
- **`sqlx` workspace dependency** — removed from `[workspace.dependencies]`.
  `sqlx`, `sqlx-core`, `sqlx-postgres` now explicitly banned in `deny.toml`.
- **`docker-compose.yml`** — existed only for PostgreSQL dev/test; no longer needed.
- **`DATABASE_URL` env var** — removed from CLI args, `primal_names`, factory config,
  bootstrap docs. Storage requires only `STORAGE_BACKEND` and `STORAGE_PATH`.
- **`StorageConfig` postgres fields** — `database_url`, `pg_max_connections`,
  `pg_min_connections` removed from the config struct.
- **`BraidBackend::Postgres` variant** — removed from enum dispatch.
- **All postgres-related tests** — factory tests, integration test URLs, Docker
  compose instructions removed from docs.

#### Changed
- **`deny.toml` hardened** — `sqlx`, `sqlx-core`, `sqlx-postgres`, `sqlx-sqlite`,
  `sqlx-mysql`, `libsqlite3-sys` all explicitly banned with "pure Rust dogma" rationale.
- **Lockfile reduced** — ~130 fewer transitive dependencies (313 packages, was ~443).
- **`crossbeam-epoch`** — updated 0.9.18 → 0.9.20 (RUSTSEC-2026-0204 fix).
- **Root docs updated** — README, DEVELOPMENT, QUICK_COMMANDS, ROADMAP, ARCHITECTURE
  all purged of PostgreSQL/Docker references.

## [0.7.60] - 2026-06-19

### Deep Debt Resolution + Idiomatic Evolution (Wave 115)

#### Changed
- **`agent.rs` decomposed into module** — 743-line monolith split into
  `agent/mod.rs`, `agent/did.rs`, `agent/agent_type.rs`, `agent/role.rs`,
  `agent/association.rs`, `agent/tests.rs` (public API unchanged)
- **All `sort_by` upgraded to `sort_by_key`** — idiomatic `Reverse()` pattern
  across 6 files (cached discovery, nestgate, redb, memory filter)
- **`partial_cmp(..).unwrap_or(Equal)` → `total_cmp()`** — f64 sorting in
  attribution handlers uses modern `f64::total_cmp` (no panics possible)
- **`map(..).unwrap_or(false)` → `is_ok_and(..)`** — 2 instances in btsp/uds
- **`Duration::from_secs(60)` → `Duration::from_mins(1)`** — 15 instances

#### Added
- **TCP riboCipher coverage tests** — probe (0x00), reject raw JSON-RPC (-32001),
  reject unsignalled (-32002), mito-beacon (0xED), unknown protocol type
- **Neural announce coverage tests** — BIOMEOS_SOCKET_DIR tier, family fallback,
  default family, mock UDS roundtrip, connection refused, EOF handling
- **TCP bind failure test** — `start_tcp_jsonrpc_listener` error path
- **TCP client disconnect test** — graceful handling + reconnect

#### Fixed
- **`cargo fmt` compliance** — trailing comma style in `uds.rs` and analyzer
- **17 clippy pedantic+nursery warnings** — all resolved (zero warnings)
- **Stale ZERO_COPY_OPPORTUNITIES.md** — "NOT IMPLEMENTED" section properly
  marked as fossil record (Phases 1–3 were completed in v0.7.21–v0.7.27)
- **Root docs version drift** — README/CONTEXT/DEVELOPMENT/ROADMAP updated
  from v0.7.57 to v0.7.59 metrics

#### Quality
- 1,658 tests pass, 0 failures (+24 new tests)
- Zero clippy warnings (pedantic + nursery)
- Zero `cargo fmt` diffs
- Zero `cargo doc` warnings
- All files under 795 lines (from 743 max after agent.rs split)

## [0.7.59] - 2026-06-16

### Genetics-Layer Wiring: Mito-Beacon Acceptance (Wave 114)

#### Added
- **Mito-beacon (`0xED`) signal acceptance** — `detect_protocol` now accepts
  both `0xEC` (clear) and `0xED` (mito-obfuscated) riboCipher tiers, reading
  the protocol type byte and routing to the same handlers. This enables ABG
  relay/mesh transport via mito-beacon group membership keys
- **`DetectedProtocol::RiboCipherMito` variant** — captures mito-beacon
  detection distinctly from clear signal for future obfuscation layer support
- **Mito-beacon unit tests** — `ribocipher_mito_probe`, `ribocipher_mito_jsonrpc`,
  `ribocipher_mito_btsp_binary` verify protocol detection
- **Mito-beacon integration tests** — `test_uds_mito_beacon_jsonrpc` and
  `test_uds_mito_beacon_probe` verify end-to-end UDS routing via `0xED` prefix

#### Changed
- UDS and TCP handlers use `|` pattern matching to route both `RiboCipherClear`
  and `RiboCipherMito` through the same dispatch logic
- Error messages updated to reference `[0xEC/0xED, protocol_type]` prefix

#### Tests
- 1,644 tests pass, 0 failures

## [0.7.58] - 2026-06-14

### riboCipher REJECT — Legacy Peek Removal (Wave 113)

#### Changed
- **Unsignalled connections now REJECTED with `-32002`** — connections without
  `[0xEC, protocol_type]` riboCipher prefix are immediately rejected instead
  of falling through to legacy peek detection. Error message directs clients
  to use riboCipher signal prefix per `RIBOCIPHER_TRANSPORT_SIGNAL_STANDARD.md`
- **UDS listener always uses protocol detection** — `start_uds_listener_at`
  now routes ALL connections through `handle_uds_with_autodetect` regardless
  of `btsp_required` flag, since riboCipher is mandatory
- **`DetectedProtocol` simplified** — removed `LengthPrefixedBtsp`,
  `JsonLineBtsp`, `JsonRpc`, `Unknown` variants; only `RiboCipherClear` and
  `Rejected` remain

#### Removed
- **Legacy peek fallback code** — the first-line JSON parsing loop, BTSP
  JSON-line detection, and raw JSON-RPC auto-detection in `detect_protocol`
  are removed. All protocol routing now goes through riboCipher signals
- **`handle_uds_connection_raw_with_first`** — dead code after legacy
  `JsonRpc` variant removal
- **`JSON_FIRST_BYTE` / `MAX_FIRST_LINE` constants** — unused after legacy
  peek removal
- **`ClientHello` import in `peek.rs`** — no longer needed

#### Tests
- All UDS roundtrip, domain, and BTSP integration tests updated to send
  `[0xEC, 0x01]` (NDJSON) or `[0xEC, 0x02]` (BTSP binary) riboCipher prefix
- Added `test_uds_unsignalled_json_rejected` to verify `-32002` rejection
- Legacy auto-detect tests replaced with riboCipher-aware equivalents
- 1,640 tests pass, 0 failures

## [0.7.57] - 2026-06-13

### riboCipher Transport Signal Convergence (Wave 111, Stream 7)

#### Added
- **riboCipher reference implementation in `peek.rs`** — signal detection checks
  for `0xEC` (clear), `0xED` (mito), `0xEE` (nuclear) prefix bytes BEFORE any
  legacy peek logic. This is the canonical pattern for the ecosystem per
  `RIBOCIPHER_TRANSPORT_SIGNAL_STANDARD.md`
- **Tier 1 clear signal routing** — `[0xEC, protocol_type]` decodes and routes
  to the correct handler: probe (0x00), NDJSON JSON-RPC (0x01), BTSP binary
  (0x02), BTSP JSON-line (0x03). Unsupported protocol types return `-32002`
- **Legacy WARN logging** — unsignalled connections (no riboCipher prefix) log
  a `DEPRECATED` warning at WARN level before falling through to legacy peek
  detection. Per deprecation schedule: WARN (111-112) → ERROR (112) →
  REJECT (113) → REMOVE (114)
- **UDS riboCipher handler** — `handle_ribocipher_clear_uds()` routes probe,
  JSON-RPC, BTSP binary, and BTSP JSON-line protocol types on Unix sockets
- **TCP riboCipher handler** — `handle_ribocipher_clear_tcp()` routes probe
  and BTSP types on TCP; raw JSON-RPC (0x01) rejected on TCP per security
  posture (BTSP required)
- **Signal constants and protocol type module** — `RIBOCIPHER_CLEAR` (0xEC),
  `RIBOCIPHER_MITO` (0xED), `RIBOCIPHER_NUCLEAR` (0xEE) constants, plus
  `protocol_type` module with `PROBE`, `NDJSON_JSONRPC`, `BTSP_BINARY`,
  `BTSP_JSONLINE`, `HTTP`, `ENCRYPTED_RESUME`

#### Tests
- 10 new `peek.rs` unit tests: clear signal for all 6 protocol types, mito/
  nuclear unsupported errors, riboCipher-first precedence over legacy
- 2 new `autodetect.rs` integration tests: riboCipher clear JSON-RPC
  end-to-end via live UDS, riboCipher probe response
- 1,647 tests total, 0 clippy warnings

## [0.7.56] - 2026-06-11

### BTSP E2E Readiness + HEALTH-01 Convergence (Wave 109)

#### Added
- **`BEARDOG_SOCKET` in BTSP resolution** — security socket resolution now
  checks `BEARDOG_SOCKET` as tier 2 (after `SECURITY_PROVIDER_SOCKET`,
  before `BIOMEOS_SOCKET_DIR`). Deployments that set `BEARDOG_SOCKET` for
  `crypto.sign` now also get BTSP handshake without needing a separate
  `SECURITY_PROVIDER_SOCKET` env var
- **`"health"` method alias** — bare `{"method":"health"}` now resolves to
  `health.check` via alias table (HEALTH-01 convergence for E2E harnesses)
- **`health.check` enriched** — response now includes `primal` and
  `uptime_secs` fields alongside existing `status`, `version`,
  `store_status`, `braid_count` — aligns with HEALTH-01 probe schema
  `{status, primal, version, uptime_s}`

#### Tests
- `resolve_security_socket_beardog_env` — verifies `BEARDOG_SOCKET` tier 2
  precedence over `BIOMEOS_SOCKET_DIR`
- `test_bare_health_alias` — verifies bare `"health"` dispatches to
  `health.check`
- `test_health_method` enriched — asserts `primal`, `uptime_secs`, `version`
  fields present in `health.check` response

## [0.7.55] - 2026-06-10

### PRIMAL-SOCKET-CLEANUP (Wave 107)

#### Fixed
- **Socket resolution tier 5 fallback** — final-resort socket path now
  resolves to `$TMPDIR/biomeos/sweetgrass.sock` instead of bare
  `$TMPDIR/sweetgrass.sock`. All five tiers consistently land in a
  `biomeos/` subdirectory, eliminating stale `/tmp/sweetgrass.sock` and
  `/tmp/provenance.sock` symlink artifacts
- **Clippy pedantic** — `items_after_statements` in cross-gate test
  (import moved before first statement), `unreadable_literal` in
  contribution test timestamps (added separators), `unwrap_used` in
  transport tests (added `#[expect]` attribute), `doc_markdown` backtick
  for `PostgreSQL` in integration common

#### Changed
- Socket resolution doc updated: tier 5 description now reads
  `$TMPDIR/biomeos/sweetgrass-{family_id}.sock`; notes that all tiers
  use a `biomeos/` subdirectory for `ProtectSystem=strict` compatibility

#### Tests
- Resolution tests `di_temp_fallback` and `di_family_id_in_temp_fallback`
  strengthened with exact path assertions (verify `biomeos/` subdirectory)

## [0.7.54] - 2026-06-08

### Deep Debt Audit + Transport Roundtrip Coverage (Wave 101)

#### Added
- **Transport connect roundtrip tests** — UDS and TCP success-path tests
  with real listeners, plus `Send`/`Unpin` trait assertion tests (4 new)

#### Fixed
- **3 doc warnings** — unresolved `[connect_transport]` link in
  `sweet-grass-core::transport`, unresolved `[TcpListener]` links in
  `server/mod.rs` and `tcp_jsonrpc.rs`

#### Verified (14-category deep debt audit)
- No files over 800 lines (largest: 778L test file)
- Zero `unsafe` code (`#![forbid(unsafe_code)]` on all crate roots)
- Zero `unwrap()`/`expect()` in production code
- Zero `#[allow]` attributes
- Zero `println!`/`eprintln!` in production
- Zero `Box<dyn Error>`, `std::sync::Mutex`, `Rc<`, `async_trait`
- Zero `TODO`/`FIXME`/`HACK` in committed code
- Zero `unimplemented!`/`todo!` in production
- Zero hardcoded primal names (except self-knowledge)
- All mocks gated to `#[cfg(any(test, feature = "test"))]`
- All external deps are pure Rust (zero C/ASM in tree)
- Zero doc warnings
- All companion test files present for production modules

#### Metrics
- Tests: 1,634+ (4 new)
- Zero clippy warnings (pedantic + nursery)
- Zero doc warnings

## [0.7.53] - 2026-06-08

### Transport Endpoint Injection (Wave 100)

#### Added
- **`TransportEndpoint` type** in `sweet-grass-core::transport` —
  wire-compatible with `sourdough_core::TransportEndpoint` (same serde
  tagged JSON: `uds`, `tcp`, `mesh_relay`). Includes `is_local()`,
  `transport_name()`, `Display`, and `parse_transport_endpoint()`.
- **`connect_transport()`** in `sweet-grass-service::transport_connect` —
  returns a `TransportStream` enum (UDS or TCP) implementing `AsyncRead +
  AsyncWrite`. `MeshRelay` returns `Unsupported` until Songbird Phase 2.
- **`TRANSPORT_ENDPOINT` env var** accepted by the service binary. When set
  (JSON string), overrides `--socket`/`--port`. UDS endpoints are resolved
  to `--socket` path. Logged at startup.
- **`TRANSPORT_ENDPOINT` constant** in `primal_names::env_vars`.
- **15 new tests** — wire compatibility with sourdough format, roundtrip
  serde, connection failure modes, display formatting.

#### Verified
- Zero new dependencies added (TransportEndpoint defined locally, wire-compatible)
- `ring` still absent from dep tree
- All existing transport paths (CLI `--socket`, `--port`) continue working

#### Metrics
- Tests: 1,630+ (15 new)
- Zero clippy warnings (pedantic + nursery)

## [0.7.52] - 2026-06-08

### Ring Elimination — ecoBin Cross-Arch Clean (Wave 98)

#### Removed
- **`testcontainers`** — dev-dep that pulled `bollard → rustls → ring`
  (C/ASM crypto). Replaced with external `DATABASE_URL` connection pattern.
- **`testcontainers-modules`** — companion crate, also removed.
- **`postgres_test_url_for_port()`** — dead helper in `sweet-grass-integration`
  that only existed for testcontainers dynamic port.
- **3 `deny.toml` advisory ignores** — `RUSTSEC-2025-{0111,0134,0141}` were
  testcontainers/bollard chain advisories, no longer applicable.
- **`deny.toml` ring/rustls wrappers** — `bollard`, `hyper-rustls`,
  `tokio-rustls`, `rustls-webpki` wrappers removed; ring/rustls are now
  fully denied with zero exceptions.
- **`deny.toml` skip-tree entries** — `testcontainers` and
  `testcontainers-modules` removed from skip-tree.

#### Changed
- **Postgres integration tests** — now connect via `DATABASE_URL` env var
  to an external Postgres instance (Docker Compose, CI service, or manual).
  Tests remain behind `#[cfg(feature = "integration-tests")]`.

#### Verified
- `cargo tree -i ring` — **package not found** (completely absent)
- `cargo tree -i bollard` — **package not found**
- `cargo tree -i rustls` — **package not found**
- Zero C/ASM crypto in entire dep tree (dev + production)
- ecoBin cross-arch compilation unblocked for `aarch64-linux-android`

#### Metrics
- Tests: 1,613+ (2 dead testcontainers tests removed)
- Zero clippy warnings (pedantic + nursery)

## [0.7.51] - 2026-06-05

### Localhost-Only Default Bind (Wave 79b)

#### Changed
- **`--http-address` default** — changed from `0.0.0.0:0` to `127.0.0.1:0`
  per Tower Atomic security posture. External binding is now opt-in via
  explicit `0.0.0.0:PORT` or `--http-address 0.0.0.0:PORT`.
- **`--tarpc-address` default** — changed from `0.0.0.0:0` to `127.0.0.1:0`
  for same reason.
- **`--http-port` shorthand** — now formats as `127.0.0.1:PORT` instead of
  `0.0.0.0:PORT`.
- Zero `0.0.0.0` literals remain in production code or defaults.

#### Metrics
- Tests: 1,615+ (zero failures)
- Zero clippy warnings (pedantic + nursery)

## [0.7.50] - 2026-06-05

### Attribution Braid Testing + Transport Audit (Wave 79)

#### Added
- **Provenance chain scenario test** — end-to-end test simulating
  bearDog→rhizoCrypt→sweetGrass trust flow: Ed25519-signed trust event
  creates braid with correct `wasAttributedTo`, `on_behalf_of` delegation,
  gateway-tier witness, cross-gate metadata, MIME type, and roundtrip
  retrieval via `braid.get`
- **Exhaustive mesh event type test** — validates all 7
  `CrossGateTrustEvent` variants (`key_exchange`, `trust_issuer_registered`,
  `gate_enrollment`, `family_enrollment`, `cross_gate_attestation`,
  `mesh_join`, `mesh_leave`) produce correct PROV-O activity types and MIME
- **Gate-filtered provenance query test** — verifies `QueryFilter` by
  `source_gate` and `mime_type` returns correct braids from trust events

#### Verified
- **Transport compliance** — `--socket` CLI injection works natively,
  TCP is opt-in via `--port`/`SWEETGRASS_PORT`, no `0.0.0.0` default bind,
  UDS path resolved via 5-tier fallback. sweetGrass is Phase 2 ready.
- **Deep debt sweep** — zero hits on TODO/FIXME/HACK, unwrap/expect in
  production, println/eprintln, `Box<dyn Error>`, `std::sync::Mutex`,
  `async_trait`, hardcoded primal names

#### Metrics
- Tests: 1,605+ (3 new provenance chain tests)
- Zero clippy warnings (pedantic + nursery)

## [0.7.49] - 2026-06-05

### Env Var Constant Consolidation (Wave 78c)

#### Changed
- **Centralized env var constants** — 18 new constants added to
  `primal_names::env_vars` replacing bare string literals across the codebase:
  `DISCOVERY_ADDRESS`, `UNIVERSAL_ADAPTER_ADDRESS`, `DISCOVERY_BOOTSTRAP`,
  `PRIMAL_INSTANCE_ID`, `TARPC_PORT`, `REST_PORT`, `PRIMAL_CAPABILITIES`,
  `SWEETGRASS_CONFIG`, `XDG_CONFIG_HOME`, `SWEETGRASS_NAME`,
  `SWEETGRASS_TARPC_LISTEN`, `SWEETGRASS_REST_LISTEN`,
  `SWEETGRASS_DISCOVERY_BOOTSTRAP`, `ECOP_VOCAB_URI`, `ECOP_BASE_URI`,
  `NEURAL_API_SOCKET`, `ECOPRIMALS_FAMILY_ID`, `STORAGE_PATH`,
  `SWEETGRASS_RETRY_MAX`, `SWEETGRASS_RETRY_INITIAL_MS`,
  `SWEETGRASS_RETRY_MAX_MS`, `SWEETGRASS_AGENT_DID`,
  `SWEETGRASS_HTTP_PORT`, `SWEETGRASS_HTTP_ADDRESS`,
  `SWEETGRASS_TARPC_ADDRESS`, `STORAGE_BACKEND`
- **Wired constants** into `state.rs`, `config/mod.rs`, `primal_info.rs`,
  `braid/context.rs`, `discovery/registry.rs`, `resilience/mod.rs`,
  `neural_announce.rs`, `bootstrap.rs`, `nestgate/discovery.rs`
- Zero bare env var strings remain in production code (clap `env = "..."`
  attributes excepted — clap requires string literals)

#### Metrics
- Tests: 1,623 (unchanged)
- Zero clippy warnings (pedantic + nursery)

## [0.7.48] - 2026-06-04

### Zero Hot-Path Env Reads — Factory + Query + Trust (Wave 78b)

#### Changed
- **`BraidFactory` context injection** — new `with_context()` builder wires a
  pre-resolved `BraidContext` into the factory; all 6 `Braid::builder()` calls
  (including `contribution.rs`) now use the factory's context instead of reading
  `ECOP_VOCAB_URI` / `ECOP_BASE_URI` per braid
- **`QueryEngine` vocab threading** — new `with_ecop_vocab()` builder passes
  the snapshotted URI to `ProvoExport`; PROV-O exports no longer read env vars
- **`ProvoExport` env elimination** — new `with_ecop_vocab()` builder and
  `JsonLdDocument::with_ecop_vocab()` constructor avoid runtime `env::var`
- **`trust.event` handler** — builds `BraidContext::with_uris()` from
  `AppState` snapshots instead of `BraidContext::default()`
- **`AppState` constructors** — all three (`new_memory`, `with_store`,
  `with_self_knowledge`) now snapshot a `BraidContext` for the factory and
  thread `ecop_vocab_uri` into the `QueryEngine`

#### Metrics
- Tests: 1,623 (0 new — wiring change, existing tests validate)
- LOC: ~60,650
- Zero `env::var` reads on any hot path (factory, query, trust handler)

## [0.7.47] - 2026-06-04

### AppState Env Snapshots (Wave 78)

#### Changed
- **BTSP env var snapshots** — `security_socket_path` and `family_seed_b64`
  snapshotted into `AppState` at startup; handshake callers use the snapshot
  instead of re-reading `SECURITY_PROVIDER_SOCKET` / `FAMILY_SEED` on every
  connection
- **BraidContext env snapshots** — `ecop_vocab_uri` and `ecop_base_uri`
  snapshotted into `AppState`; `BraidContext::with_uris()` constructor and
  `BraidBuilder::context()` setter avoid per-braid `env::var` reads
- **Listener snapshot consistency** — `uds.rs` and `tcp_jsonrpc.rs` use
  `state.btsp_required` instead of re-calling `is_btsp_required()`
- **`AppState::new_memory()` snapshot parity** — now snapshots `btsp_required`
  like production constructors (fixed integration test hang where BTSP-enabled
  test ran raw JSON-RPC path)

#### Added
- 5 new `trust.event` behavioral tests — key exchange weaving, mesh join,
  gateway witness, deterministic hash, roundtrip via `braid.get`
- `BraidContext::with_uris()` — DI-friendly constructor from pre-resolved URIs
- `BraidBuilder::context()` — fluent setter to skip `BraidContext::default()`

#### Metrics
- 209 source files, 60,624 LOC, 1,623 tests, 40 methods

## [0.7.46] - 2026-06-04

### Cross-Gate Trust Weaving (Wave 77)

#### Added
- **`trust.event` JSON-RPC method** — auto-weaves a cross-gate braid from a
  trust event payload. Maps `CrossGateTrustEvent` → `ActivityType`, wires
  `origin_agent` as `wasAttributedTo` with `target_agent` delegation,
  builds gateway-tier `Witness` from Ed25519 signature, sets `source_gate`
  and `cross_gate` metadata, uses `MIME_TRUST_EVENT`.
- **`CrossGateTrustEvent::to_activity_type()`** — exhaustive mapping of all
  7 trust events to PROV-O activity types.
- **`CrossGateAttribution` helpers** — `gate_context()`, `to_activity()`,
  `content_hash_seed()` methods.
- **`MeshJoin` + `MeshLeave` activity types** — added to `ActivityType`.
- **`BraidBuilder::source_gate()` + `BraidBuilder::witness()`** — fluent
  setters.
- **`MIME_TRUST_EVENT`** constant.
- **MCP tool entry** — `trust.event` in `tools.list`.
- 5 core unit tests (activity mapping, gate context, hash seed, delegation).

#### Changed
- **Dead config cleanup** — `StorageBackend::Oxigraph`/`::File` replaced
  with `Redb`/`NestGate`; dead `QueryConfig` flags removed.
- **`mcp_tools()` extracted** from `handle_tools_list` to fix
  `too_many_lines` clippy warning.

#### Metrics
- Tests: 1,607 pass, 0 failures
- Source files: 209 (60,377 LOC), 40 methods
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.45] - 2026-06-03

### Cross-Gate Attribution + Deep Debt (Wave 76)

#### Added
- **Cross-gate attribution schema** — `CrossGateAttribution` struct
  (`origin_gate`, `target_gate`, `trust_event`, `origin_agent`,
  `target_agent`, `family_id`); `CrossGateTrustEvent` enum (7 variants).
- **`source_gate` on `EcoPrimalsAttributes`** — first-class gate identity.
- **`cross_gate` on `BraidMetadata`** — typed cross-gate context.
- **Cross-gate activity types** — `KeyExchange`, `TrustEstablishment`,
  `GateEnrollment`, `CrossGateAttestation` on `ActivityType`.
- **Witness tier constants** — `WITNESS_TIER_GATEWAY`, `WITNESS_TIER_ANCHOR`,
  `WITNESS_TIER_EXTERNAL`; `Witness::from_gateway_ed25519()` constructor.
- **`source_gate` query filter** — across all 4 store backends.
- **PROV-O export** — `sourceGate`, `crossGateAttribution` terms in JSON-LD.
- 5 cross-gate integration tests, 3 PROV-O export tests.

#### Changed
- **Bincode safety** — removed `skip_serializing_if` from 28 fields on tarpc
  types (Activity, ActivityEcoPrimals, ActivityMetadata, UsedEntity,
  AgentAssociation, Agent, PrivacyMetadata). `#[serde(default)]` only.
- **AppState snapshots** — `capability.list` uses `state.tcp_transport_active`
  and `state.btsp_required`; `server::from_app_state` uses
  `state.tarpc_max_concurrent`. No more hot-path `env::var` reads.
- **`jsonrpc/mod.rs` split** — dispatch table to `registry.rs` (241 lines),
  lifecycle/auth handlers to `lifecycle.rs` (92 lines). mod.rs: 786 → 466.
- **CLI hygiene** — `eprintln!` replaced with `writeln!(stderr)`.

#### Metrics
- Tests: 1,602 pass, 0 failures
- Source files: 208 (60,070 LOC), 40 methods
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.44] - 2026-06-02

### PROV-O Schema Completeness + Privacy Edge Cases + Store Parity (Wave 69)

#### Added
- **PROV-O schema** — `invalidated_at_time: Option<Timestamp>`,
  `alternate_of: Vec<EntityReference>` on `Braid`; fluent builder setters.
- **PROV-O export** — `wasDerivedFrom`/`used` URIs fixed to `urn:braid:`;
  `prov:actedOnBehalfOf` delegation; `BraidType` mapped to PROV `@type`;
  `invalidatedAtTime`/`alternateOf` in JSON-LD context.
- **Privacy edge tests** — 8 tests covering all 5 visibility levels.
- **NestGate convergence** — `get_all_by_hash` override for parity.

#### Changed
- **Bincode fix** — removed `skip_serializing_if` on new Braid fields.

#### Metrics
- Tests: 1,588 pass, 0 failures
- Source files: 195 (57,176 LOC), 39 methods
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.43] - 2026-06-02

### Content Convergence + Privacy Integration + Health Probes (Wave 67d)

#### Added
- **redb content convergence** — `BY_HASH` evolved to `MultimapTableDefinition`
  (1:many); `get_all_by_hash` returns all braids sharing a content hash;
  `remove_indexes` targets individual braid entries.
- **postgres content convergence** — `get_all_by_hash` override with `fetch_all`
  on non-unique `data_hash` index.
- **`PrivacyMetadata` in braids** — `BraidMetadata.privacy` field,
  `BraidBuilder::privacy()` setter, `braid.create` accepts `privacy` param;
  `braid.get` enforces Public/Authenticated/Private/Encrypted access via
  caller DID and `has_access()`.
- **`health_detailed` live probes** — `check_integrations()` probes
  `security.sock`, `provenance.sock`, `discovery.sock`, `compute.sock` via
  async `health.liveness` JSON-RPC with timeout; real `connected` / `error`
  status.

#### Changed
- **`PrivacyLevel` serde** — `#[serde(rename_all = "snake_case")]`.
- **`PrivacyMetadata` serde** — `#[serde(default)]` for partial JSON
  deserialization.

#### Metrics
- Tests: 1,573 pass, 0 failures
- Source files: 56,673 LOC, 39 methods
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.42] - 2026-06-02

### Deep Evolution: Stub Elimination + Error Chains + Store Parity (Wave 67c)

#### Added
- **`BraidBuilder::generated_at_time`** — fluent `const fn` setter for
  deterministic timestamps in replay/backfill scenarios.
- **`lifecycle.status` enriched** — returns `uptime_secs`, `started_at`,
  `store_backend`, `method_count`, `capabilities_count`.
- **5 new `record_provenance` tests** — with vertices, empty vertices,
  vertex without agent, minimal params, pipeline merkle root verification.

#### Changed
- **tarpc `verify_anchor`** — retrieves full braid, checks witness signature;
  returns `"signed"` or `"unanchored"` with `data_hash` and `generated_at_time`
  (was `"pending_integration"` stub).
- **`attribution.witness`** — persists attestation braids via `Braid::builder()`;
  `witness_braid_id` returned in response.
- **`attribution.chain`** — accepts optional `{ config: { max_depth, decay_factor } }`;
  `QueryEngine::attribution_chain_with_config()` merges overrides with defaults.
- **`DispatchError` error chains** — new `source_detail: Option<String>` field
  captures alternate-formatted error chains; propagated to JSON-RPC error `data`.
- **NestGate filter parity** — `source_primal` and `niche` filters in
  `matches_filter()`; `count()` fast-path updated; mirrors memory backend.

#### Metrics
- Tests: 1,571 pass, 0 failures
- Source files: 56,356 LOC, 39 methods
- Clippy: 0 warnings (pedantic + nursery)

