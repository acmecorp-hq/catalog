# Retail Hub — Business Requirements Document (BRD)

**Version:** 1.0
**Date:** August 27, 2025
**Domain:** `retail-hub.com` (placeholder; will be replaced)
**Primary Goal:** Demonstrate a production‑grade, cloud‑native, microservice architecture running across **EKS**, **ECS**, and **EC2**, with a single PostgreSQL server hosting multiple per‑service databases, a Next.js web front end, REST APIs, HTTPS everywhere, and Route 53–managed DNS.

---

## 1) Executive Summary

Retail Hub is a simplified but realistic retail platform that showcases how to split workloads across **Kubernetes (EKS)**, **container orchestration without K8s (ECS Fargate)**, and **traditional VM (EC2)**—and why. It includes a Next.js storefront, a small set of core domain microservices (accounts, catalog, cart, orders), and auxiliary services (payments, reporting). All services use REST over HTTPS with simple username/password authentication (no OAuth/OIDC) to keep the focus on end‑to‑end web communication and platform choices.

We will operate with a **single PostgreSQL server** that hosts **one database per microservice**. The public edge uses **AWS ALBs** with **ACM** certificates and **Route 53** DNS. On EKS we’ll employ **AWS Load Balancer Controller** and **ExternalDNS**. We will demonstrate how to attach **EC2‑hosted services** to load balancers via **target groups**, and when to use the same vs different ALBs.

---

## 2) Scope

* **In scope**

  * One web frontend (Next.js).
  * Six microservices with simple REST APIs and per‑service Postgres databases.
  * Mixed placement: EKS, ECS Fargate, EC2—with clear justification.
  * Public DNS & TLS, Route 53 zones/records, ACM certs, HTTPS.
  * EKS add‑ons: ExternalDNS; (cert‑manager available for internal certs if/when needed).
  * CI/CD & IaC outlines, basic observability, backups/DR, autoscaling strategies.
* **Out of scope (for initial release)**

  * Complex auth (SSO, OAuth), payment gateway integrations with real processors.
  * Multi‑region active/active.
  * Event buses and CQRS/ES; advanced search.
  * Non‑Postgres datastores (NoSQL, cache) and async messaging (Kafka/SQS) beyond stubs.

---

## 3) Stakeholders & RACI

| Role                     | Responsibility                                                         |
| ------------------------ | ---------------------------------------------------------------------- |
| Product Owner (you)      | Backlog, scope, acceptance criteria, release approvals                 |
| Principal Architect (me) | Platform & service architecture, non‑functional requirements, patterns |
| Backend Leads            | Service implementation, APIs, DB schemas                               |
| Frontend Lead            | Next.js storefront                                                     |
| DevOps/Platform          | EKS/ECS/EC2, IaC, CI/CD, DNS/TLS, observability                        |
| Security                 | Secrets, basic hardening, reviews                                      |

---

## 4) Goals & Success Metrics

* **Primary goals**

  * Demonstrate *why* (and *how*) different parts run on **EKS** vs **ECS** vs **EC2**.
  * Serve production‑grade HTTPS traffic on the public internet under `retail-hub.com`.
  * Clear, documented **service boundaries**, APIs, and end‑to‑end request flows.

* **KPIs**

  * Cold start to first successful checkout path (mock payments) < **3 seconds** P50, < **6 seconds** P95.
  * Home page P95 TTFB < **400 ms**, API P95 latency < **300 ms** (non‑DB heavy).
  * Availability target: **99.5%** (single‑AZ DB is the gating factor for now).
  * Zero‑downtime deploys for stateless services (rolling/blue‑green).

---

## 5) Assumptions & Constraints

* **PostgreSQL**: single server (RDS or EC2—see §14.4), **multiple databases** (one per microservice).
* **Auth**: username/password, JWT session token; no SSO.
* **Traffic**: low‑to‑moderate (demo), bursty allowed; vertical headroom on DB.
* **Regions**: single AWS region (e.g., `us-east-1`) initially.
* **IaC**: Terraform for infra (VPC, DNS, ALBs, EKS, ECS, EC2).
* **Containers**: Built once, deployed to EKS/ECS as applicable; images stored in ECR.

