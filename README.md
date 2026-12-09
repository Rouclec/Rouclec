# Hi, I'm Rouclec 👋

Backend engineer specializing in **Go**, distributed systems, and **fintech / payments infrastructure**. I build event-driven microservices that move money reliably — gRPC APIs, async event pipelines on AWS, and Postgres at the core. Based in Cameroon, working remotely.

- 🛠️ **Go · gRPC · Protobuf · PostgreSQL · AWS · event-driven microservices**
- 💸 Day job is payments: transfers, KYC/AML, multi-provider integrations, idempotent money movement
- 🌍 Open to remote backend / platform roles
- 📫 Reach me on [LinkedIn](https://www.linkedin.com/in/asonganyi-rouclec-1baaba21b)

---

## What I actually build

Most of my strongest work lives in private company repos, so here's what I've designed and shipped, described honestly:

### 💳 vsor-pay — cross-border payments platform (Go)
Lead backend contributor on a production payments system (~60k lines of Go).
- **Event-driven architecture**: domain services (`users`, `transfers`, `notifications`) emit protobuf mutation events to **SNS/SQS**, consumed by async workers — so money movement, notifications, and side-effects are decoupled and retryable.
- **gRPC + grpc-gateway** services behind a JSON proxy gateway, giving typed internal RPC and a REST surface from one definition.
- **Postgres with pgx + sqlc** for type-safe queries; **AWS SDK v2** throughout; infra as **CloudFormation**.
- Integrated external providers for payouts (Flutterwave, GloCurrency) and **Sumsub** for KYC/AML.
- Tested with `testify`, generated mocks, and `dockertest` integration tests against real Postgres; CI on every push.

### 🍲 FoodHouse — food ordering & delivery backend (Go)
Lead author on a ~55k-line Go backend covering ordering, vendors, and delivery flows — same discipline: service boundaries, event-driven side-effects, and a tested data layer.

### 📦 Open-source Go I can share
- **[go-sumsub](https://github.com/Iknite-Space/go-sumsub)** — Sumsub KYC/AML API client in Go.
- A Go SDK for the Campay mobile-money API (making it public soon).
- More utilities and services being cleaned up for public release.

---

## How I work
Interface-first design (`var _ Service = (*Impl)(nil)`), constructor dependency injection, gRPC status codes done properly, structured logging (`zerolog`), and tests that hit real dependencies — not just happy-path unit tests.

## Tech
`Go` · `gRPC` · `Protocol Buffers` · `PostgreSQL` · `AWS (SNS, SQS, S3, CloudFormation)` · `Docker` · `sqlc` · `pgx` · `REST` · `TypeScript`
