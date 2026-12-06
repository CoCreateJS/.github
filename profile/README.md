# CoCreateJS

### Build applications, not infrastructure.

CoCreateJS is a general-purpose, application-agnostic JavaScript ecosystem for building, connecting, deploying, executing, and operating applications. It combines reusable client, server, data, security, networking, workflow, and agent capabilities so teams can define applications through interfaces, data, permissions, events, configuration, integrations, and workflows.

Developers can introduce new business concepts without automatically creating a dedicated backend module, controller, service, or API endpoint. Configurable workflows compose existing runtime capabilities into processes such as registration, sign-in, account recovery, onboarding, and customer management. Custom JavaScript, routes, modules, and integrations remain available whenever a requirement calls for them.

## Three pillars

- **[CoCreateClient](https://github.com/CoCreateJS/client) — Build and interact.** Declarative HTML and JavaScript for connected application interfaces.
- **[CoCreateServer](https://github.com/CoCreateJS/server) — Execute and operate.** A modular runtime for application services, APIs, data, workers, and infrastructure.
- **[CoCreateAgent](https://github.com/CoCreateJS/agent) — Understand and orchestrate.** A model-agnostic agent runtime connecting intelligence to authorized application data, tools, workflows, interfaces, and infrastructure.

Use each pillar independently or compose them. CoCreateAgent is optional; the runtime operates without model inference.

## Shared runtime capabilities

The ecosystem includes native document storage and indexing (DB), authoritative DNS with configurable application destination selection, Cluster and Socket communication, isomorphic Events, client and server Workers, Service Worker support, session authentication, operation authorization, cryptographic key management (KMS), configurable workflows and structured Evaluate execution, external API integrations, MCP access for compatible AI clients, notifications, cloud and cluster scaling integrations, and CLI tooling.

These capabilities are modular. Provider support, data distribution, cloud operations, and delivery behavior depend on the modules and configuration used in a deployment. CoCreateDB's current development README identifies complete external durability, distributed acquisition, and production integration as work in progress; see the module documentation for current guarantees and API details.

## Distributed applications

CoCreateDNS answers authoritative queries and can select among eligible application addresses already present in A/AAAA records. Clients then connect directly to the returned application destination; DNS does not proxy application traffic. TCP proxying is a separate optional transport role. Cluster and Socket coordinate distributed processes and messaging. DB, Autoscaler, and cloud integrations provide additional data and infrastructure capabilities according to their implementation and configuration.

This composition supports geographic placement and can reduce proxy hops, bandwidth, and compute overhead when direct DNS placement replaces application-level proxying. DNS caching and deployment health policies still govern how quickly placement changes take effect.

## Start exploring

- [Main project and architecture](https://github.com/CoCreateJS/CoCreateJS)
- [CoCreateClient](https://github.com/CoCreateJS/client) · `@cocreate/client`
- [CoCreateServer](https://github.com/CoCreateJS/server) · `@cocreate/server`
- [CoCreateAgent](https://github.com/CoCreateJS/agent) · `@cocreate/agent`
- [CoCreateDB](https://github.com/CoCreateJS/db) · `@cocreate/db`
- [CoCreateDNS](https://github.com/CoCreateJS/dns) · `@cocreate/dns`
- [CoCreateWorkflow](https://github.com/CoCreateJS/workflow) · `@cocreate/workflow`
- [CoCreateMCP](https://github.com/CoCreateJS/mcp) · `@cocreate/mcp`
- [Documentation](https://cocreatejs.com/docs)

The main repository contains the broader module and storage ecosystem. Individual repositories document their supported APIs and implementation status.
