# CoCreateJS

### Build applications, not infrastructure.

**A general-purpose, application-agnostic JavaScript ecosystem for building, connecting, deploying, executing, and operating applications.**

CoCreateJS provides reusable client, server, data, security, networking, workflow, and agent capabilities. Applications are defined through interfaces, data, permissions, workflows, events, configuration, and integrations. The runtime supplies the reusable machinery behind them, so a new business concept does not automatically require a new server module, controller, service, or custom API endpoint.

Use configurable workflows to compose business behavior from existing capabilities. Add custom JavaScript, routes, modules, and integrations whenever a requirement calls for them. The ecosystem is JavaScript-first, modular, database-flexible, and designed to run across supported environments and infrastructure.

## Three pillars

| Pillar | Role | Start here |
|---|---|---|
| [**CoCreateClient**](https://github.com/CoCreateJS/client) | **Build and interact.** Declarative HTML and JavaScript for connected application interfaces. | `@cocreate/client` |
| [**CoCreateServer**](https://github.com/CoCreateJS/server) | **Execute and operate.** Compose application services, APIs, data, workers, and infrastructure. | `@cocreate/server` |
| [**CoCreateAgent**](https://github.com/CoCreateJS/agent) | **Understand and orchestrate.** A model-agnostic agent runtime for discovering and using authorized application capabilities. | `@cocreate/agent` |

The pillars can be adopted independently. Supporting modules provide the capabilities each application needs; no application has to use the entire ecosystem.

## Why CoCreateJS

Traditional application development often repeats server-side architecture for each product: custom endpoints, controllers, services, integrations, background jobs, and operational code. CoCreateJS aims to make much of that work composable from a shared runtime.

An application can define its domain data, interface, access rules, events, and workflows, then execute them using existing runtime capabilities. For example, registration, sign-in, account recovery, onboarding, and customer management can be modeled as workflows that use database, authentication, authorization, notification, and API operations. Dedicated code remains available where it is the clearest or necessary choice.

This is an application development model, not a claim that all applications need no custom backend code. It reduces repeated backend work while preserving unrestricted extensibility.

### JavaScript with a dual API

Use declarative HTML attributes for common interface behavior, or programmatic JavaScript when more control is appropriate. Both can connect to the same application capabilities.

```html
<form array="users" object>
  <input key="name" placeholder="Full name">
  <input key="email" type="email" placeholder="Email">
  <button actions="save">Save</button>
</form>
```

```js
await CoCreate.db.execute({
  method: "object.create",
  array: "users",
  object: { name: "Jane Doe", email: "jane@example.com" }
});
```

The exact available modules and operations depend on the client bundle, server configuration, and installed integrations. See the module repositories for API contracts.

## Quick start

Add the browser runtime to an HTML page:

```html
<script src="https://cdn.cocreate.app/latest/CoCreate.min.js"></script>
```

Or install the server runtime:

```sh
npm install @cocreate/server
```

```js
import server from "@cocreate/server";

await server.init();
```

Load modules according to the responsibilities of your application and processes. The Server repository documents initialization, configuration, and execution APIs.

## Capabilities

These are ecosystem-level descriptions of current repositories on their development branches. A capability can require configuration, a compatible runtime, and additional provider credentials.

| Capability | What it provides |
|---|---|
| **DB** | A native JavaScript document database with in-memory working data, automatic indexing, rich queries, configurable roots, and local persistence adapters. The current `@cocreate/db` README identifies distributed acquisition and complete external durability as work in progress; see status below. |
| **DNS** | An authoritative UDP/TCP DNS engine with database-backed records and a selection hook for A/AAAA answers. With suitable records and policy, DNS can place clients geographically and return eligible application addresses for direct client connections. |
| **Cluster** | Server and worker lifecycle coordination, inter-process communication, distributed messaging, discovery, and mesh communication for configured deployments. |
| **Socket** | Browser and server WebSocket interfaces for request/response execution, application messaging, cross-context delivery, and server mesh communication. Transport connectivity does not itself grant authorization. |
| **Events** | Isomorphic event registration and asynchronous dispatch, including expression-based subscriptions; browser entry points also support declarative DOM events. Separate processes require a transport such as Socket or Cluster. |
| **Worker** | JavaScript execution using Node.js Worker Threads, browser Dedicated Workers, and SharedWorkers, with host operations provided through the application context. |
| **Service Worker** | Scoped browser service worker registration and discovery, messaging, and integration points for background browser capabilities, caching, and notifications. Browser platform rules apply. |
| **Authenticate / Authorize** | Database-backed session verification and configurable permission evaluation for operations, queries, and payload fields. Authentication and authorization are separate checks. |
| **KMS** | Tenant-scoped managed key lifecycle and Web Crypto/JOSE utilities for encryption, decryption, signing, verification, and key rotation. |
| **Workflow / Evaluate** | Organization-scoped workflow records executed as structured Evaluate AST, with asynchronous operations and runtime capabilities supplied by the host. This supports configurable business logic without requiring each process to become a dedicated module. |
| **Agent** | Model-agnostic agent runtime primitives for inference, context, tool discovery and execution, persistent knowledge, and interaction with authorized application capabilities. Behavior depends on configured providers, tools, and permissions. |
| **API** | Configurable client/server external API operations, credential-aware execution, integration routing, and webhook handling. |
| **MCP** | Model Context Protocol adapter that exposes authorized Agent tools to compatible external clients. MCP delegates inference, tool definitions, context, and execution to Agent. |
| **Notification** | Browser and server notification capabilities, with delivery and persistence determined by the configured notification and storage integrations. |
| **Autoscaler** | Cloud and cluster lifecycle integrations for resource-aware scaling where supported providers, credentials, policies, and infrastructure are configured. |
| **CLI** | Development, installation, repository dependency, and operational tooling for the CoCreate ecosystem. |

Other client, server, storage, and integration modules are listed in the [repository tree](https://github.com/CoCreateJS/CoCreateJS) and the [CoCreateJS organization](https://github.com/CoCreateJS). Individual module documentation is the source for exact APIs and provider support.

## Business logic: primitives and workflows

Reusable runtime primitives handle common operations such as data access, identity, permissions, messaging, API calls, notifications, scheduling, and execution. Application workflows define how those operations combine for a particular business process.

A registration workflow, for example, can validate submitted data, create an account record, establish a session, send a verification notification, and record its outcome. Onboarding can create organization data, configure roles, and start follow-up tasks. These are examples of composition, not promises that a prebuilt workflow ships for every domain.

The application-specific behavior can evolve in configuration as business requirements change. If a workflow cannot express a requirement, custom JavaScript, a route, a module, or an external integration can extend the runtime. Application teams retain control over where that boundary sits.

## Distributed infrastructure

CoCreateJS combines authoritative DNS, server/worker execution, distributed messaging, storage, and infrastructure integrations. Their roles are distinct:

- **Authoritative DNS** answers domain queries from configured zone data. Its optional selection policy can choose among eligible A/AAAA records already in that answer, including geographic or deployment-aware choices.
- **Application traffic distribution** happens at name resolution: the client receives one or more selected addresses and connects to an application destination. DNS does not carry the subsequent application traffic.
- **TCP proxying** is a separate transport behavior for deployments that enable it. It forwards connections and is not the same as DNS selection or authoritative resolution.
- **Cluster and Socket** coordinate processes and move messages between servers; they are the distributed communication layer, not the public DNS answer or the client connection itself.
- **DB** supplies application data. Storage adapters, synchronization, and data availability depend on the selected DB/runtime configuration and the current maturity of that integration.
- **Autoscaler and cloud integrations** can provision or adjust supported resources when configured with provider access and policy.

A deployment can place DNS and application services together or use dedicated DNS nodes to direct clients to separate application fleets. Returning an eligible application address directly can avoid sending every application request through an extra proxy, reducing proxy bandwidth, network hops, and associated compute overhead. DNS caching means placement is reconsidered according to resolver and client caching behavior, not on every request. Health, eligibility, TTL, retry, and failover policy remain deployment concerns.

Geographic placement, distributed data availability, and dynamic scaling are composed from these modules and their integrations; they are not one indivisible service. CoCreateJS is designed to preserve infrastructure choice and can be extended for supported clouds and self-managed environments.

## Agent and authorized automation

CoCreateAgent connects model-driven reasoning to application data, tools, workflows, interfaces, and infrastructure through configured capabilities. It is model-agnostic: provider selection and inference configuration are deployment choices. Agent can discover and execute tools made available to it, retain configured context, and participate in application workflows.

CoCreateMCP adapts Agent capabilities for compatible external AI clients. It does not bypass application permissions: tools and operations must be configured and authorized by the host application. Agent is optional; ordinary runtime and application behavior does not require model inference.

```text
People and applications ── CoCreateClient ─┐
                                           │
Models / external clients ─ CoCreateAgent ─┼─ authorized tools and workflows
                         └──── CoCreateMCP ┘                 │
                                                            v
                                   CoCreateServer ─ DB / APIs / events / workers
                                         │
                               Cluster / Socket / DNS / infrastructure
```

## Architecture and adoption

```text
                 CoCreateJS application
                           │
         ┌─────────────────┼─────────────────┐
         v                 v                 v
   CoCreateClient    CoCreateServer    CoCreateAgent
   Build and         Execute and       Understand and
   interact          operate           orchestrate
         └─────────────────┼─────────────────┘
                           v
       Data · Identity · Permissions · Workflows
       Events · APIs · Notifications · Workers
                           │
                           v
    DNS · Cluster · Socket · Storage · Cloud integrations
```

The diagram shows capability relationships, not a mandatory dependency graph. Adopt the pieces that fit: use the client with another backend, add server modules to an existing application, use external databases, or connect an Agent through authorized tools. The JavaScript runtime remains extensible through custom code and integrations.

## Project repositories

| Project | Repository | Package |
|---|---|---|
| CoCreateJS | [CoCreateJS/CoCreateJS](https://github.com/CoCreateJS/CoCreateJS) | Ecosystem and workspace |
| CoCreateClient | [CoCreateJS/client](https://github.com/CoCreateJS/client) | `@cocreate/client` |
| CoCreateServer | [CoCreateJS/server](https://github.com/CoCreateJS/server) | `@cocreate/server` |
| CoCreateAgent | [CoCreateJS/agent](https://github.com/CoCreateJS/agent) | `@cocreate/agent` |
| CoCreateDB | [CoCreateJS/db](https://github.com/CoCreateJS/db) | `@cocreate/db` |
| CoCreateDNS | [CoCreateJS/dns](https://github.com/CoCreateJS/dns) | `@cocreate/dns` |
| CoCreateWorkflow | [CoCreateJS/workflow](https://github.com/CoCreateJS/workflow) | `@cocreate/workflow` |
| CoCreateMCP | [CoCreateJS/mcp](https://github.com/CoCreateJS/mcp) | `@cocreate/mcp` |

The workspace also includes modules for Cluster, Socket, Events, Worker, Service Worker, Authenticate, Authorize, KMS, API, Notification, Autoscaler, Evaluate, CLI, and many client capabilities. Find implementation and API documentation in each repository.

## Implementation status

This overview was checked against the local development-branch repositories available in this workspace. Most modules have implementation and module-level documentation, but that does not mean every capability is production-ready in every combination of providers and deployment settings.

**CoCreateDB is explicitly in development.** Its current README describes the Next implementation and says complete external durability, distributed acquisition, and production integration remain separate work. Treat DB as an evolving capability and consult its status/specifications before relying on production guarantees.

For DNS placement, autoscaling, cloud lifecycle operations, Agent inference, notification delivery, and distributed storage, behavior depends on configuration, integrations, credentials, and deployment. Consult the module README and specifications for the implemented scope. This ecosystem overview avoids describing planned or deployment-dependent behavior as universally available.

## Design principles

- Build applications, not infrastructure.
- Define applications through interfaces, data, permissions, workflows, events, configuration, and integrations.
- Compose business behavior from reusable primitives; keep custom code available.
- Support declarative HTML and programmatic JavaScript.
- Keep modules independently useful and applications agnostic.
- Preserve database and infrastructure choice.
- Make real-time, distributed, and offline capabilities composable.
- Make agent access explicit and authorized; keep intelligence optional to ordinary execution.

## Contributing and license

CoCreateJS is open source. Before contributing, review the relevant repository's issues, documentation, contribution guide, and license. The main project is distributed under AGPL-3.0; individual repositories may have their own license files and notices.

- [Documentation](https://cocreatejs.com/docs)
- [GitHub organization](https://github.com/CoCreateJS)
- [Website](https://cocreatejs.com)
