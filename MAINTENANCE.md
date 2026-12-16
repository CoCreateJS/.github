# CoCreateJS Maintenance
Revision 2 — 2026-12-16

Permanent monitoring and upkeep responsibilities, not a recurring mandate to rewrite stable code. Initial implementation and acceptance remain in [ROADMAP.md](ROADMAP.md) and [TODO.md](TODO.md). Reopen actionable work only on evidence.

## M.1 External specifications and interoperability
Maintain an authoritative source inventory and subscribe to official change notifications wherever available. The following are candidate source families; subscription availability and enrollment must be verified.
| Area | Authoritative sources to monitor |
| --- | --- |
| Node.js, V8, libuv, OpenSSL | Upstream release notes, security advisories, relevant repositories and runtime API changes |
| HTML, DOM, Fetch, URL, Streams | WHATWG living standards and repository notifications |
| JavaScript | ECMA-262, TC39 proposals and implementation changes |
| CSS, browser APIs, workers, storage, Canvas | W3C working groups, WHATWG and browser release/platform status channels |
| Notifications, Push API, Badging, Service Workers | Relevant WHATWG/W3C specifications, browser changes and push-provider policies |
| Web Push | IETF RFC 8030/8188/8291/8292 and updates/errata |
| WebAuthn, passkeys, CTAP, CBOR, COSE | W3C WebAuthn, FIDO Alliance, IETF RFCs and authenticator/browser changes |
| HTTP/1.1, HTTP/2, HTTP/3, QUIC, WebSocket | IETF HTTP/QUIC working groups, RFC updates and errata |
| UDP, TCP, DNS | Relevant IETF standards, extensions, errata and security advisories; prioritize material changes over routine reviews of mature protocols |
| TLS, X.509, ASN.1, DER, PEM, CSR, ACME | IETF, relevant ITU-T standards, CA/browser policies and ACME provider announcements |
| SMTP, email, MIME, SPF, DKIM, DMARC | IETF email standards, security updates and provider delivery policies |
| OAuth, OpenID Connect | IETF OAuth and OpenID Foundation specifications/security guidance |
| MCP, JSON-RPC | Official versioned specifications, changelogs and security guidance |

Monitor IETF Datatracker working-group announcements and RFC Editor errata, official standards repositories, Node.js release/security channels and Chromium/Firefox/WebKit platform changes. Prefer official subscriptions, mailing lists, repository notifications and feeds; use periodic reconciliation when push notifications are unavailable. Record source URL, affected modules, subscription method/status, last successful delivery/check and last assessed revision.

## M.2 Reactive maintenance operations
Receive external change notifications through CoCreate email ingestion or other supported event sources. Persist and deduplicate events, preserve provenance, assess impact using application workflows/AI, and create specific TODO items when warranted. External messages are untrusted; do not allow them to authorize code execution or deployment. Review actionable findings, verify official sources and test changes before promotion. Monitor subscription health, missed events and delivery failures. Implementation and enrollment are tracked in TODO T.1–T.6.

## M.3 Performance and architecture
Continuously measure consumer-facing end-to-end latency, startup, memory, CPU, throughput, bundle size and allocation overhead. Preserve module responsibility separation, native implementations and minimal dependencies. Database B.3: optimize CRUD, planner, filtering, sorting, indexing and memory; acknowledge only after required logical operations and applicable durability guarantees. Avoid changes without measurable benefit.

## M.4 Security and reliability
Monitor vulnerabilities, authorization, token expiry/revocation, encryption, DEK/KEK rotation, root-key recovery, backups, persistence integrity, distributed consistency and operational incidents. Verify recovery and interoperability when evidence warrants. Keep sensitive findings private.

## M.5 Compatibility, testing and distribution
Maintain regression tests, independent protocol interoperability, browser/runtime compatibility, clean-host startup, x64/arm64 distribution integrity and reproducible release promotion. Maintain the CoCreate Node.js fork and QUIC-enabled x64 (x86-64/AMD64) and ARM64 (AArch64) release artifacts. Track upstream Node.js releases, security advisories, API changes, deprecations and removals, and native QUIC implementation/API/build changes. Keep the fork synchronized with upstream, assess compatibility across CoCreate modules, and rebuild and validate both architectures when adopting runtime updates. Verify QUIC availability, regression tests and release integrity before promotion. The initial builds are complete and reported working in development; independent protocol acceptance remains in TODO.md. Use official upstream notifications through M.1/M.2 and open actionable tasks only when changes warrant them.

## M.6 Documentation and ecosystem
Maintain accurate APIs, README files, examples, GitHub/npm metadata, discovery and package lifecycle/deprecation. Review dependency and module integration health.

## Policy
Record evidence, affected versions, acceptance criteria and last verified source. Stable internal implementations require no routine changes. Externally governed implementations remain monitored after initial acceptance. Reopen on standards/runtime changes, advisories, regressions, incidents or measured performance needs. Do not repeatedly audit without new evidence.
