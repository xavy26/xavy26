# Luis Paredes Cuenca

**Software Engineer · Backend & Software Architecture · Expanding into AI Engineering and Agentic Systems**

Loja, Ecuador · Software Engineer at [DIGO SAS](https://github.com/DIGOAI) since August 2023 · [Portfolio](https://xavy26.github.io/) ([ES](https://xavy26.github.io/) / [EN](https://xavy26.github.io/en/))

---

## About

I design and build backend systems for production products: NestJS microservices that talk over NATS, APIs backed by PostgreSQL and MongoDB, Redis for caching and coordination, and the mobile and web clients that sit on top of them. I also ship the Flutter apps that consume those services, so I work on both sides of an API contract.

I am now building a second specialization in **AI engineering**, with a focus on agentic systems that plug into existing enterprise software. That work is in progress; the [Current focus](#current-focus) section says exactly where it stands.

## Core engineering expertise

| Area | What I work on |
|---|---|
| **Backend architecture** | Microservices with an API gateway, request/response and event messaging over NATS, layered and clean-architecture module design, SOLID |
| **Data** | PostgreSQL (TypeORM, migrations, transactional stock and ledger-style models), MongoDB (Mongoose, transactions), Redis / Valkey for caching, sessions and idempotency |
| **Real-time and integration** | Socket.IO, server-sent events, Firebase Cloud Messaging, third-party payment, invoicing and messaging APIs |
| **Infrastructure** | Docker and Docker Compose, DigitalOcean (App Platform, Droplets, Spaces), Dokploy, CI/CD and release automation |
| **Mobile** | Flutter and Dart with Riverpod and BLoC, Dio-based API clients, push notifications, thermal-printer integration |

## Technology stack

| Category | Technologies |
|---|---|
| **Languages** | TypeScript, JavaScript, Dart, Python (intermediate), SQL |
| **Backend** | Node.js, NestJS, Express.js, TypeORM, Mongoose, Socket.IO |
| **Messaging and caching** | NATS, Redis, Valkey |
| **Databases** | PostgreSQL, MongoDB |
| **Cloud and DevOps** | Docker, Docker Compose, DigitalOcean, Dokploy, GitHub Actions |
| **Mobile** | Flutter, Riverpod, BLoC, GoRouter, Dio, Firebase Cloud Messaging |
| **Observability** | Prometheus metrics, structured logging with request-ID propagation |
| **AI (learning)** | Python, FastAPI, LangChain, LangGraph, Model Context Protocol (MCP), RAG |

## Selected engineering projects

### Piatti: multi-tenant restaurant management platform *(company product, private repositories)*

Piatti is a point-of-sale and operations platform for restaurants, built at DIGO. The code is proprietary, so this is a high-level description of the architecture and of my part in it. A longer write-up is in [`piatti-case-study`](https://github.com/xavy26/piatti-case-study).

```mermaid
flowchart LR
    C["Flutter POS / KDS apps<br/>Web apps"] -->|"HTTP · Socket.IO · FCM"| G["API gateway"]
    G -->|NATS| A["Auth"]
    G -->|NATS| T["Tenant & catalog"]
    G -->|NATS| O["Orders"]
    G -->|NATS| B["Billing"]
    G -->|NATS| R["Reports"]
    G -->|NATS| I["Inventory"]
```

- **Architecture:** a single gateway as the HTTP entry point, domain services behind it communicating over NATS, per-request user context propagated through message headers, and consistent error mapping between services and HTTP.
- **Data:** a mix of MongoDB and PostgreSQL chosen per service, with Redis for caching and coordination.
- **Real time:** order and table events pushed to the POS and kitchen-display apps over Socket.IO and Firebase Cloud Messaging.
- **My contribution:** I am a core contributor to the backend services (gateway, tenant, order, billing, reporting, inventory) and to the Flutter point-of-sale application and kitchen-display app. My work spans service design, messaging contracts, data modeling and client integration.

### [`DIGOAI/piatti-common-lib`](https://github.com/DIGOAI/piatti-common-lib): shared NestJS library (public)

Open-source library used by the Piatti microservices: a NATS/Redis transport module, Prometheus metrics for HTTP and message handlers, and logging with request-ID propagation. Maintained by the DIGO team; I contribute to it.

### [`nest-template`](https://github.com/xavy26/nest-template): NestJS API starter

JWT authentication, role-based guards, TypeORM on PostgreSQL, validated environment configuration, Swagger and a global exception filter. A starter for new services; its README lists what still needs hardening before production.

### [`flutter-riverpod-template`](https://github.com/xavy26/flutter-riverpod-template): Flutter clean-architecture starter

Feature-first Flutter skeleton: Riverpod, GoRouter and domain / infrastructure / presentation layers per feature. A structural starting point rather than a finished app.

## Current focus

I am building toward AI engineering while continuing to work as a backend engineer. Status, stated plainly:

| Topic | Status |
|---|---|
| Python, FastAPI | Intermediate |
| LLM engineering and RAG | Learning; no production system to show yet |
| LangChain and LangGraph | Learning |
| Multi-agent orchestration, MCP | Learning |
| Connecting agents to enterprise systems | **Goal.** The overlap with my backend work (messaging, APIs, multi-tenant data) is where I expect to add the most value |

Projects that come out of this will be published here as they become real, with their status stated clearly.

## Professional experience

**Software Engineer · DIGO SAS** · August 2023 to present
Backend services in NestJS and Node.js, Flutter applications, deployment on DigitalOcean with Docker, and integration with payment, electronic-invoicing and messaging providers.

## Contact

- Portfolio: [xavy26.github.io](https://xavy26.github.io/) (experience and projects, Spanish and English)
- LinkedIn: [luis-paredes-cuenca](https://www.linkedin.com/in/luis-paredes-cuenca/)
- GitHub: [@xavy26](https://github.com/xavy26)
- Open an issue on any of the public repositories above.

*Most of my professional work lives in private company repositories, so this profile's public activity understates it.*