---

## 6) Internal Alignment (PO ↔ PA)

* **PO**: Keep the product simple—clear user flows (browse → add to cart → checkout), visible resilience and HTTPS; don’t drown in platform complexity.
* **PA**: We’ll keep the domain simple but still exhibit real trade‑offs: Kubernetes for high‑QPS, tightly‑integrated API services; ECS for simple stateless tasks and operational ease; EC2 to illustrate legacy/host‑bound workloads and ALB target‑group integration.

**Decision**:

* Core transactional services (Accounts, Catalog, Cart, Orders) → **EKS**.
* Payments (mock), Frontend (Next.js) → **ECS Fargate** (fast ops, autoscaling, great fit for stateless web).
* Reports (legacy, host‑bound example) → **EC2** with systemd service, attached to ALB via target group.

---

## 7) High-Level System Overview

### 7.1 Services (6)

| Service             | Responsibility                                  | Placement       | Why here?                                                                                                                |
| ------------------- | ----------------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Accounts**        | Registration, login, JWT issuance, profile      | **EKS**         | High‑QPS, low latency, fine‑grained autoscaling; benefits from K8s primitives (HPA, PodDisruptionBudgets, zero‑downtime) |
| **Catalog**         | Products, categories, search by facets (simple) | **EKS**         | Stateful-ish reads, caching opportunities, predictable scaling on K8s                                                    |
| **Cart**            | Per‑user carts, add/remove items                | **EKS**         | Session‑heavy service, tight integration with other APIs, scale on HPA                                                   |
| **Orders**          | Create/track orders, orchestrate with Payments  | **EKS**         | Transactional core; co‑located with other APIs on K8s for latency/observability                                          |
| **Payments (mock)** | Tokenize & “charge” (simulated), idempotency    | **ECS Fargate** | Statelss, simple autoscaling; demonstrates ECS strengths and isolation from K8s                                          |
| **Reports**         | Simple sales reports, CSV export                | **EC2**         | Demonstrate VM‑bound/legacy workloads; controlled OS deps; attached to ALB via target group                              |

**Frontend**: **Next.js** storefront (SSR/SSG hybrid) → **ECS Fargate**.

### 7.2 Data

* Single **PostgreSQL** server, with databases: `accounts_db`, `catalog_db`, `cart_db`, `orders_db`, `payments_db`, `reports_db`.
* Each service has its **own DB user**, **least‑privilege** role, and **dedicated DB** (no cross‑DB writes).

### 7.3 Public Endpoints & DNS

* `https://retail-hub.com`  → Next.js (ECS)
* `https://api.retail-hub.com` → Core APIs (EKS Ingress/ALB)
* `https://pay.retail-hub.com` → Payments (ECS)
* `https://reports.retail-hub.com` → Reports (EC2)

---

## 8) Functional Requirements (per service)

> All APIs are REST/JSON; transport is HTTPS; auth via `Authorization: Bearer <JWT>` except `/auth/login` which accepts username/password.

### 8.1 Accounts (EKS)

* **Endpoints**

  * `POST /auth/register` → {username, email, password}
  * `POST /auth/login` → returns JWT (HS256), expiry 24h
  * `GET /users/me` (auth) → profile
  * `PUT /users/me` (auth) → update profile
* **Data**

  * Users(id, username, email, password\_hash, created\_at)
  * Password hashing: bcrypt/argon2; lockout on repeated failures
* **Rules**

  * Unique username/email; basic password policy; issue short‑lived JWT refreshable via login

### 8.2 Catalog (EKS)

* **Endpoints**

  * `GET /catalog/products?query=&category=&page=&size=`
  * `GET /catalog/products/{id}`
  * `POST /catalog/products` (admin flag)
  * `PUT /catalog/products/{id}` (admin)
* **Data**

  * Products(id, name, description, price\_cents, sku, category, inventory\_qty)

