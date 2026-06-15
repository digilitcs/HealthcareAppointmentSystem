# Technical Proposal & Architecture
## Healthcare Appointment System
### Multi‑Tenant Healthcare CRM + Revenue Intelligence SaaS
*Internal platform codename: HRIP (Hospital Revenue Intelligence Platform)*

| | |
|---|---|
| **Document** | Technical Proposal & Architecture v1.0 (For Review) |
| **Companion** | `01_Business_Requirements_Specification.md` |
| **Status** | 🟠 PROPOSAL — for client/architecture review. **No implementation until approved.** |
| **Date** | 15 June 2026 |
| **Baseline in brief** | React + Tailwind · Node.js · MySQL |
| **Our verdict** | ✅ Keep React + Tailwind + Node · ⚠️ **Recommend PostgreSQL over MySQL** · ➕ add Redis/BullMQ, NestJS, OLAP path |

---

## 1. Executive Summary

This proposal defines the recommended technology stack, architecture, data model, integration patterns, security/compliance engineering, and delivery roadmap for **HRIP**, a multi‑tenant B2B SaaS.

**Headline recommendations:**

1. **Frontend:** React 18 + TypeScript + Vite, Tailwind + **shadcn/ui** (Radix), **TanStack Query** (server state) + **TanStack Table**, **Recharts** (→ ECharts for dense viz), **Socket.IO** for real‑time call screen‑pops.
2. **Backend:** **NestJS** (TypeScript) on the **Fastify** adapter, REST‑first, **BullMQ + Redis** for jobs/automation, signed webhook ingress, WebSocket gateway.
3. **Database:** **PostgreSQL 16+ (not MySQL)** — JSONB timelines, analytics, and **native Row‑Level Security** for tenant isolation. **Prisma** ORM. OLAP path: materialized views → **ClickHouse** at scale.
4. **Multi‑tenancy:** shared‑DB + `tenant_id` + **PostgreSQL RLS** from day one; schema/DB‑per‑tenant as an enterprise tier.
5. **Infra:** **AWS ap‑south‑1 (Mumbai)** on **ECS Fargate** (DPDP residency), Terraform IaC, OpenTelemetry observability.
6. **AI/ML:** separate **Python/FastAPI** service (XGBoost lead scoring, forecasting); **Claude API** for plain‑language insights on **aggregated/tokenized data only**.

> The single most important refinement to the original brief is **MySQL → PostgreSQL**, justified in §5.

---

## 2. Architecture Overview

### 2.1 Logical Architecture

```
                         ┌────────────────────────────────────────────┐
                         │              CLIENTS (Web SPA)              │
                         │  Super-Admin Console · Tenant CRM · Portal  │
                         └───────────────┬────────────────────────────┘
                                         │ HTTPS / WSS (TLS 1.3)
                         ┌───────────────▼────────────────┐
                         │        API Gateway / WAF        │  (CloudFront + ALB + WAF)
                         └───────────────┬────────────────┘
            ┌──────────────────┬─────────┼───────────────┬────────────────────┐
            ▼                  ▼         ▼               ▼                    ▼
    ┌──────────────┐  ┌──────────────┐ ┌────────────┐ ┌──────────────┐ ┌──────────────┐
    │ Core API     │  │ Realtime     │ │ Webhook    │ │ Worker pool  │ │ ML Service   │
    │ (NestJS)     │  │ Gateway (WS) │ │ Ingress    │ │ (BullMQ)     │ │ (FastAPI/Py) │
    │ REST + Auth  │  │ Socket.IO    │ │ tele/HIS   │ │ automation,  │ │ scoring,     │
    │ RBAC/RLS     │  │ +Redis adptr │ │ sig-verify │ │ messaging,   │ │ forecast     │
    └──────┬───────┘  └──────┬───────┘ └─────┬──────┘ │ attribution  │ └──────┬───────┘
           │                 │               │        └──────┬───────┘        │
           └──────────┬──────┴───────────────┴───────────────┘                │
                      ▼                                                        │
        ┌─────────────────────────┐   ┌──────────────┐   ┌──────────────┐     │
        │ PostgreSQL 16 (primary) │   │ Redis        │   │ ClickHouse   │◄────┘
        │ RLS · JSONB · partitions│   │ cache+queues │   │ (OLAP, later)│
        │ + read replica          │   └──────────────┘   └──────────────┘
        └─────────────────────────┘
        ┌─────────────────────────────────────────────────────────────────────┐
        │  Object store (S3: recordings, exports) · Secrets (KMS) · PII Vault   │
        └─────────────────────────────────────────────────────────────────────┘

 External: Tata Smartflo · WhatsApp Cloud API · DLT-SMS · HIS (HL7/FHIR) · Google/Meta Ads · Razorpay · ABDM
```

