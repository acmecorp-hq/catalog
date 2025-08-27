# ACME Corp HQ — Product Catalog

**Purpose**  
This repository is the single source of truth for ACME Corp’s product portfolio. It houses product overviews, Business Requirements Documents (BRDs), system and solution architectures, domain models, and cross‑cutting engineering standards. Each product has a dedicated folder that contains its documentation and links to code repositories across the `acmecorp-hq` GitHub organization.

---

## Portfolio at a Glance

| Product | Status | Primary Audience | Business Model | Source Code (polyrepo) | Docs Folder |
|---|---|---|---|---|---|
| **Retail Hub** (flagship) | Inception → Build | Mid‑market retailers & brands | Subscription (SaaS) with usage tiers | `retail-hub-*` repos under `acmecorp-hq` | [`/retail-hub`](./retail-hub) |

> Additional products will be added to this table as they are commissioned. Each will follow the same documentation and repository conventions described below.

---

## Repository Structure

```

/retail-hub/                # Product-specific docs for Retail Hub
BRD.md                    # Business Requirements Document
README.md                 # Product overview & architecture (this links to service repos)
/architecture/            # Solution architecture, diagrams (as-code), ADRs
/api/                     # OpenAPI specs and API guidelines
/runbooks/                # Operational runbooks and SLOs
/compliance/              # Security, privacy, data handling notes
/standards/                 # Cross-cutting engineering standards
code-style.md             # Languages, formatting, lint, testing
repo-naming.md            # Naming and tagging conventions
observability.md          # Logging, metrics, tracing, dashboards
security-baseline.md      # Secrets, TLS, dependency policy

```

---

## Documentation Conventions

- **Diagrams as code**: Prefer Mermaid (`.md`) and PlantUML (`.puml`).  
- **APIs**: OpenAPI 3.x in `/api`, one spec per service.  
- **Architecture Decision Records (ADRs)**: Short, numbered decision logs under each product’s `/architecture/adr`.  
- **Traceability**: BRD → Solution Design → API/Schema → Implementation → Runbooks.  
- **Seriousness**: This catalog documents production‑caliber products. Avoid language that diminishes scope (e.g., “toy,” “demo”).

---

## Repository & Naming Conventions

- **Polyrepo**: Each microservice or app lives in its own repository.
- **Prefixing**: Repos for Retail Hub MUST be prefixed `retail-hub-…` (e.g., `retail-hub-accounts`).
- **Languages/Stacks**: Declared in each service README with build/run instructions, containerization details, and deployment targets (EKS/ECS/EC2).

---

## How to Add a New Product

1. Create a new top‑level folder under this repository (e.g., `/product-x/`).
2. Add `README.md` (product overview & architecture) and `BRD.md`.
3. Register repository naming plan in `/standards/repo-naming.md`.
4. Create code repositories in the org with the required prefix; link them from the product README.
5. Open an ADR for significant architectural choices.

---

## Contacts & Ownership

- **Product Management**: Office of the CPO  
- **Architecture**: Office of the CTO  
- **Security**: Trust & Safety  
- **SRE/Platform**: Cloud Platform Engineering
