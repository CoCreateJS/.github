# CoCreateJS Master Roadmap
Revision 1 — 2026-12-09

## Charter
Single authoritative, unranked inventory of development, validation and maintenance objectives. Reduce outstanding architectural work until the platform is production-stable. Stable internal implementations require no routine changes; externally governed interfaces enter monitoring, with work reopened only when evidence warrants it. Statuses are provisional until verified against source and tests. Preserve completed decisions and stable task IDs.

## A — Networking and transport
- A.1 Development — Native Socket transport; remove legacy dependencies.
- A.2 Development — Bidirectional request/response and peer communication.
- A.3 Validation — Native QUIC lifecycle, sessions, streams, backpressure, cancellation and shutdown. Native wire testing outstanding.
- A.4 Validation — Unified HTTP/1.1, HTTP/2, HTTP/3; filesystem routing, shared request pipeline, optional QUIC and TCP fallback. Verify origin advertising, SNI renewal, early-data handling and independent H3 interoperability.
- A.5 Development — Cluster peer communication via Socket client/server in primary; preserve worker routing and organization-scoped authorization.
- A.6 Development — Cluster TLS identity, DNS provisioning/removal and coordinated renewal; independent peer authentication and key protection.

## B — Database
- B.1 Development — Distributed awareness; memory/local disk miss → peer retrieval → persistence. Decide awareness storage.
- B.2 Development — Verify persistence enablement and read/write paths; optional prefix, known path and organization ordering unresolved.
- B.3 Continuous improvement — CRUD, query planner, filtering, sorting, indexing, memory and consumer-facing latency. Acknowledge only after required logical operations and applicable durability guarantees.
- B.4 Development — Optional top-level Evaluate inline per matched document during CRUD traversal before final eligibility; no extra result-set pass; authorized transformations/workflows.
- B.5 Development — Atomic filtered CRUD mutation returning updated object; authoritative consistency across workers/servers, ownership, expiry, recovery and failover. No dedicated lock API. Enables TLS coordination, WebAuthn credential operations and safe Web Push cleanup.
- B.6 Development — Geospatial bounding box, radius, polygon and proximity ordering; verify implementation coverage.
- B.7 Development — Numeric-array vector storage and indexed selection/similarity capabilities; define DB/Evaluate boundary.

Retain independently addressable tree/branch/leaf filesystem and object-storage architecture, lazy retrieval and eviction.

## C — Evaluate and OperatorJS
- C.1 Development — Structured Evaluate performance/size; context allocation, object-key classification, operator resolution, sandbox/registry cloning and sync/async duplication.
- C.2 Validation — OperatorJS correctness, numeric bracket notation, precedence and conditional short-circuiting; browser/Render/DB/memory tests.
- C.3 Development — Shared operator registry, server/browser consistency; preserve native server globals; whitespace-insensitive token substitution, unmatched tokens intact.
- C.4 Development — Statistics, vector math, spatial density, centroid, nearest and clustering primitives.
- C.5 Validation — Render, Authorize, DB and workflow integration; verify actual committed versions and regression tests.

## D — Identity, authentication and security
- D.1 Development — Users module decoupling and eventual deprecation. Move sign-in/up, account creation, invitations, recovery and verification into application workflows. Review remaining client session/status/cookie responsibilities before removal. User is a system concept, not necessarily a dedicated module.
- D.2 Development — Standard token issuance/storage/resolution/expiry/revocation; application-defined OAuth/passkey business logic. Contacts type:user identity model; keys/roles/tokens taxonomy.
- D.3 Validation — Evaluate authorization, default deny, additive grants and payload sanitization; verify integration.
- D.4 Validation — DEK/KEK rotation and key lifecycle.
- D.5 Development — Root-key management, emergency recovery, backups and prevention of permanent key loss.
- D.6 Validation — KMS security/reliability and recovery tests.
- D.7 Development — Production WebAuthn enrollment, credential/challenge stores, ownership/RP binding, atomic challenge consumption/counter updates, PRF local unlock/recovery; depends on B.5.

## E — Autoscaler, geospatial and vectors
- E.1 Development — Database-driven autoscaler placement; DB selection, Evaluate computation.
- E.2 Development — Spatial density, weighted centroid, proximity and clustering primitives (coordinate with C.4/B.6).
- E.3 Development — Vector similarity, normalization, density and clustering (coordinate with C.4/B.7).
- E.4 Development — Provision/drain/finish/persist/remove discovery and DNS/disconnect/terminate/reconcile; surviving manager and provider confirmation.

## F — External protocol compliance
- F.1 Validation — Web Push RFC 8030/8188/8291/8292. Native KMS encryption, payload limits, retry handling; live browser delivery and subscription lifecycle validation.
- F.2 Validation — X.509/ASN.1/DER/PEM/CSR. Native RSA/EC certificate generation; TLS CLI removal; cross-process certificate coordination and live ACME validation.
- F.3 Validation — WebAuthn/passkeys/CBOR/COSE. Native implementation; physical/synced authenticators, cross-browser and production integration validation. Protocol CBOR/COSE cannot be replaced by COSON on wire.
- F.4 Validation — QUIC/HTTP3. Native runtime and independent H3 client tests outstanding; coordinate A.3/A.4/G.2.
- F.5 Validation — TLS/ACME; DNS persistent challenge and wildcard-only direction, verify CA support and live renewal.
- F.6 Validation — Authoritative DNS, interoperability and lifecycle.
- F.7 Pending — MCP versioned specification, JSON-RPC, HTTP and authorization compliance review.

Each external protocol transitions to Monitoring after independent interoperability, security, regression and performance acceptance. Observe standards revisions, errata, security advisories, browser/CA/runtime changes; no routine rewrites without a trigger.

## G — Runtime, build and distribution
- G.1 Validation — Zero third-party production JS dependencies; verify final bundle and runtime externals.
- G.2 In progress — Pinned upstream Node with QUIC enabled, no removed modules; Linux x64/arm64, cached verified executables; fork main unchanged.
- G.3 In progress — Universal application archive and two Linux app+Node archives; CoCreate version naming, Node provenance in manifest.
- G.4 In progress — Extend existing dev→test→main promotion; manual development builds, exact tested archive bytes and hashes, semantic-release production filenames/tags/external metadata only. Verify manual/CI packaging interaction; no production rebuild.
- G.5 Pending — Final bundle composition, shared primitives, minification/concatenation, browser/server separation; measure separately.
- G.6 Pending — Startup, memory and end-to-end production latency benchmarks.
- G.7 Pending — Minimal Linux runtime dependencies, clean-host startup, architecture and integrity checks.

## Immediate execution sequence (not a permanent ranking)
1. Complete Task 4C (G.2–G.4), locally validate three distributions and release promotion.
2. Native QUIC and HTTP/3 independent-client validation across TCP/TLS/KMS/Socket/Cluster (A.3/A.4/F.4).
3. Final server build baseline and optimization (G.1/G.5–G.7).
4. Reconcile remaining development tasks individually, including B.5 and D.1; dependency order governs execution.

## Validation and maintenance policy
For each task record evidence, dependencies, acceptance criteria, unresolved decisions and last verified source/version. Move to Stable only after relevant tests and production readiness evidence. Move externally governed stable items to Monitoring. Reopen on security advisory, standards/runtime change, regression, operational incident or measured performance need. Avoid changes solely to keep a maintenance item active. Preserve history and stable IDs. Review one item at a time; no repeated audits without new evidence.

Reconcile reported local changes with committed source and verify CI execution before declaring stability. Track detailed regression evidence and sensitive security findings privately; this public roadmap records objectives and readiness, not exploitable weaknesses.