### 8.3 Cart (EKS)

* **Endpoints**

  * `GET /cart` (auth)
  * `POST /cart/items` (product\_id, qty)
  * `PUT /cart/items/{item_id}` (qty)
  * `DELETE /cart/items/{item_id}`
* **Rules**

  * Idempotent upserts by (user\_id, product\_id)

### 8.4 Orders (EKS)

* **Endpoints**

  * `POST /orders` (auth) → creates order from cart; calls Payments
  * `GET /orders/{id}`
  * `GET /orders` (auth) → list user orders
* **Rules**

  * Reserve inventory on create; mark paid on successful payment callback
  * Idempotency key via header `Idempotency-Key`

### 8.5 Payments (ECS)

* **Endpoints**

  * `POST /payments/intents` → {order\_id, amount\_cents} → {status=authorized|failed}
  * `POST /payments/capture` → {payment\_intent\_id}
* **Rules**

  * All mock; no external PSP; service returns deterministic responses for demo/test
  * Idempotency by `Idempotency-Key`

### 8.6 Reports (EC2)

* **Endpoints**

  * `GET /reports/sales?from=&to=` → aggregates by day
  * `GET /reports/sales.csv?from=&to=` → downloadable CSV
* **Rationale**

  * Shows how a VM‑based legacy/reporting app is published behind the same public DNS/TLS model

### 8.7 Frontend (Next.js on ECS)

* Flows:

  * Browse catalog, product detail, add to cart, checkout (calls Orders → Payments), view orders.
* Auth:

  * Simple login form → obtain JWT → store in **secure httpOnly cookie** (preferred) or in-memory.

---

## 9) Non‑Functional Requirements

* **Availability**: 99.5% (DB single‑AZ bottleneck acknowledged)
* **Performance**: See KPIs; P95 < 300 ms for API reads without DB contention
* **Scalability**:

  * EKS: HPA (CPU/requests), Cluster Autoscaler
  * ECS: Service autoscaling by CPU/reqs
  * EC2: Manual or ASG (Reports can be N=1 to start)
* **Security**:

  * HTTPS only; HSTS; strong ciphers (ALB defaults)
  * Secrets in **AWS Secrets Manager** (mounted into EKS via CSI Driver; into ECS tasks via native integration; into EC2 via SSM)
  * JWT signing key in Secrets Manager
* **Observability**:

  * Logs: Fluent Bit (EKS) → CloudWatch; FireLens (ECS) → CloudWatch; EC2 syslog/journald → CloudWatch Agent
  * Metrics: Prometheus on EKS (basic), CloudWatch Container Insights; EC2 CloudWatch Agent
  * Tracing: OpenTelemetry SDKs → OTLP collector on EKS → CloudWatch/X-Ray (lightweight)
* **Compliance/Privacy**:

  * No PII beyond email/username; no payment data

---

## 10) Platform Placement Rationale (EKS vs ECS vs EC2)

| Workload                            | Chosen Platform | Why it fits                                                                                                                            |
| ----------------------------------- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Accounts, Catalog, Cart, Orders** | **EKS**         | Tight inter‑service traffic, K8s autoscaling/HPA, rich ingress control, shared observability, rolling updates, PDBs, NetworkPolicies   |
| **Payments (mock)**                 | **ECS Fargate** | Very simple stateless compute, least ops, per‑service autoscaling, rapid scale‑to‑zero patterns possible                               |
| **Reports**                         | **EC2**         | Demonstrates VM‑based legacy/OS‑bound workloads; easier to install PDF tooling, cron, system packages; direct target‑group integration |
| **Frontend (Next.js)**              | **ECS Fargate** | Web app with simple scaling; no K8s complexity; quick build‑and‑run                                                                    |

> **What would push a service to EC2?** OS‑level dependencies that are awkward to containerize, licensing or device needs, shared filesystem requirements without EFS, or existing legacy apps that are costly to refactor.
> **What would push a service to EKS?** High request volumes, need for advanced rollout strategies (canary, A/B), multi‑container pods/sidecars, service mesh, or platform consistency.
> **What would push a service to ECS?** Simple stateless HTTP workers, batch jobs, or when teams want managed container orchestration without K8s overhead.

