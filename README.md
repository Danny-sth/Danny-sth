# Denis Kudinov

**Senior Backend Engineer · Tech Lead · AI agent builder**

Backend engineer with 7+ years in fintech, banking, insurance, healthcare and blockchain: high-load services
(10K+ RPS, 1M+ events a day, products serving 108M+ clients), distributed transactions, event streaming. Today I am the
tech lead of a backend team at the Moscow Exchange and build [Duq](https://github.com/duq-ecosystem/duq), an open-source personal AI assistant, in Go.

- 🦆 Building **[Duq](https://github.com/duq-ecosystem/duq)** — a self-hosted personal AI assistant
- 👥 Tech Lead of a team of six backend engineers on a Moscow Exchange (MOEX) project
- 🌎 Based in Brazil, working remotely
- 💬 Russian (native), English (B2)

## What I am building

### [Duq](https://github.com/duq-ecosystem/duq) — self-hosted personal AI assistant

You talk to it in Telegram; it runs on your own server from one install command.

- **Go**, hexagonal architecture: the model runtime, the channel, the journal and the inbox are ports with
  replaceable adapters, and the import rules are enforced by the linter.
- **Three model engines behind one port**: Claude Code CLI, Antigravity CLI, and a native engine that calls a
  model provider's API.
- **Event-sourced conversation journal** in PostgreSQL, **NATS JetStream** inbox, **Protobuf** bus contract checked by Buf.
- **Spec-driven development**: every capability is an OpenSpec change before any code is written, implemented by TDD
  and accepted on the production installation.
- A pipeline that takes a push to production in under two minutes: lint, race-detector tests, vulnerability and
  secret scans, image build, deployment.

### [vault-sync](https://github.com/Danny-sth/vault-sync) — end-to-end encrypted Obsidian sync

Real-time sync of an Obsidian vault across devices with a zero-knowledge server and an MCP endpoint for AI assistants.

- **Java 21, Spring Boot** server; **TypeScript** Obsidian plugin; WebSocket/STOMP transport.
- **AES-256-GCM** for content and paths, keys derived on the devices only.
- Incremental sync with tombstones and conflict resolution; used daily across desktop and mobile devices.

## Experience

| Period | Company | Role | What I did |
|---|---|---|---|
| 2026 – now | Innotech (T1 Group) · Moscow Exchange (MOEX) | Tech Lead | Technical lead of a team of six backend engineers on a Moscow Exchange project: architecture, design and code review, technical decisions |
| 2023 – 2026 | IRLIX | Java/Kotlin Backend Developer | Integration layer between banking services and a blockchain for digital financial assets (Kotlin, gRPC, SAGA); a decentralized messenger on Matrix/Synapse; insurance microservices with Camunda BPMN; an OAuth 2.0 server on Spring WebFlux and Keycloak — 100K requests a day under 15 ms, 1M+ Kafka events a day |
| 2021 – 2022 | Gazprombank | Java Backend Developer / Tech Lead | UniMock, a universal mocking tool for load testing over HTTP, SOAP, gRPC, WebSocket and five message brokers; led the migration to Spring Boot (10K RPS); hired and mentored developers |
| 2020 – 2021 | Sberbank | Java Backend Developer | Real-time logistics tracking API on Spring Boot, Kafka and MongoDB — 1M+ events a day; full-text search on Apache Lucene |
| 2019 – 2020 | Care Mentor AI | QA Automation Engineer | UI and API test automation, CI with load tests for a medical-imaging AI platform |

## Stack

| Area | Technologies |
|---|---|
| Languages | Java, Kotlin, Go, TypeScript, Python, C++ |
| Backend | Spring Boot, WebFlux, Spring Security, Hibernate, gRPC, Protobuf, Camunda, Apache Camel |
| Messaging | Kafka, Kafka Streams, NATS JetStream, RabbitMQ, ActiveMQ, IBM MQ |
| Data | PostgreSQL, pgvector, MongoDB, Redis, Oracle, Elasticsearch |
| AI agents | MCP, A2A, Claude Code and Claude Agent SDK, RAG, context management, spec-driven development with AI agents |
| Platform | Kubernetes, Docker, GitHub Actions, GitLab CI, Jenkins, AWS, Grafana, ELK |
| Practice | Microservices, event sourcing, SAGA, CQRS, hexagonal architecture, TDD, system design |

## Certifications

- AWS Cloud Practitioner Essentials — Amazon, 2024
- Blockchain Specialization — Coursera, 2024
- Programming with Google Go Specialization — Coursera, 2024

## Contact

- Telegram: [@dannykudinov](https://t.me/dannykudinov)
- LinkedIn: [linkedin.com/in/danny-kudinov](https://www.linkedin.com/in/danny-kudinov)
- Email: [danny.wasth@gmail.com](mailto:danny.wasth@gmail.com)
