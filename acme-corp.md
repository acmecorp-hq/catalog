# ACME Corp HQ — Narrative

**Version:** 1.0
**Date:** August 27, 2025

---

## Executive Narrative

ACME Corp HQ builds commerce infrastructure for the next decade. Our charter is simple and ambitious: design and operate cloud‑native products that give retailers the reliability, reach, and velocity once reserved for the largest platforms—without asking them to compromise on control or transparency. We ship opinionated primitives (catalog, orders, payments, reporting) as modular services, wrapped in well‑documented APIs and delivered with operational guardrails that real teams can trust.

The flagship product, **Retail Hub**, is the backbone of this strategy. It unifies the essential commerce domains behind a coherent API and a modern web experience, while embracing the realities of production: multi‑service deployments, secure public ingress, rigorous observability, and a data tier engineered for integrity. Retail Hub is not a monolith in disguise; it is a deliberately distributed system composed of clear boundaries and contracts, each deployed on the platform that best fits its behavior—**EKS**, **ECS Fargate**, or **EC2**—with design choices explained and codified, not hand‑waved.

This document sets the context for why ACME exists, what Retail Hub is, how it’s engineered, and where we are taking the platform over the coming releases.

---

## Why ACME, Why Now

Commerce is no longer a single storefront with a database behind it. It is a mesh of channels, promotions, subscriptions, marketplaces, and compliance surfaces that must evolve without outages. Teams need composable systems that scale in capability as the business grows—systems with **predictable operations** and **transparent costs**, that can be extended without rewriting the foundation every quarter.

Public clouds solved the hardware problem; ACME solves the **product‑grade architecture problem**. We package the patterns that make distributed systems dependable—idempotency, zero‑downtime deployments, secure ingress, secrets hygiene, traceability—so our customers focus on differentiation, not reinvention.

---

## The ACME Product Portfolio

ACME is a **poly‑product company** anchored by Retail Hub and extended by specialized services that share a common engineering substrate. Products are built with the same disciplined approach: polyrepo source control, documented APIs, IaC‑first infrastructure, and environment parity from development through production.

* **Flagship:** **Retail Hub** — Commerce backbone and storefront.
* **Planned Extensions:** pricing & promotions, subscriptions & entitlements, warehouse & logistics connectors, analytics & insights. Each extension is a first‑class product with its own lifecycle and APIs, designed to interoperate with Retail Hub without tight coupling.

Every product is documented in the **catalog** repository, which serves as the company’s canonical reference for BRDs, solution architectures, API specifications, runbooks, and standards. This narrative sits alongside those documents to provide an accessible, end‑to‑end story.

---

## Retail Hub — What It Is

Retail Hub is the operational core of a retail business presented as a cohesive, API‑first platform with a production‑ready web front end. It covers the path from **product discovery to paid order** and **management visibility** beyond that point.

* **Customer Experience:** A Next.js storefront under `retail-hub.com`, optimized for fast, secure transactions and predictable SEO. It uses authenticated REST calls to fetch catalog data, manage the cart, place orders, and view history.
* **Service Landscape:** Dedicated microservices for **Accounts**, **Catalog**, **Cart**, **Orders**, **Payments**, and **Reports**. Each owns its model, migrations, and API. Each service connects to a **dedicated database** within a shared PostgreSQL server to preserve clear boundaries while simplifying operations.
* **Operational Edge:** Route 53 authoritative DNS, **ACM‑backed** TLS, and **AWS Application Load Balancers** (ALB). Public endpoints are always HTTPS; HSTS is enabled.

Retail Hub is designed for **clarity, not cleverness**. We keep the contracts simple, version the APIs, and make performance and availability first‑class requirements.

---

## Architecture, Explained

### Platform Placement by Behavior

We deploy services on the platform that best matches their runtime characteristics and operational needs.