---

## 11) Networking, DNS & TLS

### 11.1 VPC

* 3 public + 3 private subnets across 3 AZs; NAT Gateways for private egress.

### 11.2 DNS (Route 53)

* Hosted zone: `retail-hub.com`
* Records:

  * `A/AAAA retail-hub.com` → **ALB (ECS Frontend)**
  * `A/AAAA api.retail-hub.com` → **ALB (EKS Ingress)**
  * `A/AAAA pay.retail-hub.com` → **ALB (ECS Payments)** *(may share with frontend ALB, see §12)*
  * `A/AAAA reports.retail-hub.com` → **ALB (EC2 Reports)** *(can share, see §12)*

### 11.3 TLS Certificates

* **ACM** public certificates for `retail-hub.com` and `*.retail-hub.com` (DNS validation).
* **EKS**: Prefer terminating TLS at **ALB** via AWS Load Balancer Controller annotations to reference ACM cert.
* **cert‑manager** (in EKS): available for internal dashboards/services if needed later (e.g., Grafana), not required for public endpoints.
* **HTTP→HTTPS redirects** at ALB listener rules.

---

## 12) Load Balancing Patterns (Same vs Different ALBs)

**Recommended (clear ownership, fewer clashes):**

* **Separate public ALBs**:

  * **ALB‑EKS** managed by **AWS Load Balancer Controller** for `api.retail-hub.com`.
  * **ALB‑ECS** managed by Terraform for `retail-hub.com` (frontend) and optionally `pay.retail-hub.com`.
  * **ALB‑EC2** managed by Terraform for `reports.retail-hub.com` (or share ALB‑ECS with a distinct listener rule and target group).

**Option: Share one ALB for ECS + EC2**

* Create single **ALB‑APP** with:

  * **443 listener** + **ACM cert**
  * **Listener rules**:

    * Host `retail-hub.com` → TG `frontend-ecs`
    * Host `pay.retail-hub.com` → TG `payments-ecs`
    * Host `reports.retail-hub.com` → TG `reports-ec2` (target type = **instance** or **ip**)
* **EKS traffic stays on its own ALB** to avoid controller ownership conflicts.
  *(Sharing the same ALB between EKS and ECS is possible but brittle, because AWS LBC expects to manage the lifecycle of its ALB. We’ll keep them separate for clarity.)*

**Attaching EC2 backends:**

* Create Target Group (`aws_lb_target_group`) with `target_type = instance` (or `ip`) and register EC2 instance(s).
* Add listener rule: `HostHeader == reports.retail-hub.com` → forward to TG.

---

## 13) EKS Architecture (Core APIs)

* **Cluster**: Managed EKS; 2–3 node groups (e.g., general, compute‑optimized).
* **Ingress**: AWS Load Balancer Controller; one **public ALB** for `api.retail-hub.com`.
* **DNS**: ExternalDNS watches Ingress, creates/updates Route 53 records.
* **Scaling**:

  * HPA on CPU or request rate
  * Cluster Autoscaler on node groups
* **Security**:

  * IRSA for controller/service accounts
  * NetworkPolicies between namespaces
  * Secrets via Secrets Store CSI (AWS Secrets Manager)
* **Deploys**: Rolling updates; canary via progressive delivery later.

---

## 14) Data Architecture

### 14.1 PostgreSQL Layout (single server, multiple DBs)

* `accounts_db`, `catalog_db`, `cart_db`, `orders_db`, `payments_db`, `reports_db`
* Each service gets **own user**, **own DB**, **migrations** run per service.

### 14.2 Connectivity & Secrets

* Connection strings stored in **AWS Secrets Manager**.
* EKS: mount via CSI; ECS: task env from Secrets Manager; EC2: pulled via SSM/agent.

### 14.3 Backups/DR

* **Nightly logical backups** (pg\_dump) to S3 + **daily EBS/RDS snapshots**.
* RPO ≤ 24h; RTO ≤ 4h (manual restore + DNS swap).

