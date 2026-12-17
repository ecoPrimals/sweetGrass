## [0.7.41] - 2026-06-02

### Provenance Trio Wiring + Anchor Verify Evolution (Wave 67b)

#### Added
- **`contribution.record_provenance` handler** — accepts provenance chain events
  from rhizoCrypt `ProvenanceNotifier`; creates per-vertex attribution braids
  with session reference, event type, and agent DID.
- **39 registered capability methods** (was 38) — `contribution.record_provenance`
  added to niche, operation_dependencies, MCP tools.list, and dispatch table.

#### Changed
- **`pipeline.attribute` wired** — `dehydration_merkle_root` computed as SHA-256
  of braid IDs; `commit_ref` generated as
  `sweetgrass:pipeline:{session}:{root_prefix}` (was empty strings).
- **`anchoring.verify` evolved** — inspects witness signature status; returns
  `"signed"` or `"unanchored"` with `data_hash` and `generated_at_time`
  (was `"pending_integration"` stub).
- **`braid.create` wire format** — verified compatible with projectNUCLEUS
  `trio.rs` (`data_hash`, `name`, `mime_type`, `description`, `size`).

#### Metrics
- Tests: 1,565 pass, 0 failures
- Source files: 56,018 LOC, 39 methods
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.40] - 2026-06-01

### Type Safety + Handler Env Isolation (Wave 67)

#### Added
- **`Timestamp` newtype** — evolved from `type Timestamp = u64` to
  `struct Timestamp(u64)` with `#[serde(transparent)]`; `now()`, `new()`,
  `ZERO`, `nanos()` API; prevents unit confusion across 25+ usage sites
  in 6 crates.

#### Changed
- **Composition handler env isolation** — `probe_capability()` reads
  `AppState.socket_dir` snapshotted at construction (not `std::env::var`
  per request).
- **Health handler env isolation** — `check_integrations()` reads
  `AppState.discovery_address` snapshotted at construction.
- **Test-only function gating** — `resolve_socket_dir()`,
  `probe_capability_with_reader()`, `discover_capability_socket_with_reader()`
  moved to `#[cfg(test)]`.

#### Metrics
- Tests: 1,565 pass, 0 failures
- Source files: 55,825 LOC, 38 methods
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.39] - 2026-05-29

### `braid.anchor` Method (Wave 60)

New upstream target for `rootpulse.branch` signal graphs. Anchors a braid
to a DAG branch point so provenance is established at branch creation
time, not just at commit time.

#### Added
- **`braid.anchor`** — accepts `braid_id` + `branch_id`, computes
  branch-scoped anchor preimage, signs via Tower/BearDog `crypto.sign`.
  Returns `anchored_at_branch: true`, `content_hash`, and optional
  `witness` (Ed25519).
- Registered in dispatch table, `niche.rs` capabilities, operation
  dependencies (cost: medium, depends on `braid.create`), semantic
  mapping, and `capability_registry.toml`.

### DH-1: `/tmp` Hardcoding Cleanup (Wave 60)

Zero hardcoded `/tmp` writes in production code — all socket fallback
paths now use `std::env::temp_dir()` (respects `$TMPDIR`) under a
`biomeos/` namespace. Enables `ProtectSystem=strict` on VPS deployments.

#### Changed
- **`DEFAULT_SOCKET_DIR` removed** — replaced with `default_socket_dir()`
  function that returns `{temp_dir}/biomeos`.
- **UDS socket fallback** — final-tier path changed from bare
  `{temp_dir}/sweetgrass.sock` to `{temp_dir}/biomeos/sweetgrass.sock`.
- **NestGate discovery** — fallback uses `default_socket_dir()`.
- **Composition health probes** — fallback uses `default_socket_dir()`.
- **Doc comments** — all socket resolution docs updated to reflect
  `$TMPDIR`-respecting paths.
- **Test assertions** — updated from hardcoded `/tmp/biomeos` to
  `std::env::temp_dir().join("biomeos")`.

### Deep Debt Audit (May 29, 2026)

#### Structural
- **`braid.anchor` response enriched**: Added `anchor_preimage` field
  (branch-scoped sha256 hash) so callers can verify branch binding
  without requiring a crypto witness.
- **Stale `async_trait` comments cleaned**: Removed references to
  `#[async_trait]` in `backend.rs` and `store/traits/mod.rs` (RPITIT
  has been native since v0.7.30).

#### Deep Debt Audit Result (zero production findings)
- 0 `unsafe` blocks, 0 `#[allow]`, 0 TODO/FIXME/HACK, 0 `println!`/`eprintln!`
  in production (CLI pre-logger `eprintln!` is intentional), 0 production
  `unwrap()`/`expect()`, 0 `std::sync::Mutex`, 0 `Box<dyn Error>`,
  0 `async_trait`, 0 missing SPDX, 0 `Rc<`, 0 commented-out code,
  0 hardcoded `/tmp` (DH-1 clean), 0 hardcoded primal addresses.
- 1 production CLI `eprintln!` retained (pre-logger, correct UX).
- 1 `/etc/hostname` fallback retained (pure-Rust, intentional).

#### Metrics
- Tests: 1,565 pass (+5), 0 failures
- Source files: 194 `.rs` (55,742 LOC), max 763 lines
- Methods: 38 (12 domains + 10 wire aliases)
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.38] - 2026-05-23

### Neural API `primal.announce` (Wave 43)

Self-registration with biomeOS's Neural API routing layer on startup.
Enables adaptive `capability.call` routing for provenance/attribution/braid
operations with cost-aware scoring.

#### Added
- **`neural_announce.rs`** — `announce_to_neural_api()` sends `primal.announce`
  JSON-RPC to biomeOS neural-api socket after UDS listener is ready.
- **Neural-api socket resolution** — tiered lookup: `$NEURAL_API_SOCKET` →
  `$XDG_RUNTIME_DIR/biomeos/neural-api-{family}.sock` →
  `/tmp/biomeos/neural-api-{family}.sock`.
- **Wire payload** per `WAVE42_NEURAL_API_DEPLOYMENT_GUIDE.md`:
  - `capabilities`: `["provenance", "attribution", "braid"]`
  - `methods`: all 37 registered IPC methods
  - `signal_tiers`: `["nest"]`
  - `cost_hints`: provenance 10.0, attribution 8.0, braid 12.0
  - `latency_estimates`: provenance 15ms, attribution 10ms, braid 20ms
  - `pid`, `socket`, `version` fields populated
- **Graceful degradation** — standalone mode when biomeOS unavailable.
- **7 tests** for payload structure, socket resolution, and degradation.

#### Metrics
- Tests: 1,560 pass (+7), 0 failures
- Source files: 194 `.rs` (55,496 LOC)
- Clippy: 0 warnings (pedantic + nursery)