### 2.2 Service Decomposition

| Service | Responsibility | Tech |
|---|---|---|
| **Core API** | CRM CRUD, auth, RBAC, attribution orchestration, reporting reads. | NestJS + Fastify |
| **Realtime Gateway** | Screen‑pop push, in‑app notifications, presence. | Socket.IO + Redis adapter |
| **Webhook Ingress** | Validate + fast‑200 + enqueue telephony/HIS/ads/payment webhooks. | NestJS thin controllers |
| **Worker Pool** | Outbound messaging, automation journeys, attribution recompute, report gen, retention/erasure jobs. | BullMQ workers |
| **ML Service** | Lead scoring, forecasting, routing rank. | Python / FastAPI |
| **(Optional) Ingestion Service** | High‑throughput call/event ingestion at scale. | Go (only if needed) |

Start as a **modular monolith** (NestJS modules per domain) with the worker pool and ML/realtime split out — avoid premature microservices. Extract services only when scale/ownership demands.

---

## 3. Frontend Stack

| Concern | Recommendation | Why | Alternatives |
|---|---|---|---|
| Framework | **React 18 + TypeScript** | Ecosystem, hiring, shared types with backend. | — |
| Build | **Vite** | De‑facto standard, fast HMR. | Next.js (if SSR/SEO for portal) |
| Styling | **Tailwind CSS** | As briefed; utility speed, design consistency. | — |
| Components | **shadcn/ui** on **Radix** | Owned, accessible, Tailwind‑native; no vendor lock. | MUI, Mantine |
| Server state | **TanStack Query** | Caching, refetch, pagination, invalidation — removes Redux boilerplate. | RTK Query |
| Client/UI state | **Zustand** (thin) | Modals, filters, wizard steps only. | Redux Toolkit |
| Tables | **TanStack Table** + row virtualization | Large lead/call grids. | AG Grid (license) |
| Charts | **Recharts** default; **ECharts** for cohort/attribution heatmaps | SVG simplicity → canvas density. | Visx (bespoke), Nivo |
| Forms | React Hook Form + Zod | Type‑safe validation shared with API. | — |
| Realtime | **Socket.IO client** | Sub‑second screen‑pop on inbound call. | SSE (one‑way only) |
| i18n | **i18next** | Multi‑language requirement. | — |

**Frontend apps:** (a) **Tenant CRM** (the main app), (b) **Super‑Admin Console** (separate route/app, same design system), (c) optional **Patient mini‑portal** (lightweight, magic‑link).

---

## 4. Backend Stack

| Concern | Recommendation | Why |
|---|---|---|
| Framework | **NestJS** (TypeScript) on **Fastify** adapter | Opinionated modular DI/guards/interceptors for a compliance‑heavy app; Fastify recovers Express perf. |
| API style | **REST‑first** (OpenAPI) | Right default for CRM CRUD + partner integrations. Add GraphQL later only for aggregated dashboard reads. |
| Auth | JWT access + rotating refresh, **MFA**, SSO (SAML/OIDC) for enterprise | Per‑role, per‑tenant. |
| Jobs/queues | **BullMQ + Redis** | Retries, rate‑limit, priorities — messaging, journeys, attribution recompute, reports, erasure. |
| Webhooks | Thin ingress: signature‑verify → **enqueue → return 200 fast** → process async | Telephony/HIS retry on slow responses; never block. |
| Realtime | **NestJS WebSocket Gateway** (Socket.IO) + Redis adapter | Multi‑instance fan‑out. |
| Validation | Zod / class‑validator DTOs | Shared contracts. |
| Why Node (not Java/Go) | I/O‑bound, integration‑heavy, shared TS types, strong India hiring | Use **Go** only for a dedicated high‑throughput event‑ingestion service; **Python** for ML. |