### 14.4 Hosting Choice

* Prefer **Amazon RDS for PostgreSQL (single‑AZ)** for operational simplicity.

  * If demonstration of EC2 DB management is desired, run **Postgres on EC2** (gp3 EBS, 1× primary) and keep the same backup plan.

---

## 15) Security Model (Basic)

* **AuthN**: `POST /auth/login` returns JWT (HS256), 24h expiry; stored as **httpOnly secure cookie** or bearer token (cookie preferred).
* **AuthZ**: per‑resource checks; simple `role` field for admin endpoints.
* **Transport**: HTTPS only; HSTS.
* **Headers**: Standard security headers (CSP for frontend, X‑Content‑Type‑Options, etc.).
* **Password**: bcrypt/argon2, 10 failed attempts → temporary lockout.

---

## 16) Observability & Operations

* **Logging**:

  * EKS: Fluent Bit → CloudWatch Logs (per namespace/service streams).
  * ECS: FireLens → CloudWatch.
  * EC2: CloudWatch Agent (journald/nginx/app logs).
* **Metrics**:

  * EKS Prometheus (basic) + Grafana; CloudWatch Container Insights.
  * ECS/EC2: CloudWatch metrics/dashboards.
* **Tracing**:

  * OpenTelemetry SDKs → OTel Collector on EKS → X‑Ray/CloudWatch.
* **Alerts**: Latency SLO breaches, HTTP 5xx rate, DB CPU/storage, ALB 4xx/5xx spikes.

---

## 17) CI/CD & IaC

* **IaC**: Terraform modules for:

  * VPC, EKS, ECS cluster/services, EC2 (Reports), ALBs, Target Groups, Route 53, ACM, RDS/EC2 Postgres.
* **Build**:

  * Dockerfiles per service (multi‑stage), push to ECR.
* **Deploy**:

  * EKS: kubectl/Helm with GitHub Actions/Azure DevOps/Jenkins.
  * ECS: task definition updates + service deploy (minimum healthy percent 100/200).
  * EC2 Reports: AMI bake or user‑data + systemd; rolling via ASG (N=1 start).

---

## 18) Environments

* **dev** → low cost, permissive, feature branches ok.
* **staging** → production‑like; full DNS on subdomain (`staging.retail-hub.com`).
* **prod** → controlled approvals; change freeze windows optional.

---

## 19) Availability, Capacity, Performance

* **Starting sizes (illustrative)**:

  * EKS nodes: 3× m6i.large
  * ECS Fargate: 0–2 tasks per service (auto‑scale)
  * EC2 Reports: 1× t3.small
  * Postgres: RDS db.m6g.large (or EC2 c7g.large + gp3)
* **Concurrency**: Aim 500 RPS aggregate read; 50 RPS write without degradation.

---

## 20) API Contract & Versioning

* Versioned under `/v1/…`
* Backwards‑compatible changes only within v1; breaking changes → v2 paths
* **Idempotency‑Key** for POSTs that create resources (Orders, Payments)

---

## 21) Failure Modes & Edge Cases

* **DB unavailability** → APIs return 503 with `Retry-After`; circuit‑breaker in clients.
* **Payments mock failure** → Orders remain `pending_payment`, show retriable status.
* **JWT expiry** → 401; frontend forces re‑login.
* **Cert rotation** → ACM auto‑renew (DNS‑validated); no downtime.
* **DNS changes** → Route 53 TTLs 60s for cutovers; staged blue/green where applicable.

---

## 22) Testing & Acceptance

* **Unit tests** for all services (≥80% lines in core modules).
* **Contract tests** for REST between FE ↔ APIs.
* **Smoke**: health checks per service (`/healthz`, `/readyz`).
* **E2E**: Happy path (register, login, browse, add to cart, checkout).
* **Performance**: k6/Gatling scenarios to validate KPIs.
* **Security**: basic static analysis (SAST), dependency scanning.

**Acceptance Criteria (PO)**

