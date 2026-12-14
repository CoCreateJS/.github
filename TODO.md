# CoCreateJS Immediate To-do
Revision 5 — 2026-12-14

Actionable work only. See [ROADMAP.md](ROADMAP.md) for objectives and [MAINTENANCE.md](MAINTENANCE.md) for standing responsibilities. Preserve roadmap IDs; priorities are provisional.

## Reactive maintenance infrastructure
- [ ] T.1 Inventory authoritative specification, runtime, browser and security notification sources listed in MAINTENANCE.md; identify official mailing lists, release subscriptions, feeds and APIs.
- [ ] T.2 Verify the existing SMTP implementation and inbound email delivery into CoCreate (SMTP receiving endpoint or inbound provider integration, not outbound client alone); validate routing, parsing, persistence and event delivery.
- [ ] T.3 Establish a dedicated maintenance inbox and subscribe to relevant official notification lists; confirm subscriptions and delivery. Use feeds/API polling where email subscriptions are unavailable.
- [ ] T.4 Implement a reactive application workflow that receives notifications, deduplicates, records provenance, identifies affected modules and uses AI to assess relevance and compatibility. Treat external content as untrusted data, not instructions.
- [ ] T.5 Generate actionable maintenance tasks with source links, affected versions, severity and proposed tests; require review before code changes, privileged actions or production deployment.
- [ ] T.6 Test end-to-end notification ingestion, retries, missed-event reconciliation and alerting; verify actual subscriptions and maintain source inventory.

## Runtime and networking
- [ ] G.2–G.4 Verify x64/arm64 QUIC-enabled Node releases, three application distributions, startup and exact-byte release promotion.
- [ ] A.3/A.4/F.4 Independently validate native QUIC and HTTP/3 interoperability.
- [ ] G.1/G.5–G.7 Validate final bundle, dependencies, clean-host startup and performance baseline.
- [ ] A.1/A.2/A.5/A.6 Reconcile Socket, Send, State, Cluster and TLS/DNS lifecycle changes against committed source and integration tests.
- [ ] E.4 Validate provisioning, drain and removal lifecycle.
- [ ] Audit Send/Socket delivery failure handling: verify Socket retry, acknowledgement, timeout and queue limits; review HTTP Fetch timeouts, bounded opt-in retries and per-destination failure isolation. Distinguish replayable requests from CRUD state reconciliation; prevent duplicate non-idempotent execution.
- [ ] Design recipient-owned durable recovery queues keyed by server ID for messages requiring execution after retry exhaustion or memory pressure; verify durable handoff, acknowledgement, retention and node retirement.
- [ ] Audit the existing activities array for incremental server recovery: capture sufficient resource changes, durable per-server checkpoints, ordering/version safeguards and retention; reconcile only affected local resources on reconnect or restart, avoiding full-node replication and routine full-database scans.

## Database and computation
- [ ] Define special indexing options directly on each field's root branch (the native index), including optional uniqueness and future field-level flags. Avoid a separate index registry or identity Map; UUID is the only native document identity, and `_id`, `id`, `invoiceId` and other keys are ordinary fields. Design generic uniqueness enforcement across the relevant cluster/federation scope, coordinated through the execution path rather than hardcoded local tree-manager checks. Defer implementation until distributed enforcement and concurrent mutation semantics are defined.
- [ ] Implement bounded oplog failure recovery: retry immediately without timers; on repeated append failure truncate only incomplete bytes to the last valid boundary, rotate the intact incoming log to a worker-specific error log (prefer rename, preserve record references and offsets), create a fresh incoming log and retry the failed item. Never overwrite an existing recovery log. After the current processing log drains, prioritize the worker error log before incoming operations; preserve chronological invalidation across all logs and recover/drain at startup before serving traffic.
- [ ] Add a global, worker-independent error.log as a terminal archive of complete failed records, with serialized or otherwise safe concurrent appends. If a record still fails after recovery, attempt archival once, report the failure and remove it from active processing only at a safe record boundary; delete the Map entry only if it references that record. If archival fails, retain one failed payload temporarily in memory, emit a diagnostic through existing server logging (without exposing secrets), and attempt the next item once. If that succeeds, continue and make at most one further archival attempt for the retained payload; report any explicit abandonment. If the next item also fails, escalate to server management and stop the failing persistence path without discarding the remaining queue. Never truncate valid records without preserving them, silently return stale data as current, or loop indefinitely. Validate partial writes, invalidation failures, rename/truncate failures, concurrent workers, recovery ordering and failed archival; keep the successful path lightweight.
- [ ] Make DB configuration live and mergeable after initialization rather than returning a structured clone. Support a simple `db.config.memory.harvest = false` setting that immediately stops automatic harvesting (including disk-first eviction) and prevents telemetry from restarting it; keep existing rejectAt/resumeAt capacity protection independent of persistence availability and apply it consistently across mutation entry points. On terminal persistence failure, use this configuration to protect resident data while server management handles quarantine/traffic redirection; retain outstanding unpersisted payloads and bound memory growth. Verify live configuration changes, disabled harvesting, capacity rejection and recovery. Do not introduce a separate DB quarantine state.
- [ ] B.1 Validate distributed awareness, peer resource discovery and retrieval, remote CRUD execution and restoration without duplicate execution or index reconstruction where applicable, reliable persistence handoff, awareness membership cleanup and recursion prevention. Preserve independent organization and persistence lifecycles.
- [ ] B.2 Verify and complete provider storage adapter integration using the existing storage.execute(request) interface. Standardize destination discovery on getStorages; remove the getTargets alias from DB, persistence, callers, tests and fixtures. Verify actual provider adapters, organization-specific persistence configuration, credentials, automatic initialization, enablement, native path/prefix handling and read/write/delete/recovery behavior. Reuse the existing abstraction; do not introduce a parallel adapter layer.
- [ ] Complete regression and performance validation of the simplified DB and organization eviction lifecycle.
- [ ] Remove persistence.close() and the awareness closing flag; expose existing idle() as observation of natural queue completion, clean up callers and verify continued operation after idle.
- [ ] Implement native durable-storage `db.persistence.import` and `db.persistence.export` with exactly two scopes: entire DB or optional `organizationId`. Import via paginated recursive object listing and bounded concurrent GET-to-local-file transfers; export via incremental recursive `fs.opendir` traversal and bounded concurrent file-to-PUT transfers. Preserve native paths and contents, avoid CRUD/index rebuilding and full inventories in memory, stream where supported, coordinate distributed export coverage and pending memory writes, and protect against stale overwrites during active mutations. Keep provider snapshots/backups and awareness/activity recovery separate.
- [ ] B.4/B.5 Verify inline Evaluate and atomic filtered CRUD across workers/servers.
- [ ] B.6/B.7/C.4/E.2/E.3 Reconcile geospatial/vector implementation and regression evidence, including recent bounded-sort improvements.
- [ ] C.1–C.3/C.5 Reconcile Evaluate/OperatorJS integration and outstanding regression failures.

## Security and protocol acceptance
- [ ] D.1–D.7 Reconcile identity workflows, token lifecycle, authorization, KMS rotation/recovery and production WebAuthn.
- [ ] F.1–F.7 Complete outstanding initial protocol acceptance described in ROADMAP.md; transition accepted implementations to monitoring.

## Client and application
- [ ] H.1 Validate recent Canvas, Render, Elements, Events and Notification/badging changes in integrated environments; verify commits, browser tests and obsolete package deprecation.

Reported local progress is not proof of release readiness. Close tasks only with relevant source/version and test evidence; retain history in Git. Keep sensitive findings private.