### Deep Debt Cleanup (May 19, 2026)

#### Structural
- **`uds.rs` refactored**: Extracted socket lifecycle management (PID files,
  capability symlinks, cleanup) to `uds/lifecycle.rs` (124 lines).
  `uds.rs` reduced from 779 → 674 lines, well below 800L threshold.
- **redb path inconsistency fixed**: `sweet-grass-store-redb::DEFAULT_DB_PATH`
  aligned to `./data/sweetgrass.redb` (was `./sweetgrass_redb`), matching
  `sweet-grass-core::identity::DEFAULT_REDB_PATH`.

#### Deep Debt Audit Result (zero production findings)
- 0 `unsafe` blocks, 0 `#[allow]`, 0 TODO/FIXME/HACK, 0 `println!`/`eprintln!`
  in production, 0 production `unwrap()`/`expect()`, 0 `std::sync::Mutex`,
  0 `Box<dyn Error>`, 0 `async_trait`, 0 missing SPDX, 0 `Rc<`,
  0 hardcoded paths without env fallback.

#### Metrics
- Tests: 1,553 pass, 0 failures
- Source files: 193 `.rs` (55,184 LOC), max 674 lines
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.37] - 2026-05-18

### Stale Socket Hygiene (May 18, 2026)

Resolves sweetGrass items from the primalSpring stale socket detection
audit. All core hygiene was already present; this adds PID file support
for instant liveness checks.

#### Socket Lifecycle (already present, confirmed)
- **`unlink()` before `bind()`** — stale socket removed before binding
  (has been present since v0.5.x)
- **Graceful shutdown cleanup** — socket + capability symlink removed on
  SIGINT/SIGTERM via `cleanup_socket_at`
- **Capability symlink** — `provenance.sock` → `sweetgrass.sock` with
  stale replacement on startup

#### New: PID File Support
- **`sweetgrass.pid`** written alongside socket on startup, removed on
  shutdown. Consumers can `kill(pid, 0)` for 0ms liveness checks
  instead of 100ms connect-probe overhead.
- Stale PID file removed on startup alongside stale socket.
- 4 new tests for PID file write, cleanup, derivation, and full
  lifecycle (socket + symlink + PID).

#### Metrics
- Tests: 1,553 pass, 0 failures (+4 PID file tests)
- Source files: 192 `.rs` (55,164 LOC)
- Clippy: 0 warnings (pedantic + nursery)

## [0.7.36] - 2026-05-17

### Stadial Gate: Wave 22 Hardening (May 17, 2026)

Resolves all sweetGrass items from the primalSpring Wave 22 stadial gate
audit. Closes composition Gap 7 (HIGH), aligns manifest, hardens security.

#### Security
- **TCP BTSP enforcement (Gap 7 HIGH)** — raw JSON-RPC on TCP is now
  rejected with `-32001` when `FAMILY_ID` is set. BTSP handshake is
  mandatory on TCP. UDS remains open for unauthenticated local access.
  Dead code (`handle_tcp_connection_raw_with_first`) removed.
- **deny.toml** — added `aws-lc-sys` and `aws-lc-rs` bans per stadial
  security standard.

#### Discovery
- **`capabilities.list`** — added `count` field, `btsp` capabilities
  block (`supported`, `required`, `capabilities: ["chacha20-poly1305", "null"]`),
  and dynamic `transport` (includes `tcp` when `SWEETGRASS_PORT` is set).

#### Deployment
- **Manifest aligned** — `genomeBin/manifest.toml` updated from `0.7.3`
  to `0.7.36` with `seed_fingerprint` and expanded capabilities list.
- **Degradation docs** — documented what happens when sweetGrass is down
  and downstream dependents table in CONTEXT.md.

#### Metrics
- Tests: 1,549 pass, 0 failures
- Source files: 191 `.rs` (55,049 LOC)
- Clippy: 0 warnings (pedantic + nursery)
- Methods: 37 canonical + 10 aliases = 47 accessible wire names

## [0.7.35] - 2026-05-13

### Wire-Name Reconciliation: GAP-36 Alias Resolution (May 13, 2026)

Resolves the GAP-36 composition gap from the primalSpring glacial debt
escalation audit. Downstream springs and integration guides reference
method names that diverge from canonical wire names — these were returning
`-32601 Method not found`, reported as "empty socket" responses.

#### Added
- **Wire-name alias table** (10 aliases) — transparent resolution of
  downstream method names to canonical handlers:
  - `braid.attribution.create` → `braid.create`
  - `attribution.create_braid` → `braid.create`
  - `provenance.create_braid` → `braid.create`
  - `attribution.braid` → `braid.create`
  - `attribution.add_contribution` → `contribution.record`
  - `attribution.calculate` → `attribution.calculate_rewards`
  - `attribution.seal` → `braid.commit`
  - `attribution.export_prov` → `provenance.export_provo`
  - `provenance.lineage` → `attribution.chain`
  - `attribution.anchor` → `anchoring.anchor`
- **`lifecycle.status` handler** — returns running state, primal name,
  version, and gate mode. Classified public in the JH-0 method gate.
  Fixes missing handler for a method already in the public whitelist.
- 6 new tests (alias resolution table, 3 alias dispatch, lifecycle)

#### Metrics
- Tests: 1,549 pass, 0 failures
- Source files: 191 `.rs` (55,062 LOC)
- Clippy: 0 warnings (pedantic + nursery)
- Methods: 37 canonical + 10 aliases = 47 accessible wire names

## [0.7.34] - 2026-05-11

### Composition Readiness: Provenance Trio Pipeline Validation (May 11, 2026)

Validates the full composition path for the provenance trio pipeline
(rhizoCrypt -> loamSpine -> sweetGrass) and skunkBat JH-5 Phase 3 audit
forwarding chain. Addresses primalSpring full stadial gate audit.

#### Added
- **Flattened convenience fields on `braid.create`** — `name`, `description`,
  `tags`, `source_session`, `source_merkle_root` accepted as top-level params
  and merged into `BraidMetadata`. Structured `metadata` takes precedence
  when both are present. This fixes the composition gap where provenance trio
  callers sent `name`/`description` as top-level fields (silently ignored).
- 8 composition contract tests validating exact payload shapes from
  `PROVENANCE_TRIO_OPERATIONAL_HANDOFF_MAY2026.md`:
  - Flattened name/description mapping
  - Structured metadata precedence
  - Source session / Merkle root in custom metadata
  - Bare hex hash (no `sha256:` prefix) acceptance
  - Tags propagation
  - NFT seal round-trip (`braid.create` -> `braid.commit`)
  - skunkBat `attribution.witness` with security event payload
  - Full provenance trio pipeline end-to-end