1. Public HTTPS endpoints resolve under `retail-hub.com` and subdomains.
2. Full checkout path works with mocked payments in **prod**.
3. Reports endpoint serves CSV from EC2 behind ALB.
4. Clear docs show **why** each service runs on EKS/ECS/EC2 and how to attach EC2 to ALB.
5. Terraform plans are reproducible; deployments are automated; logs and basic dashboards available.

---

## 23) Delivery Plan (Milestones)

1. **M0** – Foundations: VPC, Route 53, ACM, ECR, Terraform scaffolding.
2. **M1** – Data tier: RDS/EC2 Postgres, Secrets Manager, backups.
3. **M2** – EKS baseline: cluster, LBC, ExternalDNS; deploy Accounts + Catalog.
4. **M3** – ECS baseline: cluster/services; deploy Frontend + Payments.
5. **M4** – EC2 Reports service + ALB target group + DNS.
6. **M5** – Cart + Orders on EKS; end‑to‑end checkout flow.
7. **M6** – Observability, load testing, docs, handoff.

---

## 24) Appendix A — Path & Host Routing Examples

**EKS ALB (managed by AWS LBC) — `api.retail-hub.com`**

* `/v1/accounts/*` → `svc/accounts`
* `/v1/catalog/*` → `svc/catalog`
* `/v1/cart/*` → `svc/cart`
* `/v1/orders/*` → `svc/orders`

**ECS/EC2 ALB (Terraform‑managed)**

* Host: `retail-hub.com` → TG `frontend-ecs`
* Host: `pay.retail-hub.com` → TG `payments-ecs`
* Host: `reports.retail-hub.com` → TG `reports-ec2`

---

## 25) Appendix B — Minimal Data Models (sketch)

* **accounts\_db.users**(id, username, email, password\_hash, created\_at)
* **catalog\_db.products**(id, name, description, price\_cents, sku, category, inventory\_qty, created\_at)
* **cart\_db.carts**(id, user\_id, created\_at), **cart\_db.items**(id, cart\_id, product\_id, qty)
* **orders\_db.orders**(id, user\_id, total\_cents, status, created\_at)
* **payments\_db.payment\_intents**(id, order\_id, amount\_cents, status, idempotency\_key, created\_at)
* **reports\_db.daily\_sales**(sale\_date, total\_orders, total\_revenue\_cents)

---

## 26) Appendix C — Technology Choices

* **Frontend**: Next.js (TypeScript), SSR/SSG; deploy on ECS Fargate (Node 20 runtime).
* **Backend services**: TypeScript (Fastify/Nest) or Go (Gin/Fiber)—choose one stack consistently for speed; REST with OpenAPI specs.
* **Container builds**: Multi‑stage Dockerfiles; publish to ECR.
* **EKS**: 1 cluster, namespaces per service, AWS LBC + ExternalDNS, cert‑manager optional.
* **ECS**: Fargate (no EC2 capacity mgmt), one service per app.
* **EC2 Reports**: Amazon Linux 2023 AMI; systemd service; CloudWatch Agent.
* **Secrets**: AWS Secrets Manager (+ EKS CSI/IRSA).
* **CD**: GitHub Actions/Azure DevOps with environment promotions.

---

## 27) Known Risks & Mitigations

* **Single DB server** is an SPOF → Accept for demo; backups + documented RTO/RPO; future: RDS Multi‑AZ.
* **Split ALBs** increase DNS surface → Keep TLS & WAF consistent; document endpoints.
* **JWT secret leakage risk** → Store only in Secrets Manager; rotate quarterly.

---

### Final Notes

* This BRD intentionally **demonstrates** hybrid placement decisions with concrete, reproducible patterns (EKS ingress with LBC & ExternalDNS; ECS Fargate with ALB; EC2 behind ALB target groups).
* The next artifact (after your BRD review) will be a **Solution Architecture & Technical Design (SATD)**: concrete API schemas, OpenAPI docs, deployment manifests (Helm), ECS task defs, Terraform module structure, and initial service scaffolds.