---

## 5. Database & Data Layer — PostgreSQL Recommendation

### 5.1 Why PostgreSQL over MySQL (key decision)

| Factor | PostgreSQL 16 | MySQL 8 | Impact for HRIP |
|---|---|---|---|
| JSON/JSONB + GIN index | **Native, fast** | JSON weaker | Patient **timeline** & flexible touchpoints stored/queried efficiently. |
| Analytics (window/aggregate fns) | **Rich** | Adequate | Funnels, cohorts, attribution joins. |
| MVCC concurrency | **Reads don't block writes** | Locking heavier | Dashboards read during HIS/ETL writes. |
| **Row‑Level Security (RLS)** | **Native** | ❌ none | DB‑enforced tenant isolation safety net. |
| Time‑series (BRIN, partitioning) | **Strong** | Limited | Call/event logs by month. |
| Materialized views | **Yes** | Emulated | Reporting acceleration. |

> **Recommendation: PostgreSQL 16+.** If the client mandates MySQL, isolation must move entirely into the app layer (higher leak risk) and analytics will need an external OLAP store sooner. 🔲 **OPEN — confirm DB choice.**

### 5.2 ORM & Access
- **Prisma** (primary) — type‑safe, matches TS stack, good DX. **TypeORM** if deeper NestJS‑native repositories/raw control needed.
- A **tenant‑scoped data‑access layer** sets `SET app.tenant_id` per request so RLS applies automatically; app code cannot accidentally cross tenants.

### 5.3 Analytics / Reporting
- **Now:** PostgreSQL **read replica + scheduled materialized views** — sufficient for millions of rows.
- **At scale (tens–hundreds of millions of call/event rows):** introduce **ClickHouse**; dashboards 10–100× faster, MV auto‑update at ingest.
- Put reporting behind a **service interface today** so the OLAP swap is non‑breaking.
- **Redis** caches hot lookups, dashboard query results, rate‑limit counters, sessions.

### 5.4 Core Data Model (entities)

```
Tenant ─< Branch ─< User (role)                      AuditLog (immutable, append-only)
Tenant ─< Patient(GoldenRecord) ─< Identity(phone/UHID/email/ABHA)
   Patient ─< Lead ─< Touchpoint(source,utm,click_id,ts)
   Patient ─< Activity(call|msg|note|status) ── timeline (JSONB + relational)
   Patient ─< Appointment(doctor,branch,slot,status)
   Patient ─< Invoice(HIS) ─< Payment / TPAClaim / Estimate
   Patient ─< ConsentRecord(channel,purpose,status,proof,ts)
Campaign ─< AdGroup ─< Keyword       AttributionResult(model,patient,invoice,credit%)
MessageTemplate(channel,dlt_status,meta_status)   AutomationJourney ─< Step
Subscription(plan,quotas)  UsageMeter(calls,msgs,seats)
```

Design notes: every tenant‑owned table carries `tenant_id` (RLS). PII columns (phone, email, MRN) use **application‑level field encryption / tokenization** (§8). Call/event tables **partitioned by month** with BRIN indexes.

---

## 6. Multi‑Tenancy

**Primary: shared database, shared schema, `tenant_id` on every row, enforced by PostgreSQL RLS from day one.**

| Model | Use | Trade‑off |
|---|---|---|
| **Shared schema + RLS** ✅ default | All standard tenants | Lowest ops cost, instant onboarding, simple migrations; RLS prevents cross‑tenant leaks. |
| Schema‑per‑tenant | Premium/enterprise tier | Stronger isolation, heavier migrations. |
| DB‑per‑tenant | Regulated/contractual isolation | Highest isolation, highest ops cost. |

Build the data‑access layer so a tenant can be **promoted** to its own schema/DB without app rewrites. **Data residency:** all data in an India region; per‑tenant region pinning optional (DPDP‑ready).

---

## 7. Integration Architecture

Common pattern: **adapter module behind a stable interface · BullMQ for outbound · signed webhook ingress for inbound.**