#### Verified
- `urn:braid:` identifier works with both bare hex and `sha256:`-prefixed hashes
- `braid.commit` produces base64 `data_hash_bytes` for loamSpine wire format
- `is_signed()` correctly reports Tower-delegated Ed25519 signature status
- `CryptoDelegate` sign path produces valid `Witness::from_tower_ed25519`
- `compute_signing_hash()` covers id, data_hash, mime, size, agent, timestamp

#### Metrics
- Tests: 1,544 pass, 0 failures (+8 composition contract tests)
- Source files: 191 `.rs` (54,879 LOC), max 764 lines
- Clippy: 0 warnings (pedantic + nursery)
- Deep debt: zero findings across 16 criteria

## [0.7.33] - 2026-05-09

### Later-Term Evolution: Token Extraction, Enriched Auth, Audit Pipeline (May 9, 2026)

Absorbs primalSpring v0.9.25 later-term evolution patterns: token scope validation,
enriched `auth.check` response, and JH-5 Phase 3 audit event forwarding chain.

#### Added
- **`_bearer_token` extraction** — `dispatch_classified()` now extracts `_bearer_token`
  from JSON-RPC params and threads it through the method gate as `CallerContext`.
  Callers attach ionic tokens as `"_bearer_token": "<token>"` in params.
- **`extract_bearer_token()`** — utility to pull token from params `Value`.
- **`caller_context_from_params()`** — builds `CallerContext` with bearer token
  and loopback origin from request params.
- **`attribution.witness`** — JH-5 Phase 3 audit pipeline endpoint. Records
  externally-sourced attestation events in the attribution layer. Pipeline:
  skunkBat `defense.log` -> rhizoCrypt `dag.event.append` -> sweetGrass
  `attribution.witness`. Accepts `hash`, `witness_agent`, `event_type`, `payload`.
- 14 new tests: token extraction (4), enriched auth.check (3), auth.peer_info
  authenticated (1), token-gated dispatch (1), attribution.witness (4), niche
  capability coverage (1).

#### Changed
- **`auth.check` enriched response** — now returns `{ authenticated, verified,
  enforcement, scopes, subject, expires_in }` per primalSpring later-term pattern.
  Fields `verified`, `scopes`, `subject`, `expires_in` are `null` until
  `auth.verify_ionic` (JH-11) is wired.
- **`auth.peer_info`** — now includes `authenticated` field showing token presence.
- Dispatch table: 35 -> 36 methods (+1 `attribution.witness`).
- Niche `CAPABILITIES` and `operation_dependencies()` updated with
  `attribution.witness` and `auth.*` methods.

#### Metrics
- Tests: 1,536 pass, 0 failures (+14 new tests)
- Source files: 191 `.rs` (54,565 LOC), max 764 lines
- Clippy: 0 warnings (pedantic + nursery)
- Deep debt: zero findings across 16 criteria

## [0.7.32] - 2026-05-08

### JH-0 Method Gate Adoption (May 8, 2026)

Adopts the JH-0 pre-dispatch capability gate per `wateringHole/METHOD_GATE_STANDARD.md`
and primalSpring's reference implementation. sweetGrass is now part of the 8/13
primals with JH-0 adoption.

#### Added
- **`method_gate.rs`** — `MethodGate` with `EnforcementMode` (permissive/enforced),
  `CallerContext` (loopback/unix/remote), `PeerCredentials`, `MethodAccessLevel`
  (public/protected), and `classify_method()`. 21 unit tests.
- **`auth.mode`** — returns current enforcement mode (`permissive` or `enforced`).
- **`auth.check`** — returns authentication status and mode.
- **`auth.peer_info`** — returns connection origin and peer credentials.
- **`SWEETGRASS_AUTH_MODE`** env var — `permissive` (default) or `enforced`/`enforce`/`strict`.
- `MethodGate` field on `AppState` — shared across all transports (HTTP, TCP, UDS).
- Pre-dispatch gate wired into `dispatch_classified()` — runs before handler lookup
  on every JSON-RPC call across all transports.
- Public method whitelist: `health.*`, `auth.*`, `identity.get`, `capabilities.list`,
  `capability.list`, `lifecycle.status`, `tools.list`.
- Protected methods: `braid.*`, `anchoring.*`, `provenance.*`, `attribution.*`,
  `compression.*`, `contribution.*`, `pipeline.*`, `composition.*`, `tools.call`.
- Error code `-32001` (`PERMISSION_DENIED`) for enforced-mode rejections.
- Error code `-32000` (`UNAUTHORIZED`) reserved for future identity verification.

#### Changed
- **`NOT_FOUND` error code**: moved from `-32001` to `-32004` to free `-32001`
  for `PERMISSION_DENIED` per JH-0 standard alignment with primalSpring.
- Dispatch table: 32 → 35 methods (3 new `auth.*` methods).
- `dispatch_classified()` now normalizes method name once and passes to both
  gate check and handler lookup via `find_handler_normalized()`.

#### Metrics
- Tests: 1,522 pass, 0 failures (+21 method gate tests)
- Source files: 200 `.rs` (54,255 LOC), max 763 lines
- Clippy: 0 warnings, `cargo deny check`: clean

---

## [0.7.31] - 2026-05-06

### PG-55 TCP Bind Address Control + PG-59 HTTP Address Docs (May 6, 2026)

Resolves PG-55 (HIGH) and PG-59 (LOW) from projectNUCLEUS Phase 2a
security audit: TCP listener now supports full `host:port` bind address
control with localhost-secure default, and `--http-address` format is
documented.

#### Changed
- **`--port` accepts `host:port`**: The TCP JSON-RPC `--port` flag now
  accepts `host:port` format (e.g. `0.0.0.0:9850`) in addition to bare
  port numbers. IPv6 supported (e.g. `[::1]:9850`).
- **Bare port defaults to `127.0.0.1` (localhost-only)**: `--port 9850`
  now binds `127.0.0.1:9850` instead of `0.0.0.0:9850`. Use
  `--port 0.0.0.0:9850` for all-interfaces binding in Docker/production.
  Matches Squirrel/barraCuda/coralReef security-hardened default pattern.
- **`start_tcp_jsonrpc_listener` takes `SocketAddr`**: Internal API
  evolved from `u16` port to full `std::net::SocketAddr` for bind control.

#### Documentation
- `--http-address` help text now documents the required `host:port` format
  with examples (`0.0.0.0:8080`, `127.0.0.1:0`, `[::1]:9090`).
- `CONTEXT.md`: transport ports section updated to reflect PG-55 bind
  address semantics.

