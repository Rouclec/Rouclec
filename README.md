# Asonganyi Rouclec

Backend / platform engineer. I build event-driven Go systems that move money and survive failure — gRPC APIs, async event pipelines, Postgres at the core. Based in Cameroon, working remotely.

**Go · gRPC · Protobuf · PostgreSQL · AWS · event-driven microservices**
Open to remote backend / platform roles — [LinkedIn](https://www.linkedin.com/in/asonganyi-rouclec-1baaba21b)

---

## Featured

### [restaurant-service](https://github.com/Rouclec/restaurant-service) — offline-first restaurant platform
A venue platform that keeps running when the internet drops: each venue runs a Go server on its own LAN, and the cloud only syncs when a connection is available.
- Event-driven Go — protobuf + gRPC-gateway + Server-Sent Events, Postgres via pgx/sqlc
- Exactly-one-winner concurrency on contested actions: an atomic `UPDATE`, no app-level locks
- Ships as a single Go binary that embeds its React/PWA client — one process, one deploy

## Selected work

### vsor-pay — cross-border payments platform (Go)
Lead backend contributor on a production payments system (~60k lines of Go).
- Event-driven: `users` / `transfers` / `notifications` emit protobuf mutation events to **SNS/SQS**, consumed by async workers — money movement and side-effects decoupled and retryable.
- **gRPC + grpc-gateway** behind a JSON proxy gateway: typed internal RPC and a REST surface from one definition.
- **Postgres** (pgx + sqlc), **AWS SDK v2**, infrastructure as **CloudFormation**.
- Payouts via Flutterwave and GloCurrency; **Sumsub** for KYC/AML.
- `testify`, generated mocks, and `dockertest` integration tests against real Postgres; CI on every push.

### FoodHouse — ordering & delivery backend (Go)
Lead author on a ~55k-line Go backend — ordering, vendors, delivery — with the same discipline: clear service boundaries, event-driven side-effects, a tested data layer.

## Open source
- [go-sumsub](https://github.com/Iknite-Space/go-sumsub) — Sumsub KYC/AML API client in Go
- A Go SDK for the Campay mobile-money API — going public soon

## How I work
Interface-first design (`var _ Service = (*Impl)(nil)`), constructor dependency injection, gRPC status codes done right, structured logging, and tests that hit real dependencies — not just happy paths.

## Tech
Go · gRPC · Protocol Buffers · PostgreSQL · AWS (SNS, SQS, S3, CloudFormation) · Docker · sqlc · pgx · REST · TypeScript