* **EKS (Kubernetes):**
  Core transactional APIs—**Accounts**, **Catalog**, **Cart**, **Orders**—benefit from Kubernetes’ mature primitives: rolling updates, HPAs keyed to request volume, pod disruption budgets, and network policies. Co‑locating these services reduces internal latency, standardizes observability, and simplifies shared concerns like canary rollouts.

* **ECS Fargate:**
  Stateless web applications and simple HTTP workers—**Frontend (Next.js)** and **Payments**—run on managed Fargate tasks. ECS gives us elastic scaling with minimal operational surface, fast deployments, and clean separation from the EKS control plane.

* **EC2:**
  **Reports** runs on EC2 to illustrate and support workloads that require OS‑level control, scheduled jobs, or system packages that are awkward to containerize. We attach it to the public edge via an ALB target group with the same TLS and routing standards as our containerized services.

This is not architectural theater. It is a principled stance: choose the simplest platform that provides the necessary controls for a service’s shape, and document **why**.

### Data Integrity at the Core

A single PostgreSQL server hosts one database per service: `accounts_db`, `catalog_db`, `cart_db`, `orders_db`, `payments_db`, `reports_db`. Each service authenticates with **least‑privilege** credentials to its own database, and migrations are scoped accordingly. We start with a single server for operational focus and graduate to Multi‑AZ or read replicas as load dictates. Backups are both logical (daily `pg_dump` to S3) and snapshot‑based, with clear RPO/RTO targets.

### Ingress, DNS, and TLS

* **Domains:**
  `retail-hub.com` (frontend), `api.retail-hub.com` (EKS APIs), `pay.retail-hub.com` (payments), `reports.retail-hub.com` (reporting).

* **Certificates:**
  ACM‑issued, DNS‑validated public certificates for apex and wildcard entries. Renewals are hands‑off.

* **Controllers:**
  EKS uses the AWS Load Balancer Controller for ALB lifecycle and **ExternalDNS** to reconcile Route 53 records. ECS services are fronted by Terraform‑managed ALBs. EC2 backends are registered to target groups with health checks and sane defaults.

We prefer **separate ALBs** for EKS and for ECS/EC2 to keep ownership clear and reduce blast radius, while enabling host‑based routing for subdomains on shared edges where appropriate.

### End‑to‑End Flow (Anatomy of a Checkout)

1. A visitor arrives at `retail-hub.com` over HTTPS (ALB + ACM). Next.js fetches featured products via `api.retail-hub.com`.
2. The user registers or logs in with **Accounts**; a short‑lived JWT is issued and stored as a secure, httpOnly cookie.
3. Browsing and add‑to‑cart operations hit **Catalog** and **Cart** services on EKS. Caching and read/write separation are implemented within the services’ data access layers.
4. On checkout, **Orders** orchestrates creation of an order, reserves inventory, and calls **Payments** (ECS) using an idempotency key.
5. Payments returns a deterministic authorization outcome; Orders finalizes and persists the state transition.
6. Management runs **Reports** to view daily sales and export CSV, served from EC2 behind ALB with the same security posture as other endpoints.

Every step is traceable via OpenTelemetry with correlation IDs propagated through headers; logs are centralized in CloudWatch. Health and readiness probes are non‑negotiable.

---

## Engineering Operating System

ACME’s development model is built for clarity, repeatability, and speed.

* **Polyrepo Discipline:** Each service lives in its own repository, prefixed with `retail-hub-…`. READMEs explain build, run, test, and deploy steps. Ownership is explicit.
* **Documentation as a First‑Class Artifact:** The **catalog** repository is our source of truth for BRDs, solution designs, API specs, runbooks, and ADRs. Diagrams are kept as code (Mermaid/PlantUML) and evolve with changes.
* **IaC Everywhere:** VPCs, clusters, ALBs, Route 53 records, certificates, RDS/EC2, and IAM are codified in Terraform. EKS manifests are delivered via Helm with values per environment. ECS uses versioned task definitions and services. EC2 is configured via user data and systemd or via image pipelines when appropriate.
* **Environments with Parity:** Development, staging, and production are structurally identical and differ only in scale and configuration. DNS subdomains (`staging.retail-hub.com`) mirror production routes for realistic testing.
* **Release Hygiene:** Zero‑downtime rollouts for stateless services; explicit SLOs and rollback procedures. We value boring reliability over flashy pipelines.

