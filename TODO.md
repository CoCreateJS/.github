# CoCreateJS Immediate To-do
Revision 1 — 2026-12-12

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
- [ ] B.1/B.2 Verify distributed awareness and persistence configuration/recovery.
- [ ] B.4/B.5 Verify inline Evaluate and atomic filtered CRUD across workers/servers.
- [ ] B.6/B.7/C.4/E.2/E.3 Reconcile geospatial/vector implementation and regression evidence, including recent bounded-sort improvements.
- [ ] C.1–C.3/C.5 Reconcile Evaluate/OperatorJS integration and outstanding regression failures.

## Security and protocol acceptance
- [ ] D.1–D.7 Reconcile identity workflows, token lifecycle, authorization, KMS rotation/recovery and production WebAuthn.
- [ ] F.1–F.7 Complete outstanding initial protocol acceptance described in ROADMAP.md; transition accepted implementations to monitoring.

## Client and application
- [ ] H.1 Validate recent Canvas, Render, Elements, Events and Notification/badging changes in integrated environments; verify commits, browser tests and obsolete package deprecation.


## CF06 deferred integration and regression work
Config migration accepted; these are independent follow-ups, not blockers to Config acceptance.
- [ ] Fetch/Chrome extensions: resolve application components, assets and API requests against the configured application host rather than the extension origin; verify resource routing and network behavior.
- [ ] Workspace dependencies: reconcile stale nested Config, Elements and IndexedDB package copies and missing App-to-Apps workspace link; verify accepted source resolution and avoid duplicate Config instances within a runtime.
- [ ] App: investigate and resolve the 15 baseline integration/setup test failures, including sibling-module setup and signup getAttributeAsync expectations.
- [ ] Elements: resolve duplicate delete requests and the three existing browser events integration failures.
- [ ] Plugins: resolve the baseline global library reference persistence assertion after a call returns a value.
- [ ] Utils: investigate remaining baseline MIME mapping and file/server fixture failures.
- [ ] Native application acceptance: validate Android, iOS and Windows distributions in their respective native runtimes; distinguish packaging success from runtime acceptance.

Reported local progress is not proof of release readiness. Close tasks only with relevant source/version and test evidence; retain history in Git. Keep sensitive findings private.