| Integration | Approach | Notes |
|---|---|---|
| **Telephony — Tata Smartflo** | Click‑to‑Call API for dials; Smartflo **webhooks** → signed ingress → enqueue → **WS screen‑pop**. | Sub‑second pop; store recordings in S3 linked to timeline. |
| **WhatsApp** | **Business Cloud API** (Meta‑hosted), pre‑approved templates, opt‑in records. | **No DLT** for WhatsApp; 24h service window; quality‑tier throttle. |
| **SMS** | **DLT‑registered (TRAI)** provider; registered sender IDs + templates. | Promo/Transactional/Service classification + DND scrub. |
| **HIS / EMR** | **FHIR (REST/JSON)** for modern; **HL7 v2** adapter for legacy; normalization layer maps ADT/ORU/FHIR → internal model. | Avoid raw DB‑sync except last resort. |
| **Ad platforms** | Google Ads + Meta Marketing API for **cost ingestion** → ROAS. | Scheduled pulls. |
| **Payments / SaaS billing** | Razorpay/PayU (UPI), webhook reconciliation; GST invoices. | Never trust client‑side status. |
| **ABDM** | HFR/HPR registration; ABHA↔UHID; HIE‑CM consent flows. | Sandbox → M1/M2/M3 → Prod. |
| **LLM insights** | Claude API on **aggregated/tokenized** data only. | DPA / zero‑retention before any regulated data. |

---

## 8. Security & Compliance Engineering

| Control | Implementation |
|---|---|
| **Transit** | TLS 1.3 everywhere; mTLS for internal service‑to‑service. |
| **At rest** | AES‑256 (KMS‑managed RDS/EBS/S3) **+ app‑level field encryption (AES‑GCM)** for PHI/PII columns. |
| **PII tokenization** | Tokenize phone/MRN/ID; store tokens, vault the mapping separately → analytics on non‑PII. |
| **RBAC + field masking** | NestJS guards + CASL for role permissions; **column masking at serializer/query layer** (agents see masked phone), gated reveal is audited. |
| **Tenant isolation** | PostgreSQL **RLS** (tenant + role boundary) as the engine‑level safety net. |
| **Audit logging** | Immutable, append‑only who‑accessed‑what‑PHI‑when; shipped to write‑once storage (HIPAA Security Rule / DPDP). |
| **Key management** | KMS/HSM custody separated from data admins; scheduled rotation; key‑access logging. |
| **Consent enforcement** | Every outbound send checks channel‑level consent, DND, quiet hours, opt‑out suppression before dispatch. |
| **DPDP automation** | Retention/erasure engine (≥48h pre‑erasure notice, ≥1yr log retention); rights workflows; breach register + 72h notification. |
| **Backup / DR** | Encrypted Postgres snapshots + PITR (WAL). **RPO ≤ 15 min, RTO ≤ 1–4 h**; cross‑region DR replica; quarterly restore tests. |
| **AppSec** | OWASP ASVS, dependency scanning, SAST/DAST in CI, secrets scanning, WAF, rate limiting. |

---

## 9. AI / ML Layer

Architect as a **separate Python/FastAPI microservice**, model‑agnostic behind the Core API.

| Capability | Approach |
|---|---|
| **Lead scoring** | **Build** gradient‑boosted (XGBoost/LightGBM) propensity model on structured CRM + engagement features; optional LLM embeddings of notes/transcripts as features. Not a raw LLM as scorer. |
| **Revenue forecasting** | Time‑series (Prophet / GBM regression) over pipeline + historical conversion; surface confidence intervals. |
| **Smart routing** | Rules engine first; ML ranking once data accrues. |
| **Plain‑language insights** | **Buy via Claude API** — feed pre‑computed aggregates (NOT raw PHI), generate narrative; model‑swappable wrapper; confirm DPA/zero‑retention. |
| **Feature store** | Lightweight: curated Postgres `features` schema + scheduled jobs; adopt **Feast** only when online/offline parity is a real need. |

---

## 10. Infrastructure & DevOps