---

## Security & Compliance Posture

Security is part of design, not a bolt‑on.

* TLS everywhere; HSTS at the edge; strong defaults at ALB.
* Secrets live in **AWS Secrets Manager** and are injected via Secrets Store CSI (EKS), task secrets (ECS), or SSM (EC2). Keys are rotated on a schedule.
* Principle of least privilege in IAM and in database roles.
* JWTs are short‑lived and signed with managed keys; password hashing uses modern algorithms with sane work factors and lockout policies.
* Auditable logs with tamper‑evident retention.
* Clear data handling notes accompany each service; PII is minimized by design.

---

## What Success Looks Like

Retail Hub is judged not only by features but by **operational truth**:

* **Availability:** 99.5% target with clear paths to higher (Multi‑AZ data tier).
* **Performance:** P95 API latency below 300 ms for read requests; sub‑second TTFB for core storefront pages.
* **Scalability:** Horizontal scaling on EKS/ECS under load with minimal operator intervention.
* **Observability:** Issues are explainable; regressions are detectable before customers notice.
* **Traceability:** Every change is reviewed, every deployment is attributable, every incident has a postmortem with actions.

---

## Roadmap

**Near Term (R1–R2):**

* Harden the checkout path with idempotency throughout, refined error semantics, and throttling/rate‑limiting where needed.
* Production SLO dashboards, pager policies, and runbooks curated in the catalog.
* Subscription billing and entitlements as a first‑class capability; integration with reputable PSPs.
* Multi‑AZ and read‑replica options for the data tier; blue/green cutovers at the edge.

**Medium Term (R3–R4):**

* Promotions and pricing engine with rule evaluation and audit trails.
* Marketplace connectors (ingestion/export pipelines) with backpressure and monitoring.
* Warehouse and logistics adapters with stateful reconciliation.
* Data products for BI: curated schemas, late‑arriving data handling, and governed exports.

**Longer Horizon:**

* Multi‑region topologies with clear trade‑offs: latency budgets, consistency semantics, and cost transparency.
* Extensibility via event streams and webhooks, with delivery guarantees and auditability.
* A developer platform that exposes ACME’s standards, scaffolding, and deployment patterns as reusable building blocks across products.

At each stage, we keep the bar consistent: real security, real operability, real reliability.

---

## Culture & Principles

* **Clarity Over Cleverness:** Prefer explicitness in contracts and configs. Surprises belong in demos, not in production.
* **Make Trade‑offs Transparent:** Document why a service runs on EKS versus ECS or EC2. If the context changes, the decision can, too—backed by an ADR.
* **Own the Boring:** Backups, alerts, timeouts, retries, lock contention, cold starts—real systems live or die here.
* **Respect for the Customer’s Time:** Fast pages, honest errors, consistent APIs.
* **Security Is Everyone’s Job:** Least privilege, rotated secrets, reduced blast radius, and a healthy suspicion of defaults.

---

## In Closing

ACME exists to turn distributed systems into dependable products. Retail Hub is the flagship expression of that mission: a coherent, secure, and observable commerce backbone that teams can operate with confidence and extend with intent. The same engineering discipline that shapes Retail Hub will underpin every product we introduce. As the portfolio expands, customers should see a consistent pattern: well‑bounded services, documented decisions, thoughtful platform choices, and operational excellence by design.

The work ahead is substantial and worthy. We will meet it with craft, humility, and rigor—one well‑specified service, one trustworthy deployment, and one satisfied customer at a time.