#### Added
- 6 new `parse_tcp_port_arg` tests: bare port (localhost assert), zero
  (loopback assert), all-interfaces explicit, host:port, IPv6, invalid.

#### Metrics
- Tests: 1,501 pass, 0 failures
- Source files: 199 `.rs` (53,732 LOC), max 763 lines
- Clippy: 0 warnings, `cargo deny check`: clean

---

## [0.7.30] - 2026-05-05

### TCP Integration Hardening + HTTP Port UX (May 5, 2026)

Resolves Gap 10 from primalSpring Phase 58b audit: TCP with BTSP enabled
now tolerates leading whitespace from clients, and HTTP port is directly
configurable via `--http-port` convenience flag.

#### Fixed
- **Whitespace-tolerant `detect_protocol`**: `peek.rs` now skips leading
  ASCII whitespace (`\n`, `\r`, `\t`, ` `) before classifying the first
  decisive byte. Clients sending `\n{"jsonrpc":"2.0",...}` or similar
  patterns are now correctly routed to JSON-RPC instead of being
  misclassified as length-prefixed BTSP (which produced "BTSP frame too
  large" errors). Real BTSP length-prefixed framing is unaffected since
  valid BTSP length bytes are never ASCII whitespace.

#### Added
- `--http-port` / `SWEETGRASS_HTTP_PORT` CLI flag — convenience shorthand
  that sets HTTP bind address to `0.0.0.0:<PORT>`. Takes precedence over
  `--http-address` when both are provided. HTTP is documented as the
  primary integration surface for health probes and JSON-RPC.
- 2 new `peek` tests: `detect_jsonrpc_with_leading_whitespace`,
  `detect_btsp_with_leading_newline`

#### Documentation
- `CONTEXT.md`: added transport port guide (`--port` vs `--http-port` vs
  `--http-address`), recommended TCP allocation (9850), and discovery tier
  support summary (tiers 3+4 supported, tiers 1/2/5 noted as gaps)

#### Metrics
- Tests: 1,495 pass, 0 failures
- Source files: 199 `.rs` (55,960 LOC), max 763 lines
- Clippy: 0 warnings, `cargo deny check`: clean

---

## [0.7.29] - 2026-05-02

### BTSP Phase 3: Server-Side `btsp.negotiate` + Encrypted Framing (May 2, 2026)

Implements BTSP Phase 3 server-side encrypted channel support per
`BTSP_PROTOCOL_STANDARD.md`. After a successful Phase 1–2 handshake,
primalSpring (or any Phase 3-capable client) can send a `btsp.negotiate`
JSON-RPC request to upgrade the connection to ChaCha20-Poly1305 AEAD
framing. NULL cipher fallback ensures zero breakage for clients without
Phase 3 support.

#### Added
- `btsp/phase3.rs` — `SessionKeys` (HKDF-SHA256 directional key derivation,
  ChaCha20-Poly1305 encrypt/decrypt), `NegotiateParams`/`NegotiateResult`,
  `Phase3Cipher` enum, `generate_server_nonce()`, `select_cipher()`
- `HandshakeOutcome` struct — carries `HandshakeComplete` + optional
  32-byte handshake key extracted from BearDog's `btsp.session.verify`
  `session_key` field
- `try_phase3_negotiate()` — shared handler for both UDS and TCP paths
- `run_encrypted_frame_loop()` / `run_plaintext_frame_loop()` — post-negotiate
  transport loops
- TCP `handle_tcp_post_jsonline()` — Phase 3-aware JSON-line post-handshake
- Phase 3 transport switch verification: 10 integration tests proving negotiate → encrypted frame loop roundtrip (single, sequential, tamper rejection, full negotiate-then-encrypt flow)

#### Changed
- `perform_server_handshake` / `perform_server_handshake_jsonline` now return
  `HandshakeOutcome` instead of `HandshakeComplete`
- `exchange_challenge` extracts `session_key` from BearDog verify response
- UDS/TCP connection handlers check first post-handshake message for
  `btsp.negotiate` before entering the frame loop

#### Dependencies
- `chacha20poly1305 = "0.10"` (pure Rust AEAD, no `ring`)
- `hkdf = "0.12"` (HKDF-SHA256, digest 0.10-compatible with existing `sha2`)
- `zeroize = "1"` (secure key erasure with derive)

#### Fixed
- **Double-response on null-cipher negotiate**: `try_phase3_negotiate` returned
  `None` for both "not a negotiate" and "negotiate answered with null cipher",
  causing callers to re-dispatch `btsp.negotiate` as a regular JSON-RPC method
  and emit a second `METHOD_NOT_FOUND` response. Replaced `Option<SessionKeys>`
  with `NegotiateOutcome` enum (`NotNegotiate | NullCipher | Encrypted(keys)`)
  so callers only dispatch non-negotiate requests. Affects all 4 connection
  paths (UDS/TCP × length-prefixed/JSON-line).

#### Clippy
- Resolved 10 pre-existing clippy::pedantic/nursery warnings: `similar_names`,
  `single_char_pattern`, doc backticks, collapsible `if`, `unused_async`,
  unfulfilled lint expectation, `too_many_lines`

#### Metrics
- Tests: 1,495 pass, 0 failures (1 new null-cipher regression test)
- Source files: 199 `.rs` (55,960 LOC), max 763 lines
- Clippy: 0 warnings, `cargo deny check`: clean

---

### Idiomatic Rust: Clone Elimination + API Ergonomics (April 30, 2026)

Eliminates unnecessary `.clone().into()` patterns and evolves API return types.

#### Changed
- `braids/mod.rs` — move owned `data_hash` and `was_derived_from` instead of
  cloning (`.clone().into()` → `.into()`, `.iter()` → `.into_iter()`)
- `contribution.rs`, `object_memory.rs` — `Arc::from(s.as_str())` instead of
  `.clone().into()` to avoid intermediate `String` allocation
- `traversal/mod.rs` — `entity_hashes()` and `activity_ids()` return
  `Vec<&str>` instead of `Vec<&String>` (more idiomatic Rust API)

---

### CI: Lean Workflow + cargo deny (April 30, 2026)

Per primalSpring Phase 56c — plasmidBin now handles binary distribution.
Adopted lean single-job `ci.yml` (upstream), added `--all-features` to
clippy/test and `cargo deny check` so `deny.toml` policy is CI-enforced.
Old multi-job `test.yml` removed (coverage, musl-static, cross-compile,
docs jobs all handled by plasmidBin auto-harvest).

#### Changed
- `ci.yml` — `--all-features` on clippy and test, `cargo deny check` step
- `notify-plasmidbin.yml` — auto-dispatch to plasmidBin on push to main
- Old `test.yml` (208 lines, 6 jobs) → lean `ci.yml` (50 lines, 1 job)

---

### Dependency Evolution: `hostname` Crate Removed (April 28, 2026)

Replaced `hostname` crate (libc `gethostname` wrapper) with pure Rust
`/etc/hostname` file read in `resolve_advertise_host`. Fallback chain:
`PRIMAL_ADVERTISE_ADDRESS` env var → `/etc/hostname` → `"localhost"`.
Eliminates one direct C-wrapper dependency from production.

#### Removed
- `hostname` crate from `sweet-grass-service/Cargo.toml`

#### Metrics
- Tests: 1,462 pass, 0 failures
- Clippy: 0 warnings, fmt: clean
- `cargo deny check`: advisories ok, bans ok, licenses ok, sources ok

---

### Anchor Signing via Tower (April 28, 2026)

Extends BearDog crypto delegation to `anchoring.anchor`. When Tower is
available, anchor preparation responses carry a Tower-signed Ed25519 witness
bound to the `(braid, spine)` pair. Same graceful degradation as `braid.create`.
Per primalSpring Phase 55b.

#### Added
- `Braid::compute_anchor_preimage(spine_id)` — SHA-256 preimage over
  `braid_id || spine_id || data_hash` for anchor-specific signing
- Tower signing wired into `handle_anchor_braid` (JSON-RPC) and
  `anchor_braid` (tarpc) with `Witness::from_tower_ed25519`
- `SweetGrassServer.crypto` field threaded from `AppState` via `from_app_state`
- 1 new UDS integration test (`test_uds_anchoring_anchor_tower_signed`)

#### Deferred
- Hash delegation (`crypto.sha256.hash`): deferred — BearDog wire standard
  uses BLAKE3, not SHA-256; no security benefit for deterministic preimage
  computation; signature IS the audit trail

#### Metrics
- Tests: 1,462 pass, 0 failures (was 1,461)
- Clippy: 0 warnings, fmt: clean

---

### BearDog Crypto Signing Delegation (April 28, 2026)

Delegates braid signing to BearDog's `crypto.sign` Ed25519 over UDS JSON-RPC,
per primalSpring Phase 55 `NUCLEUS_TWO_TIER_CRYPTO_MODEL`. Braids created via
`braid.create` carry Tower-level provenance witnesses (`tier: "tower"`) when
BearDog is reachable, falling back to unsigned braids when unavailable.

#### Added
- `crypto_delegate.rs` — UDS JSON-RPC client for BearDog `crypto.sign`
- `Witness::from_tower_ed25519()` — Tower-tier witness constructor
- `Did::from_public_key_bytes()` — `did:key:z6Mk...` from raw Ed25519 key
- `BEARDOG_SOCKET`, `DISCOVERY_SOCKET` env var constants
- `AppState.crypto` field with `with_crypto()` builder
- Bootstrap Phase 4b: `CryptoDelegate::resolve()` at startup
- 7 new tests (6 crypto delegate unit + 1 UDS integration with mock BearDog)

#### Metrics
- Tests: 1,461 pass, 0 failures (was 1,454)
- Clippy: 0 warnings, fmt: clean

---

### Environment Variable Centralization (April 27, 2026)

Final pass: centralized all remaining hardcoded env var strings into
`primal_names::env_vars`. Added `DATABASE_URL` and
`TARPC_MAX_CONCURRENT_REQUESTS` constants. Fixed `NestGateConfig::default()`
key prefix to use `identity::PRIMAL_NAME`. Only `"USER"` (standard POSIX)
remains as a raw string literal.

---

### PG-52: UDS Domain Method Verification + EOF Resilience (April 27, 2026)

Addresses the cross-spring PG-52 audit (Gap 23): `braid.create`,
`braid.query`, and `provenance.graph` returning empty responses to
shell compositions over UDS.

#### Root Cause
Shell callers (`echo ... | nc -U sock`) may send requests without a
trailing `\n` and then close the connection. The `detect_protocol`
first-line reader used `read_exact` in a byte-by-byte loop that
treated EOF as an I/O error, causing the auto-detect path to log a
warning and drop the connection with zero bytes returned.

#### Fixed
- `detect_protocol` now treats EOF as a valid line terminator (peek.rs)
- Auto-detect error paths now return a JSON-RPC error response instead
  of silently closing the connection (uds.rs `write_jsonrpc_error`)
- `Unknown` protocol detection also returns a JSON-RPC error

#### Added
- 7 new UDS tests: `braid.create`, `braid.query`, `provenance.graph`
  roundtrip; auto-detect `braid.create`; composition single-shot
  pattern; EOF-terminated first-line detection (2 peek + 1 UDS)
- UDS contract documented in `CONTEXT.md` (>=10s timeout guidance)

#### Metrics
- Tests: 1,454 pass, 0 failures
- Clippy: 0 warnings, fmt: clean

---

### BTSP Step 3→4 Verification Relay Fix (April 2026)

Fixes the BTSP handshake relay that prevented `HandshakeComplete` from
reaching primalSpring.  Two wire-format bugs identified and resolved.

#### Fixed
- `btsp.negotiate` → `btsp.session.negotiate` — BearDog only accepts the
  `btsp.server.negotiate` / `btsp.session.negotiate` method names; the bare
  `btsp.negotiate` alias was never registered.  After a successful verify,
  the negotiate call returned "Method not found" and the connection dropped
  without sending `HandshakeComplete`.
- `ServerHello` now includes `session_id` (from `btsp.session.create`'s
  `session_token`) — primalSpring's wire format requires this field.
  Deserialization would fail at step 2 on the JSON-line path.

#### Metrics
- Tests: 1,446 pass, 0 failures
- Clippy: 0 warnings, fmt: clean

---

### Deep Debt Cleanup — Env Var Centralization + Deprecated Item Removal (April 22, 2026)

Completes the deep debt audit: centralizes remaining hardcoded env var
string literals, removes the deprecated `BraidSignature` type (superseded
by `dehydration::Witness` / `WireWitnessRef`), and removes the deprecated
`by_loam_entry` method.

#### Added
- `env_vars::SECURITY_PROVIDER_SOCKET` — BTSP crypto provider socket override
- `env_vars::SWEETGRASS_SOCKET` — explicit UDS socket path override
- `env_vars::PRIMAL_NAME` — primal name override for socket filenames
- `env_vars::TMPDIR` — POSIX temp directory fallback

#### Changed
- `btsp/server.rs` `resolve_security_socket()` uses `env_vars::SECURITY_PROVIDER_SOCKET`
- `uds.rs` `resolve_socket_path()` uses `env_vars::SWEETGRASS_SOCKET` and `env_vars::PRIMAL_NAME`
- `composition.rs` `resolve_socket_dir()` uses `env_vars::TMPDIR`

#### Removed
- `BraidSignature` struct, impl, re-exports (superseded by
  `dehydration::Witness` / `WireWitnessRef`)
- `EntityReference::by_loam_entry` deprecated method (use `by_ledger_entry`)
- 4 associated constants (`SIG_TYPE_ED25519`, `SIG_TYPE_UNSIGNED`,
  `PROOF_PURPOSE_ASSERTION`, `PROOF_PURPOSE_PENDING`)
- 2 tests for `BraidSignature`

#### Metrics
- Tests: 1,446 (was 1,448 — -2 removed deprecated tests)
- .rs files: 194 (53,062 LOC)
- Clippy: 0 warnings, fmt: clean
- Zero `unsafe`, zero production `unwrap`/`expect`, zero TODO/FIXME

### BTSP Crypto Relay — `family_seed` + RPC Param Alignment (April 22, 2026)

Resolved primalSpring Phase 45b BTSP escalation: `btsp.session.create` sent
`family_seed_ref: "env:FAMILY_SEED"` but `BearDog` expects the actual seed
as `family_seed` (base64-encoded).  Also fixed `session_id` → `session_token`
extraction drift and aligned all three RPC calls (`create`, `verify`,
`negotiate`) with `BearDog`'s `beardog_types::btsp` structs.

#### Added
- `env_vars::FAMILY_SEED` — canonical family seed env var constant
- `env_vars::BEARDOG_FAMILY_SEED` — `BearDog`-scoped seed alias constant
- `resolve_family_seed()` — reads `FAMILY_SEED` / `BEARDOG_FAMILY_SEED` from
  env, base64-encodes for `BearDog` `btsp.session.create`
- 5 new tests: seed resolution (primary, fallback, precedence, missing, hex roundtrip)

#### Changed
- `btsp.session.create` params: `family_seed` (base64) replaces `family_seed_ref`
- `btsp.session.verify` params: `session_token`, `response`, `preferred_cipher`
  replaces `session_id`, `client_response`, `server_ephemeral_pub`, `challenge`
- `btsp.negotiate` params: `session_token`, `cipher` replaces `session_id`,
  `preferred_cipher`, `bond_type`
- `SessionContext::session_token` replaces `session_id` (extract from
  `BearDog` create response; `session_id` now from verify response)
- Mock `BearDog` integration tests aligned with `beardog_types` response shapes

#### Metrics
- Tests: 1,448 (was 1,443 — +5 new)
- .rs files: 194 (53,148 LOC)
- Clippy: 0 warnings, fmt: clean

### Env Var Centralization — Capability-Domain Constants (April 21, 2026)

Moved remaining hardcoded env var string literals into `primal_names::env_vars`
for consistency and single-source-of-truth across the codebase.

#### Added
- `env_vars::PRIMAL_ADVERTISE_ADDRESS` — network identity override
- `env_vars::STORAGE_PROVIDER_SOCKET` — capability-domain storage override
- `env_vars::NESTGATE_SOCKET` — per-primal NestGate socket override

#### Changed
- `bootstrap.rs` `resolve_advertise_host()` uses constant instead of string literal
- `discovery.rs` NestGate socket discovery uses `env_vars::` constants
- `factory/mod.rs` storage config reader uses `env_vars::` constants

#### Metrics
- Tests: 1,443 (unchanged — zero regressions)
- .rs files: 185 (50,661 LOC)
- Clippy: 0 warnings, fmt: clean

### BTSP Wire-Format Alignment — First-Line Auto-Detect (April 21, 2026)

Resolved primalSpring Phase 45b BTSP escalation: `PeekedStream` first-byte
auto-detect misclassified JSON-line BTSP `ClientHello` (`{"protocol":"btsp",...}`)
as JSON-RPC because both start with `{`. Extended auto-detect from single-byte
to first-line inspection, supporting all three wire formats on the same socket.

#### Added
- **`detect_protocol()`** (`peek.rs`) — reads first line; routes by content:
  - First byte not `{` → length-prefixed BTSP (canonical wire format)
  - `{"protocol":"btsp",...}` → JSON-line BTSP (primalSpring-compatible)
  - `{"jsonrpc":"2.0",...}` → raw JSON-RPC (health probes, biomeOS, springs)
- **`DetectedProtocol` enum** — `LengthPrefixedBtsp`, `JsonLineBtsp`, `JsonRpc`, `Unknown`
- **`read_jsonline` / `write_jsonline`** (`btsp/protocol.rs`) — newline-delimited
  JSON framing for primalSpring-compatible BTSP handshake
- **`perform_server_handshake_jsonline`** (`btsp/server.rs`) — 4-step BTSP
  handshake using JSON-line I/O, accepts pre-parsed `ClientHello`
- **`handle_*_connection_btsp_jsonline`** — post-handshake enters newline JSON-RPC mode
- **`handle_*_connection_raw_with_first`** — processes pre-parsed first request
  then enters normal line-reading loop
- 7 new tests: `detect_protocol` variants (4), JSON-line roundtrip (3)

#### Changed
- UDS/TCP auto-detect upgraded from first-byte to first-line routing
- BTSP module docs updated to describe three-way protocol multiplexing

#### Metrics
- Tests: 1,443 (was 1,436 — +7 new)
- .rs files: 185 (50,638 LOC)
- Clippy: 0 warnings, fmt: clean

### Hardcoding Elimination — Shared Constants for Ecosystem Paths (April 15, 2026)

Consolidates scattered hardcoded `"biomeos"` directory names, `"/tmp/biomeos"` fallbacks,
and raw env var string literals into shared constants in `sweet_grass_core::primal_names`.

#### Added
- `primal_names::paths::BIOMEOS_DIR` — canonical directory name constant
- `primal_names::paths::DEFAULT_SOCKET_DIR` — canonical fallback socket directory

#### Changed
- `NestGate` discovery (`discovery.rs`) uses shared `paths::` constants and `env_vars::` constants
  instead of string literals
- Composition health probes (`composition.rs`) use shared constants
- BTSP security socket resolution (`btsp/server.rs`) uses shared constants
- UDS socket resolution (`uds.rs`) uses shared `BIOMEOS_DIR` constant
- All `#[expect]` attributes now carry `reason` strings (entity tests fixed)

#### Metrics
- Tests: 1,436 (unchanged — zero regressions)
- .rs files: 185 (50,053 LOC)
- Clippy: 0 warnings, fmt: clean

### BTSP First-Byte Protocol Auto-Detection (April 20, 2026)

Resolved primalSpring Phase 45 audit item: sweetGrass (and rhizoCrypt) rejected
plain `health.check` probes with EPIPE/ECONNRESET when BTSP was required
(FAMILY_ID set). This prevented biomeOS, springs, and guidestone from probing
liveness without a full BTSP handshake.

#### Added
- **`PeekedStream<S>`** (`peek.rs`) — generic async stream wrapper that re-presents
  a single consumed byte, enabling first-byte protocol sniffing without `unsafe`
  or platform-specific peek syscalls
- **First-byte auto-detection on UDS** — reads one byte; `{` routes to raw
  newline-delimited JSON-RPC, anything else routes to BTSP length-prefixed
  handshake. Matches `BearDog` (PG-35) and `Squirrel` (PG-30) ecosystem pattern.
- **First-byte auto-detection on TCP** — uses `TcpStream::peek()` (non-consuming)
  for the same protocol multiplexing
- 6 new tests: `PeekedStream` unit tests (3), UDS auto-detect roundtrip (1),
  UDS auto-detect sequential (1), UDS auto-detect concurrent clients (1)

#### Changed
- UDS/TCP connection handlers now accept `impl AsyncRead + AsyncWrite + Unpin + Send`
  (generic over stream type) to support `PeekedStream` wrapping
- BTSP module documentation updated to describe auto-detect behavior
- `handle_uds_with_autodetect` exposed as `pub(crate)` for direct testing

#### Metrics
- Tests: 1,436 local + 56 Docker CI (was 1,430)
- .rs files: 185 (50,053 LOC)
- Clippy: 0 warnings, cargo deny: 4/4 clean

### Deep Debt: Typed Errors, libsqlite3-sys Elimination, IntegrationError Consolidation (April 16, 2026)

Systematic error type evolution and dependency hygiene pass.

#### Changed
- **`StoreError::Join`** — new `#[from] tokio::task::JoinError` variant replaces `format!("Task join error: {e}")` in 9 redb store sites and 1 query engine site
- **`QueryError::Join`** — same typed variant for query crate join errors
- **`NestGateStoreError` → `StoreError` mapping** — structured `From` impl routes `SocketNotFound`/`ConnectionFailed` → `StoreError::Connection`, `Serde` → `Serialization`, `Io` → `Connection`, `Rpc`/`JsonRpcError` → `Internal` (was blanket `Internal(String)`)
- **`IntegrationError::Connection`** — evolved from `Connection(String)` to `Connection { capability, message }` for capability-based error context; removed dead `SessionEventsConnection`, `AnchoringConnection`, `SigningConnection` variants
- **`sqlx` `default-features = false`** — explicitly disables sqlite/mysql features; `libsqlite3-sys`, `sqlx-sqlite`, `sqlx-mysql` eliminated from build graph
- **`hostname` crate comment** — corrected from `(pure Rust, no libc)` to `(uses libc gethostname)` in `sweet-grass-service/Cargo.toml`
- **NestGate `delete_key`** — fixed silent error swallowing (`.or(Ok(false))` → proper error propagation)
- **NestGate `delete` operation order** — data deletion now precedes index cleanup (prevents orphaned data on partial failure)

#### Metrics
- Tests: 1,430 local + 56 Docker CI (was 1,423)
- .rs files: 183 (49,639 LOC)
- Clippy: 0 warnings, cargo deny: 4/4 clean

### Sled Backend Removal — Lockfile Ghost Elimination (April 16, 2026)

Removed `sweet-grass-store-sled` from the workspace. The crate is archived at
`archive/sweet-grass-store-sled/` as fossil record. `sled` (0.34.7) and its
transitive deps (`parking_lot 0.11`, old `hashbrown`, `crc32fast`, `fxhash`,
`fs2`) are eliminated from `Cargo.lock`.

#### Removed
- `sweet-grass-store-sled` from workspace members
- `sled` from `[workspace.dependencies]`
- `sled` feature + optional deps from `sweet-grass-service`
- `BraidBackend::Sled` variant, `create_sled_from_config`, sled CLI args
- `DEFAULT_SLED_PATH` from `sweet-grass-core::identity`
- `sled` skip-tree entry from `deny.toml`
- ~79 sled-specific tests (archived, not deleted)

#### Metrics
- Lockfile: `sled` 0 entries (was 1), `parking_lot` 1 version (was 2)
- Tests: 1,423 local + 56 Docker CI (was 1,502 — sled tests archived)
- .rs files: 183 (49,520 LOC)
- Clippy: 0 warnings, cargo deny: 4/4 clean

### Stadial Parity: async-trait + dyn Elimination (April 16, 2026)

Eliminated all `#[async_trait]` attributes and `Arc<dyn Trait>` dispatch for
finite-implementor traits. sweetGrass is now stadial-compliant per
`STADIAL_PARITY_GATE_APR16_2026.md`.

#### Removed
- `async-trait` crate from all 7 `Cargo.toml` files (workspace root + 6 members)
- 22 `#[async_trait]` attributes across `BraidStore`, `SigningClient`,
  `AnchoringClient`, `SessionEventsClient`, `SessionEventStream`, `PrimalDiscovery`
- ~130 `Arc<dyn Trait>` / `Box<dyn Trait>` usages for finite-implementor traits

#### Added
- `BraidBackend` enum (Memory, Redb, Postgres, NestGate) with delegation macro
- `SigningBackend`, `AnchoringBackend`, `SessionEventsBackend`,
  `SessionEventStreamBackend`, `DiscoveryBackend` enums for integration traits
- `QueryEngine<S: BraidStore>` generic over store backend
- `AnchorManager<S>` and `EventHandler<S>` generic over store backend
- Native RPITIT (`fn ... -> impl Future + Send`) on all 6 converted traits

#### Lockfile Debt Status
- `ring`: dev-dep only (testcontainers → bollard → rustls); not in production binary
- `sled`: eliminated — crate archived, lockfile ghost resolved
- `libsqlite3-sys`: **eliminated** — `sqlx` `default-features = false` removes sqlite from build graph
- `async-trait`: dev-dep only (testcontainers transitive); zero direct usage

#### Metrics
- `#[async_trait]` attributes: 22 → 0
- `Arc<dyn Trait>` (finite-implementor): ~130 → 0
- Remaining `dyn`: 2 (recursive future pinning + dispatch table — both legitimate)
- Tests: 1,504 pass, 0 fail
- Clippy: 0 warnings (`--all-features --tests -D warnings`)

### Entity Tests Extraction & Final Deep Debt Pass (April 16, 2026)

Extracted `entity.rs` inline tests (322 lines) to `entity/tests.rs`, reducing
the production file from 803 → 483 lines. Max file size is now 726 lines
(agent.rs). Zero files over 800 lines.

Full deep debt audit confirms: zero unsafe, zero TODOs, zero production
unwrap/expect, zero `#[allow]` (all `#[expect]`), zero hardcoded primal names,
all mocks test-gated, `cargo deny` clean.

### async-trait Formal Audit → Elimination (April 16, 2026)

Audited all 22 `#[async_trait]` uses, then eliminated all of them. All 6
trait definitions converted to native RPITIT with enum dispatch backends.
Superseded by "Stadial Parity" entry above.

### Capability-Based Naming Evolution & Deep Debt Pass (April 16, 2026)

Systematic evolution from hardcoded primal names to capability-based naming
across the entire codebase. All field renames include serde aliases for full
backward wire compatibility.

#### Changed
- `toadstool_task` → `compute_task` (compute provider task ID)
- `rhizo_session` → `session_ref` (session events provider reference)
- `loam_entry` → `ledger_entry` (permanent ledger entry reference)
- `loam_commit` → `ledger_commit` (permanent ledger commit reference)
- `LoamCommitRef` → `LedgerCommitRef` (type alias preserved for compat)
- `by_loam_entry()` → `by_ledger_entry()` (deprecated alias preserved)
- `from_loam_entry()` → `from_ledger_entry()` (factory method)
- `parse_loam_entry()` → `parse_ledger_entry()` (internal parser)

#### Refactored
- `store-nestgate/src/store/tests.rs` (876L) → split into `tests/mod.rs` + `tests/queries.rs` by concern
- Fixed 3 pre-existing `rustdoc::private_intra_doc_links` errors (`BraidTypeJson`, `EntityReferenceHuman`, `AgentTypeJson`)
- Lockfile regenerated (stale phantom entries pruned, deps updated)

#### Added
- `test_toadstool_task_alias_backward_compat` — verifies old wire format deserializes correctly
- Backward compatibility serde aliases on all renamed fields

#### Metrics
- Tests: 1,560 (1,502 local + 58 Docker CI)
- Coverage: 90.4% (without Docker)
- Max file size: 803 lines
- .rs files: 190 (51,328 LOC)
- Zero clippy warnings, zero `rustdoc -D warnings`, zero TODOs

### primalSpring Audit Resolution: Postgres Full-Path, Coverage 91.7% (April 16, 2026)

Resolves all primalSpring post-Phase 43 audit items for sweetGrass. The Postgres
full-path integration tests now pass end-to-end with testcontainers. Coverage
91.7% with Postgres (90.4% without Docker).

#### Fixed

- **`run_migrations()` multi-statement SQL** — `sqlx::query()` → `sqlx::raw_sql()` for migration DDL; PostgreSQL's extended query protocol rejects multi-statement prepared statements. The simple-query protocol used by `raw_sql()` handles multi-statement DDL correctly. This was the root cause of all 29 testcontainers integration tests failing.

#### Added (April 15)

- **Docker CI Postgres tests** — `.github/workflows/test.yml` uses `--include-ignored` to run Docker-dependent PostgreSQL integration tests in CI
- **NestGate store tests** — comprehensive coverage for queries, indexing, error handling, edge cases (`get_by_hash`, `query` with filters/pagination, `count`, `by_agent`, `derived_from`, `put_activity`/`get_activity`, index cleanup, config defaults, error display, client error handling)
- **Composition health tests** — `handle_tower_health`, `handle_node_health`, `handle_nest_health`, `handle_nucleus_health`, probe degraded/invalid-json scenarios
- **Factory NestGate tests** — `from_config_nestgate`, `from_config_nestgate_via_reader`, `nestgate_config_from_reader`
- **Discovery family tests** — `discover_socket_with_family` happy path, fallback, None family, missing env
- **Integration testing helper tests** — `postgres_test_url_for_port`, `test_db_url`, constants validation
- **`braid/context.rs`** — extracted JSON-LD context types (`JsonLdVersion`, `BraidContext`, vocabulary URI constants, DI-friendly URI resolvers) from `braid/types.rs`

#### Changed

- **`braid/types.rs`** — reduced from 856→649 lines via `context.rs` extraction (semantic split by JSON-LD concern)
- **`bootstrap.rs`** — `resolve_advertise_host()` and `advertise_address()` evolved to DI-friendly pattern; hostname resolution replaces hardcoded `0.0.0.0`; `hostname` crate added
- **`migrations_test.rs`** — rewritten to use production `PostgresStore::connect()` + `run_migrations()` path instead of `sqlx::migrate!`
- **Removed outdated `migrations/20250101000000_initial.sql`** — production uses embedded Rust migrations in `src/migrations.rs`; docker-compose mount cleaned
- **Coverage**: 89.0% → 91.7% with Postgres / 90.4% without Docker
- **Tests**: 1,427 → 1,559 (1,501 local + 58 Docker CI)
- **Files**: 186 .rs files, 51,283 LOC, max file 876 lines

### Deep Debt Cleanup: Capability-Based Naming, DI, Smart Refactoring (April 12, 2026)

Hardcoding elimination and code quality evolution sprint:
- Renamed `call_beardog_at` → `call_security_provider_at` (capability-based)
- Evolved composition health variables from primal-names to domain-names
- Replaced `Box<dyn Error>` in composition probe with typed `std::io::Error`
- Injected env reader into composition health (DI-friendly `probe_capability_with_reader`)
- Smart refactored `uds/tests.rs` (958→5 submodules: resolution, symlink, guard, roundtrip, env)
- Fixed config test temp file isolation (shared `/tmp/` → isolated `tempfile::tempdir`)

### NestGate Store, Composition Health, Deploy Graph Evolution (April 12, 2026)

Ecosystem evolution: NestGate JSON-RPC store backend (Postgres evolution path),
composition health handlers per COMPOSITION_HEALTH_STANDARD, canonical
`[[graph.nodes]]` deploy graph schema, wetSpring pattern alignment. 174 .rs
files, 49,837 LOC, 1,427 tests, 11 crates.

### Added

- **`sweet-grass-store-nestgate` crate** — new storage backend delegating to NestGate via `storage.store`/`storage.retrieve` JSON-RPC over UDS; socket discovery (env → XDG → fallback), family ID scoping, agent/derivation indices, client-side query filtering; feature-gated in service (`--features nestgate`)
- **Composition health handlers** — `composition.tower_health` (security+discovery), `composition.node_health` (+compute), `composition.nest_health` (+storage), `composition.nucleus_health` (all+provenance trio) per `wateringHole/COMPOSITION_HEALTH_STANDARD.md`; each probes capability sockets via `health.liveness` with 3s timeout
- **Deploy graph `[[graph.nodes]]` schema** — canonical `sweetgrass_deploy.toml` with `bonding_policy`, `metadata`, `capabilities_provided`/`consumed`, `composition_model`, per-node dependencies
- **11 new tests** across NestGate client/discovery/store and composition dispatch

### Changed