| Concern | Recommendation |
|---|---|
| **Cloud / region** | **AWS ap‑south‑1 (Mumbai)** (DPDP residency); **Azure India** alternative (INR contracting). |
| **Compute** | **ECS Fargate** to start (low ops); **EKS/Kubernetes** only when orchestration complexity justifies. |
| **IaC** | Terraform. |
| **CI/CD** | GitHub Actions → test → ECR → ECS; preview envs per PR. |
| **Observability** | OpenTelemetry; **Grafana + Loki + Prometheus + Tempo** (or Datadog managed). |
| **Secrets** | AWS Secrets Manager / KMS; no secrets in repo/env files. |
| **Environments** | dev · staging · prod (+ per‑tenant feature‑flag overrides). |
| **Object storage** | S3 (call recordings, exports) with lifecycle + encryption. |

---

## 11. Recommended Stack Summary

| Layer | Primary | Notable Alternatives |
|---|---|---|
| Frontend | React 18 + TS + Vite, Tailwind + shadcn/ui, TanStack Query/Table, Recharts, Socket.IO | Next.js, MUI, ECharts, AG Grid |
| Backend | NestJS + Fastify (TS), REST, BullMQ + Redis | Express/Fastify bare, GraphQL module |
| Database | **PostgreSQL 16 + Prisma + RLS** | MySQL (not recommended), TypeORM |
| Analytics | MV/read‑replica → ClickHouse | TimescaleDB |
| Realtime | Socket.IO + Redis adapter | SSE |
| ML | Python/FastAPI (XGBoost/Prophet) + Claude API | managed ML |
| Infra | AWS ap‑south‑1, ECS Fargate, Terraform | Azure India, EKS |
| Observability | OTel + Grafana/Loki/Prometheus/Tempo | Datadog |

### Net changes vs original brief

| Area | Brief | Recommendation |
|---|---|---|
| Database | MySQL | **PostgreSQL 16+** (JSONB, analytics, RLS) |
| Backend | Node.js (unspecified) | **NestJS + Fastify**, TypeScript |
| Added | — | Redis + BullMQ, OLAP path, RLS multi‑tenancy, Python ML service, Claude API insights |
| Kept | React + Tailwind, Node | ✅ + TanStack, shadcn/ui, Vite, TS |

---

## 12. Indicative Delivery Roadmap (aligned to BRS Phases)

> Estimates assume one cross‑functional squad (≈2 FE, 2 BE, 1 DevOps, 1 QA, fractional ML/PM/Designer). Refine after freeze.

| Phase | Engineering scope | Indicative duration |
|---|---|---|
| **0 — Foundations** | Repo, CI/CD, IaC, auth, multi‑tenancy + RLS, design system, audit/encryption baseline. | 3–4 wks |
| **1 — CRM Core** | Lead lifecycle, dedup/golden‑record, timeline, RBAC/masking, tasks, consent‑ledger foundation. | 6–8 wks |
| **2 — Telephony & Automation** | Smartflo integration, click‑to‑call, screen‑pop (WS), dispositions, journey builder, consent/DND enforcement, templates. | 6–8 wks |
| **3 — HIS & Billing Sync** | HIS adapters (HL7/FHIR), UHID, invoices, attribution mapping, TPA/estimate, ABDM HFR/HPR. | 6–8 wks |
| **4 — Reporting & Intelligence** | Attribution models, revenue/ROI/cohort dashboards (OLAP), ML scoring/forecasting, LLM insights. | 5–6 wks |

*(Phases 1–4 mirror the client BRD; Phase 0 + gap items extend the original estimate — to be confirmed at freeze.)*

---

## 13. Key Technical Decisions Requiring Sign‑off

| # | Decision | Recommendation |
|---|---|---|
| D1 | **MySQL vs PostgreSQL** | PostgreSQL 16 (strong recommend). |
| D2 | Monolith‑first vs microservices | Modular monolith + split worker/realtime/ML. |
| D3 | Multi‑tenancy model | Shared schema + RLS; premium isolation tier later. |
| D4 | Cloud & region | AWS ap‑south‑1 (Mumbai). |
| D5 | HIS integration standard per target HIS | FHIR‑first, HL7 v2 adapter for legacy. |
| D6 | LLM provider & data‑handling | Claude API, aggregated/tokenized only, DPA signed. |
| D7 | Real‑time transport | Socket.IO (WS). |

---

*End of Technical Proposal & Architecture v1.0 (For Review). Pending decisions tracked in §13 and BRS §16.*
