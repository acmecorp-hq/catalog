# Retail Hub — Product Overview & Architecture

**Product Narrative**  
Retail Hub is ACME Corp’s unified commerce backbone: a platform that lets a brand operate with the precision and reach of a world‑class distribution network. Much like how Amazon’s infrastructure standardizes catalog, ordering, payments, and logistics primitives, Retail Hub delivers those capabilities as modern, API‑first building blocks that a retailer can adopt end‑to‑end or integrate incrementally.

Retail Hub treats product and customer data as first‑class assets, orchestrates the order lifecycle with strict integrity, and exposes a stable, secure surface for web, mobile, and partner channels. It is subscription‑first by design—supporting both recurring and one‑time purchases—and it is engineered to run at scale with clear operational controls.

- **Who it serves:** Mid‑market retailers and digital brands expanding DTC and marketplace channels.
- **What it enables:** Faster product velocity, consistent customer experiences, resilient order flow, and auditable revenue.
- **How it’s built:** A polyrepo, microservices architecture across EKS, ECS, and EC2—each chosen for clear operational and scaling characteristics—fronted by a Next.js storefront and a versioned REST API.

---

## Scope & Capabilities (Phase 1)

- Customer accounts (registration, login, profile, JWT).
- Product catalog (browse, search, detail, basic inventory).
- Cart (idempotent add/update/remove).
- Orders (create from cart, status, history).
- Payments gateway abstraction (capture/authorize with deterministic outcomes for acceptance testing; PSP integrations follow).
- Reporting (daily sales aggregates and CSV exports).
- Frontend storefront (Next.js; secure session handling; API integration over HTTPS).

For detailed business requirements, see the **BRD**: [BRD.md](./BRD.md).

---

## High‑Level Architecture

```mermaid
graph TD
  A[Internet] -->|HTTPS : retail-hub.com| FEALB[ALB - Frontend/Payments]
  A -->|HTTPS : api.retail-hub.com| APIALB[ALB - EKS Ingress]
  A -->|HTTPS : reports.retail-hub.com| RPTALB[ALB - Reports]

  FEALB --> FE[ECS Fargate - Next.js Frontend]
  FEALB --> PAY[ECS Fargate - Payments]

  APIALB --> ACC[Accounts (EKS)]
  APIALB --> CAT[Catalog (EKS)]
  APIALB --> CRT[Cart (EKS)]
  APIALB --> ORD[Orders (EKS)]

  RPTALB --> RPTS[Reports (EC2)]

  subgraph Data Tier
    PG[(PostgreSQL Server)]
  end

  ACC --> PG
  CAT --> PG
  CRT --> PG
  ORD --> PG
  PAY --> PG
  RPTS --> PG
````

* **DNS**: Route 53 hosts `retail-hub.com` and subdomains.
* **TLS**: Public ACM certificates; HTTPS only.
* **Ingress (EKS)**: AWS Load Balancer Controller + ExternalDNS.
* **Secrets**: AWS Secrets Manager; IRSA/CSI on EKS, native injection on ECS, SSM on EC2.
* **Observability**: Logs to CloudWatch; metrics via Prometheus (EKS) and CloudWatch; OTEL traces to X‑Ray/CloudWatch.

---

## Service Topology & Repositories

| Service      | Responsibility                                          | Runtime       | Deploy Target   | Repository                                           |
| ------------ | ------------------------------------------------------- | ------------- | --------------- | ---------------------------------------------------- |
| **Frontend** | Next.js SSR/SSG storefront; auth flows; calls REST APIs | Node.js       | **ECS Fargate** | `https://github.com/acmecorp-hq/retail-hub-frontend` |
| **Accounts** | Registration, login, JWT, profile                       | Go/TypeScript | **EKS**         | `https://github.com/acmecorp-hq/retail-hub-accounts` |
| **Catalog**  | Products, categories, inventory reads                   | Go/TypeScript | **EKS**         | `https://github.com/acmecorp-hq/retail-hub-catalog`  |
| **Cart**     | Per‑user carts; idempotent upserts                      | Go/TypeScript | **EKS**         | `https://github.com/acmecorp-hq/retail-hub-cart`     |
| **Orders**   | Create orders from cart; state machine; calls Payments  | Go/TypeScript | **EKS**         | `https://github.com/acmecorp-hq/retail-hub-orders`   |
| **Payments** | Gateway abstraction; capture/authorize; idempotency     | Go/TypeScript | **ECS Fargate** | `https://github.com/acmecorp-hq/retail-hub-payments` |
| **Reports**  | Sales aggregates; CSV export                            | Go/TypeScript | **EC2**         | `https://github.com/acmecorp-hq/retail-hub-reports`  |

> **Data**: One PostgreSQL server with dedicated databases per service: `accounts_db`, `catalog_db`, `cart_db`, `orders_db`, `payments_db`, `reports_db`.

---

## Public Endpoints & Domains

| Hostname                 | Purpose               | Backend                              |
| ------------------------ | --------------------- | ------------------------------------ |
| `retail-hub.com`         | Next.js storefront    | ECS Fargate (Frontend) via ALB       |
| `api.retail-hub.com`     | REST API gateway host | EKS Ingress (ALB)                    |
| `pay.retail-hub.com`     | Payments service      | ECS Fargate (Payments) via ALB       |
| `reports.retail-hub.com` | Reporting UI/API      | EC2 instance(s) via ALB target group |

---

## Non‑Functional Requirements (summary)

* **Availability**: 99.5% (Phase 1); clear path to higher via Multi‑AZ DB.
* **Performance**: P95 API < 300 ms for read endpoints; zero‑downtime deploys for stateless services.
* **Security**: HTTPS only, HSTS, JWT secrets in Secrets Manager, basic rate limits at ALB.
* **Operations**: Health probes, runbooks, rollbacks, alarms on 5xx/latency/DB pressure.

---

## Documents Index

* **BRD**: [BRD.md](./BRD.md)
* **Solution & Diagrams**: [`/architecture`](./architecture)
* **ADRs**: [`/architecture/adr`](./architecture/adr)
* **API Specs**: [`/api`](./api)
* **Runbooks & SLOs**: [`/runbooks`](./runbooks)
* **Security & Compliance**: [`/compliance`](./compliance)

---

## Roadmap (extract)

* **R1 (Phase 1):** Core commerce flow (accounts → catalog → cart → orders → payments), reporting, observability, CI/CD.
* **R2:** Subscription plans & entitlements, PSP integrations, Multi‑AZ DB, managed cache, search enhancements.

---

## Contribution & Governance

* **Branching:** `main` protected; PRs required; Conventional Commits.
* **Testing:** Unit ≥ 80% in core modules; contract tests for REST; k6 performance smoke.
* **Ownership:** Product—CPO; Architecture—CTO; Platform—Cloud Platform Eng; Security—Trust & Safety.
