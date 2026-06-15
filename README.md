# Healthcare Appointment System
### Requirements & Prototype Package · v1.0 (Draft for Freeze)

> **Brand:** Healthcare Appointment System &nbsp;·&nbsp; **Internal platform codename:** HRIP (Hospital Revenue Intelligence Platform)

> A multi‑tenant **Healthcare CRM + Revenue Intelligence SaaS** that tracks the full patient journey
> **Lead → Appointment → Visit → Billing** and maps every rupee of ad spend to realized hospital revenue.
> **Status: requirements under review — no development until frozen.**

---

## 📦 Deliverables

| # | Deliverable | File | Purpose |
|---|---|---|---|
| 1 | **Business Requirements Specification** | [`docs/01_Business_Requirements_Specification.md`](docs/01_Business_Requirements_Specification.md) | Actors/personas (incl. SaaS Super‑Admin & tenant tiers), module‑wise feature matrices (M0–M14), KPIs, compliance, gap analysis, open questions. |
| 2 | **Technical Proposal & Architecture** | [`docs/02_Technical_Proposal_and_Architecture.md`](docs/02_Technical_Proposal_and_Architecture.md) | Recommended stack, architecture, data model, multi‑tenancy, integrations, security/compliance engineering, roadmap. |
| 3 | **Clickable HTML Prototype** | [`prototype/index.html`](prototype/index.html) | Modern, rich, role‑based interactive prototype of every major screen. |

---

## 🚀 Run the prototype

It is a **single self‑contained HTML file** (Tailwind + Chart.js via CDN). Either:

- **Double‑click** `prototype/index.html` to open in any modern browser, **or**
- Serve it: `npx serve prototype -l 4321` → open `http://localhost:4321`

**How to explore:** on the login screen, **pick any persona** (Super Admin, Hospital Owner, Tenant Admin, Ops Manager, Marketing, Relationship Manager, Physician, Billing) → **Enter HRIP**. The navigation, dashboards, and permissions change per role.

**Signature interactions to try**
- Click **"Simulate inbound call"** (top bar) → screen‑pop → **Answer & Pop** → live call bar → **End** → **mandatory disposition** lock.
- As **Relationship Manager** → **Patient 360°** → the hero unified chronological timeline.
- As **Super Admin** → **Platform Overview / Tenant Manager** → the SaaS control plane.
- As **Marketing** → **Marketing ROI** & **Attribution** → closed‑loop revenue + AI growth insight.

---

## 🧭 What was added beyond the client draft BRD

The original `Enterprise_Healthcare_CRM_BRD.docx` is strong on vision but brief. Based on healthcare‑SaaS
industry research, this package adds (all tagged **`[GAP]`** in the BRS):

- **SaaS control plane** (Module 0): tenant onboarding, plans/billing, feature flags, global analytics.
- **Consent & Compliance engine** (DPDP Act 2023, TRAI‑DLT, WhatsApp opt‑in) — mandatory for India launch.
- **ABDM / ABHA** integration (HFR/HPR, ABHA↔UHID).
- **Golden‑record MDM** (merge/unmerge, shared‑mobile & multi‑UHID edge cases).
- **TPA / Cashless & treatment‑estimate** workflows; **AR aging**.
- **Advanced attribution** (time‑decay, U‑shaped, W‑shaped, data‑driven) + ROAS ingestion.
- **Multi‑branch**, **SLA/escalation**, **NPS/feedback**, **referral‑doctor**, expanded **KPIs**.

## 🛠 Headline technical recommendation

Keep **React + Tailwind + Node.js**, but **use PostgreSQL instead of MySQL** (JSONB timelines, analytics,
native Row‑Level Security for tenant isolation), with **NestJS**, **Redis + BullMQ**, and an OLAP path for
reporting. Full rationale in deliverable #2.

---

## ❓ Decisions required before freeze
See **BRS §16 (Open Questions)** and **Tech Proposal §13 (Decisions)** — e.g. confirm "Super Admin = SaaS
operator", target segment (PMJAY/ABDM vs private), multi‑branch at launch, HIS products to support first,
India‑only vs global, and **MySQL vs PostgreSQL**.

---

*Prototype is illustrative only (sample data, no backend). Not for production use.*
