# Business Requirements Specification (BRS)
## Healthcare Appointment System
### Enterprise Healthcare CRM & Revenue Intelligence — Multi‑Tenant SaaS
*Internal platform codename: HRIP (Hospital Revenue Intelligence Platform)*

| | |
|---|---|
| **Document** | Business Requirements Specification v1.0 (Draft for Freeze) |
| **Product** | HRIP — Hospital Revenue Intelligence Platform |
| **Type** | B2B Multi‑Tenant SaaS (Healthcare CRM + Revenue Intelligence) |
| **Primary Market** | India (DPDP / ABDM / TRAI‑DLT aligned); architected for global (HIPAA/GDPR) |
| **Status** | 🟠 DRAFT — Requirements under review. **No development until frozen.** |
| **Date** | 15 June 2026 |
| **Source** | `Enterprise_Healthcare_CRM_BRD.docx` (client draft) + industry gap analysis |
| **Companion docs** | `02_Technical_Proposal_and_Architecture.md`, `prototype/index.html` |

---

## 0. How to Read This Document

This BRS **restates, structures, and significantly extends** the client's draft BRD. The original draft is strong on vision but, being brief, omits several capabilities that are mandatory for a production healthcare SaaS in India. To make the additions transparent:

- Items carried directly from the client draft are marked **`[BRD]`**.
- Items added from industry gap analysis are marked **`[GAP]`** with a short rationale.
- Every requirement has a stable **ID** (e.g., `LM‑03`), a **MoSCoW priority** (Must / Should / Could / Won't‑yet), and a target **delivery phase**.

> **Decision needed before freeze:** items marked 🔲 **OPEN** are choices the client must confirm. They are collected in [§16 Open Questions](#16-open-questions--decisions-required).

---

## 1. Business Objective `[BRD]`

Build a centralized **Hospital Revenue Intelligence Platform (HRIP)** that tracks the end‑to‑end patient journey from acquisition → clinical interaction → financial settlement, bridging marketing and hospital operations. Five core directives:

1. **Complete Patient Journey Tracking** — one lifecycle across four milestones: **Lead → Appointment → Visit → Billing**.
2. **Patient Type Identification** — deterministically classify **New vs. Repeat** patients.
3. **Closed‑Loop Marketing Attribution** — map upfront ad spend to actual back‑end **HIS billing & collections**.
4. **Agent Productivity & Automation** — unified communications, native telephony, zero double data‑entry.
5. **Executive Decision‑Making** — real‑time analytics, attribution models, conversion dashboards.

### 1.1 SaaS Product Vision `[GAP]`
HRIP is delivered as a **multi‑tenant subscription platform**. A single deployment serves many hospital "customers" (tenants), each with isolated data, its own branding, branches, users, and configuration. This adds a **platform‑operator layer** above the hospital layer that the original BRD does not describe but which is essential to commercialize the product (see [§3 Actors](#3-actors--personas) and [§4.0 Platform Administration](#40-module-0--platform-administration-saas-control-plane-gap)).

---

## 2. Business Problems Solved `[BRD]` + `[GAP]`

| # | Current Hospital Gap | Problem | HRIP Resolution |
|---|---|---|---|
| 1 | **Siloed Patient Inquiries** | Leads scattered across telephony logs, landing pages, WhatsApp, walk‑ins with zero cross‑talk. | **Unified Omnichannel Capture** into a single interactive queue. |
| 2 | **Zero Patient‑Type Visibility** | Agents can't tell a lifetime repeat patient from a first‑timer. | **Deterministic Re‑engagement Logic** via primary‑key matching. |
| 3 | **Opaque Marketing ROI** | Success measured only by top‑of‑funnel lead counts. | **Closed‑Loop Attribution** pairing ad clicks to billing invoices. |
| 4 | **Disconnected Financials** | Billing locked in HIS, detached from acquisition source. | **Bidirectional HIS Sync** into the CRM patient record. |
| 5 | **Unstructured Follow‑ups** | Reminders/recoveries manual or omitted. | **Automated Multi‑Channel Triggers** (SMS/WhatsApp/email). |
| 6 | **Unmeasurable Agent Performance** | No structured efficiency/conversion/revenue data per RM. | **Granular Productivity Dashboards** on bottom‑line conversions. |
| 7 `[GAP]` | **No Consent / Regulatory Control** | Outbound messaging risks DLT/WhatsApp/DPDP violations; no consent ledger. | **Consent & Communication‑Preference Engine** with DND/quiet‑hours enforcement. |
| 8 `[GAP]` | **Fragmented Patient Identity** | Same mobile across family; multiple UHIDs; ABHA not linked. | **Golden‑Record MDM** with merge/unmerge and survivorship rules. |
| 9 `[GAP]` | **Revenue Leakage at Estimate/TPA** | Cashless/TPA & estimate‑vs‑actual not tracked. | **TPA / Cashless & Treatment‑Estimate workflow** with variance alerts. |

---

## 3. Actors & Personas

HRIP has **two tiers of actors**: the **Platform (SaaS operator)** tier and the **Tenant (hospital customer)** tier, plus the **patient** as an external participant.

### 3.1 Actor Matrix

| Tier | Actor / Login | Primary POV & Goal | Key Screens |
|---|---|---|---|
| **Platform** | 🔑 **Super Admin** (SaaS operator) `[BRD]`+`[GAP]` | Run the SaaS business. Onboard/suspend hospital tenants, manage subscription plans & billing, feature flags, global health, platform‑wide audit. | Platform Console, Tenant Manager, Plan & Billing, Global Analytics, Feature Flags |
| **Platform** | **Platform Support / Success** `[GAP]` | Assist tenants, impersonate (with consent + audit) for troubleshooting, manage tickets. | Support Console, Impersonation (audited) |
| **Tenant** | **Hospital Owner / Executive** `[BRD]` | Audited visibility into revenue, definitive marketing ROI, growth trends, capital allocation. | Executive Dashboard, ROI, Revenue Attribution |
| **Tenant** | **Hospital / Tenant Admin** `[GAP]` | Configure the tenant: branches, users & roles, telephony/HIS/messaging integrations, automation rules, masking policy. | Tenant Settings, User & Role Mgmt, Integrations, Automation Builder |
| **Tenant** | **Operations / Call‑Center Manager** `[BRD]` | Team efficiency, call queues, response times, routing config, SLA adherence. | Ops Dashboard, Lead Queues, Agent Performance, SLA Monitor |
| **Tenant** | **Marketing Manager** `[BRD]` | Campaign/ad‑group/keyword performance by **revenue**, not lead volume; budget reallocation. | Marketing ROI, Campaigns, Attribution, Cohorts |
| **Tenant** | **Front‑Office Agent / Relationship Manager (RM)** `[BRD]` | Single‑window workspace: instant history, click‑to‑call, zero double entry. | Lead Workspace, Unified Patient Timeline, Call Console, My Tasks |
| **Tenant** | **Physician / Surgeon** `[BRD]` | Predictable consult‑to‑procedure conversion, appointment pacing, fewer no‑shows. | Doctor Schedule, My Patients, Conversion view |
| **Tenant** | **Billing / Finance** `[GAP]` | Invoice reconciliation, TPA/cashless, estimate variance, collections/AR. | Billing Reconciliation, TPA Desk, AR Aging |
| **External** | **Patient** (optional portal) `[GAP]` | Self‑schedule, confirm/reschedule, view estimates, manage consent. | Patient Mini‑Portal / magic‑link pages |

### 3.2 Role → Permission Summary (RBAC) `[BRD]`+`[GAP]`

| Capability | Super Admin | Tenant Admin | Ops Mgr | Marketing | RM/Agent | Physician | Billing |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Manage tenants / plans | ✅ | — | — | — | — | — | — |
| Tenant config & integrations | ⚙️ | ✅ | — | — | — | — | — |
| View **all** tenant leads | — | ✅ | ✅ | ◐ | ❌ (own only) | ◐ (own pts) | ◐ |
| Click‑to‑call / dispositions | — | ✅ | ✅ | — | ✅ | — | — |
| Unmasked PII | — | ⚙️ policy | ◐ | ❌ | ❌ (masked) | ◐ | ◐ |
| Revenue & ROI dashboards | global | ✅ | ◐ | ✅ | ❌ | ◐ | ✅ |
| Automation rule editing | — | ✅ | ◐ | ◐ | ❌ | — | — |
| Export data | audited | ✅ audited | ◐ | ◐ | ❌ | ❌ | ◐ |
| Audit‑log access | global | ✅ | ◐ | — | — | — | ◐ |

✅ full · ◐ scoped/partial · ⚙️ configurable · ❌ denied · — N/A. *Agents see only their own assigned leads with PII masked — `[BRD]` §11.*

---

## 4. Functional Modules & Feature Matrices

Module map (M0–M14). Each module lists features with **ID · Description · Priority · Actors · Phase**.

> Priority legend: **M** = Must, **S** = Should, **C** = Could, **W** = Won't‑yet (backlog).

### 4.0 Module 0 — Platform Administration (SaaS Control Plane) `[GAP]`
*The operator‑facing layer that makes HRIP a sellable SaaS. Absent from the draft BRD.*

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| PA‑01 | Tenant Onboarding | Self‑serve / assisted creation of a hospital tenant: org profile, subdomain, branding, default branch. | M | Super Admin | 1 |
| PA‑02 | Subscription Plans | Define plans (tiers, seat counts, module entitlements, telephony/message quotas, overage). | M | Super Admin | 1 |
| PA‑03 | Tenant Lifecycle | Activate / suspend / trial / churn / reactivate; grace periods; data‑retention on offboarding. | M | Super Admin | 1 |
| PA‑04 | Platform Billing & Invoicing | Recurring billing, usage metering (calls, messages, seats), proforma/GST invoices. | S | Super Admin | 2 |
| PA‑05 | Feature Flags / Entitlements | Per‑tenant toggling of modules & beta features. | M | Super Admin | 1 |
| PA‑06 | Global Health & Usage Analytics | Cross‑tenant MRR, active seats, message/call volume, error rates, adoption. | S | Super Admin | 4 |
| PA‑07 | Audited Impersonation | Support login‑as‑tenant‑user, consent‑gated and fully audited. | S | Support | 2 |
| PA‑08 | Platform Audit & Compliance Center | Immutable cross‑tenant audit, DPDP breach register, sub‑processor list. | M | Super Admin | 1 |
| PA‑09 | Announcements / Status | Maintenance windows, release notes, in‑app broadcast to tenants. | C | Super Admin | 3 |

### 4.1 Module 1 — Lead Lifecycle & Deduplication (Golden Record) `[BRD]`+`[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| LM‑01 | Omnichannel Lead Capture | Ingest leads from calls, web forms, landing pages, WhatsApp, chat, walk‑ins, ad lead‑forms, CSV import, API. | M | Agent, Marketing | 1 |
| LM‑02 | Deterministic Dedup Override `[BRD]` | On inbound from existing phone/UHID/email → **block new lead ID**; append to existing profile. | M | System | 1 |
| LM‑03 | Timeline Appending `[BRD]` | New touchpoint (ad click, notes, intent) appended chronologically to master timeline. | M | System | 1 |
| LM‑04 | Dynamic Identity Tagging `[BRD]` | Auto‑tag **New** vs **Repeat** patient on every contact. | M | System | 1 |
| LM‑05 | Golden‑Record MDM `[GAP]` | Fuzzy match (name/DOB/phone), **merge/unmerge** with survivorship rules + audit; handle shared‑mobile families & multi‑UHID. | M | Admin, Ops | 1 |
| LM‑06 | Identity Resolution Hierarchy `[BRD]` | Match priority **Phone → UHID → Email**; extensible to ABHA. | M | System | 1 |
| LM‑07 | Lead Stages & Pipeline | Configurable stages (New, Connected, Qualified, Appointment, Visit, Billed, Lost) with Kanban + list views. | M | Agent, Ops | 1 |
| LM‑08 | Lead Assignment & Routing | Manual + rule‑based + round‑robin; sticky‑agent for repeat patients (see VA‑01). | M | Ops | 1/2 |
| LM‑09 | Duplicate Review Queue `[GAP]` | Surface probable duplicates for human confirm; prevent silent bad merges. | S | Ops | 2 |
| LM‑10 | Lead Source & UTM Capture | Persist source/sub‑source/campaign/ad‑group/keyword/UTMs/click‑IDs on creation. | M | System | 1 |
| LM‑11 | Bulk Actions & Tags | Bulk reassign, tag, status change with permission + audit. | S | Ops | 2 |

### 4.2 Module 2 — Unified Patient Timeline ("One‑Window" 360° View) `[BRD]`
*The hero screen. Single workspace, chronological, no tab switching.*

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| PT‑01 | Acquisition Metadata | Lead creation date + original source/sub‑source/campaign metrics. | M | RM | 1 |
| PT‑02 | Telephony Audit Log | Every inbound/outbound call: agent, duration, outcome tag, **embedded recording player**. | M | RM, Ops | 2 |
| PT‑03 | Omnichannel Correspondence | Live thread of WhatsApp/SMS/email, inbound + outbound. | M | RM | 2 |
| PT‑04 | Clinical Appointment Ledger | All requested/confirmed/cancelled/missed appointments. | M | RM, Physician | 1/3 |
| PT‑05 | Facility Visit Status | Real‑time check‑in / in‑consult / completed transitions. | S | RM | 3 |
| PT‑06 | Financial & Invoice Stream | Line‑item invoices, payments, outstanding balances from HIS. | M | RM, Billing | 3 |
| PT‑07 | Structured Agent Commentary | Notes, observations, follow‑up directives, @mentions. | M | RM | 1 |
| PT‑08 | Patient Header Card `[GAP]` | New/Repeat badge, LTV, lead score, consent status, next action, assigned RM, HVP flag. | M | RM | 1 |
| PT‑09 | Consent & DND Indicators `[GAP]` | Per‑channel consent/opt‑out shown inline; blocks non‑compliant sends. | M | RM | 2 |
| PT‑10 | Quick Actions Rail `[GAP]` | Click‑to‑call, send template, book appointment, set follow‑up, create estimate. | M | RM | 2 |

### 4.3 Module 3 — Marketing Source Intelligence & Attribution `[BRD]`+`[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| MA‑01 | First‑Touch Source `[BRD]` | Preserve first keyword/referral/ad that introduced the prospect. | M | Marketing | 1 |
| MA‑02 | Last‑Touch Source `[BRD]` | Capture final conversion node before milestone. | M | Marketing | 1 |
| MA‑03 | Multi‑Touch Lifecycle `[BRD]` | Full chronological touchpoint path over multi‑month consideration. | M | Marketing | 4 |
| MA‑04 | Attribution Models `[BRD]`+`[GAP]` | First, Last, Weighted/linear **+ added:** Time‑Decay, Position/U‑shaped, W‑shaped, Data‑Driven (Shapley/Markov). Configurable. | M/S | Marketing | 4 |
| MA‑05 | Configurable Lookback Window `[GAP]` | Per‑model lookback (e.g., 30/90/180 days) for long healthcare cycles. | S | Marketing | 4 |
| MA‑06 | Offline & Walk‑in Touchpoints `[GAP]` | Ingest call/walk‑in as attributable touchpoints, not just digital. | S | Marketing | 4 |
| MA‑07 | Channel/Campaign/Keyword Hierarchy | Roll up source → campaign → ad‑group → keyword/creative. | M | Marketing | 4 |
| MA‑08 | Ad‑Platform Cost Ingestion `[GAP]` | Pull spend from Google/Meta Ads to compute ROAS automatically. | S | Marketing | 4 |

### 4.4 Module 4 — Appointments & Scheduling `[BRD]`+`[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| AP‑01 | Appointment Booking | Book against doctor/department/branch/slot; sync to calendar + HIS. | M | RM, Physician | 1/3 |
| AP‑02 | Doctor Availability & Slots `[GAP]` | Per‑doctor schedules, slot templates, leave/blackout, OPD vs procedure. | M | Physician, Ops | 1 |
| AP‑03 | Reminders 24h / 2h `[BRD]` | Auto WhatsApp/SMS/email reminders at configurable intervals. | M | System | 2 |
| AP‑04 | Reschedule / Cancel | Self‑serve (patient link) + agent‑driven with reason codes. | S | RM, Patient | 2 |
| AP‑05 | No‑Show Detection `[BRD]` | Auto‑flag lapsed appointments → re‑engagement + callback queue. | M | System | 2 |
| AP‑06 | Multi‑Branch / Multi‑Location `[GAP]` | Branch‑scoped scheduling and visibility; cross‑branch transfer. | M | Ops | 1 |
| AP‑07 | Queue / Token Signal `[GAP]` | Optional OPD token/wait‑time signal fed back to CRM. | C | Ops | 4 |

### 4.5 Module 5 — Telephony / Call Center `[BRD]`
*Deep bi‑directional sync with telephony (e.g., Tata Smartflo).*

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| TC‑01 | Inbound Screen‑Pop `[BRD]` | Webhook on inbound call → auto‑open patient timeline (known) or pre‑filled new lead card (unknown). | M | RM | 2 |
| TC‑02 | Outbound Click‑to‑Call `[BRD]` | Click any number in any module to dial via API. | M | RM | 2 |
| TC‑03 | Unified Call Recording `[BRD]` | Auto‑record, secure storage, linked to timeline, playback + audit. | M | RM, Ops | 2 |
| TC‑04 | Mandatory Disposition Tagging `[BRD]` | On hang‑up, lock UI behind mandatory outcome (Busy/Call‑Back/Interested/…); updates lead status. | M | RM | 2 |
| TC‑05 | IVR / Call Routing Config `[GAP]` | Configure queues, business hours, after‑hours routing. | S | Ops | 2 |
| TC‑06 | Disposition Taxonomy & Scripts `[GAP]` | Configurable disposition tree + agent call scripts/knowledge snippets. | S | Ops | 2 |
| TC‑07 | Live Call Bar `[GAP]` | Persistent call widget: mute/hold/transfer, timer, notes, disposition. | S | RM | 2 |

### 4.6 Module 6 — Lead Nurturing & Marketing Automation `[BRD]`+`[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| AU‑01 | Missed‑Call Recovery `[BRD]` | Missed/dropped call → instant WhatsApp+SMS with scheduling link. | M | System | 2 |
| AU‑02 | Appointment Lifecycle Flow `[BRD]` | On "Booked" fire confirmation (doctor, slot, map) + 24h/2h reminders. | M | System | 2 |
| AU‑03 | No‑Show Recovery Engine `[BRD]` | No‑show → re‑engagement lists + agent callback queue. | M | System | 2 |
| AU‑04 | Repeat‑Patient Retention `[BRD]` | Time‑delayed campaigns by procedure code (annual checkup, dental, post‑surgical follow‑up). | M | System | 2/4 |
| AU‑05 | Visual Journey Builder `[GAP]` | Drag‑drop multi‑step, multi‑channel sequences w/ conditions, delays, A/B. | S | Admin, Marketing | 2 |
| AU‑06 | Template Library & Approval `[GAP]` | Manage WhatsApp/SMS templates incl. DLT & Meta approval status, categories, variables. | M | Admin | 2 |
| AU‑07 | Consent & DND Enforcement `[GAP]` | Every send checks per‑channel consent, DND, quiet hours, opt‑out suppression. | M | System | 2 |
| AU‑08 | Quiet Hours / Throttling `[GAP]` | Respect TRAI promo windows, WhatsApp quality tiers, send‑rate throttles. | M | System | 2 |

### 4.7 Module 7 — Billing & Revenue Mapping (HIS Integration) `[BRD]`+`[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| BR‑01 | HIS Bidirectional Sync `[BRD]` | Sync patient profiles, UHID, invoices, payments via API/webhook. | M | System | 3 |
| BR‑02 | 3‑Tier Mapping `[BRD]` | Resolve billing→lead by **Phone → UHID → Email**. | M | System | 3 |
| BR‑03 | Closed‑Loop Revenue Mapping `[BRD]` | Auto‑map invoices to acquisition source for Lead→Revenue & Campaign→Revenue. | M | System | 3/4 |
| BR‑04 | Treatment Estimate Workflow `[GAP]` | Generate estimate letters; track estimate‑vs‑actual variance; advance/deposit. | S | Billing, RM | 3 |
| BR‑05 | TPA / Cashless / Insurance `[GAP]` | Pre‑auth requests, document checklist, PMJAY/CGHS/ECHS package mapping, claim & denial tracking, reconciliation. | S | Billing | 3 |
| BR‑06 | Payment Status & AR `[GAP]` | Paid / partial / outstanding, AR aging, collections follow‑up. | S | Billing | 3 |
| BR‑07 | Refunds & Adjustments `[GAP]` | Capture refunds/write‑offs affecting attributed revenue. | C | Billing | 3 |

### 4.8 Module 8 — Reporting & Analytics `[BRD]`+`[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| RP‑01 | Operational Lead Reports `[BRD]` | Total leads; by source; by campaign; New‑vs‑Repeat ratio; daily/weekly/monthly trends. | M | Ops, Marketing | 1/4 |
| RP‑02 | Conversion Funnel `[BRD]` | Leads → Connected → Appointments → Visits → Billing with drop‑off %. | M | Ops, Exec | 1/4 |
| RP‑03 | Closed‑Loop Revenue `[BRD]` | Total revenue; by source/campaign/department/doctor; Revenue‑per‑Lead; Revenue‑per‑Patient. | M | Exec, Marketing | 4 |
| RP‑04 | Customer Base Analysis `[BRD]` | Highest‑volume source; highest‑revenue source; **HVP** flagging; **LTV**; repeat analysis; **cohort analysis**. | M/S | Exec, Marketing | 4 |
| RP‑05 | Agent Performance `[BRD]` | Calls handled, talk time, leads converted, revenue generated, follow‑up SLA efficiency. | M | Ops | 2/4 |
| RP‑06 | Marketing ROI Dashboard `[BRD]` | Campaign · Cost · Leads · Revenue · ROI%; ROAS roll‑up. | M | Marketing, Exec | 4 |
| RP‑07 | Custom Report Builder `[GAP]` | Saved views, filters, scheduled email exports (PDF/CSV/XLSX). | S | All mgrs | 4 |
| RP‑08 | Drill‑down & Cross‑filter `[GAP]` | Click any chart to filtered record list. | S | All mgrs | 4 |

### 4.9 Module 9 — Intelligence & Decision Layer (AI/ML) `[BRD]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| AI‑01 | Strategic Q&A `[BRD]` | Answer: best‑revenue campaign? best‑converting doctor? most‑returning cohorts? where to reallocate budget? | S | Exec | 4 |
| AI‑02 | Predictive Lead Scoring `[BRD]` | ML rank leads by intent from behavior signals. | S | RM, Ops | 4 |
| AI‑03 | Revenue Forecasting `[BRD]` | ML forecast monthly collections from pipeline velocity. | S | Exec | 4 |
| AI‑04 | AI Smart Routing `[BRD]` | Route repeat‑patient calls to prior RM. | S | System | 2/4 |
| AI‑05 | Plain‑Language Growth Insights `[BRD]` | LLM narrative alerts ("Google Ads = 65% of net revenue"). **Only aggregated/tokenized data sent to LLM.** | C | Exec | 4 |

### 4.10 Module 10 — Consent, Communication Preferences & Compliance `[GAP]`
*Mandatory for India launch. Entirely absent from the draft.*

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| CC‑01 | Channel‑Level Consent Ledger | Per‑channel (SMS/WhatsApp/email/voice) × per‑purpose (transactional/promotional) consent w/ timestamp, source, proof. | M | System, Admin | 1/2 |
| CC‑02 | Opt‑out / STOP Handling | Auto‑process STOP keywords, suppression lists, revocation. | M | System | 2 |
| CC‑03 | DPDP Data‑Principal Rights | Access / correction / erasure / grievance request workflows, SLA‑bound. | M | Admin, DPO | 1/2 |
| CC‑04 | Retention & Erasure Engine | Purge on purpose‑served / consent‑withdrawn / inactivity; **≥48h pre‑erasure notice**; keep logs ≥1yr. | M | System | 2 |
| CC‑05 | Breach Register & Notification | Log incidents; support DPB + **72h data‑principal** notification. | M | DPO, Super Admin | 2 |
| CC‑06 | Consent‑Manager Interop (DPDP) | Accept/honor third‑party Consent‑Manager requests. | S | System | 4 |
| CC‑07 | Minor / Guardian Consent | Verifiable parental consent for minors; extra mental‑health safeguards. | S | System | 4 |

### 4.11 Module 11 — ABDM / Health‑ID Integration (India) `[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| AB‑01 | HFR / HPR Registration | Register each facility (HFR) & clinicians (HPR); store IDs. | S | Admin | 3 |
| AB‑02 | ABHA ↔ UHID Mapping | Create/link 14‑digit ABHA to hospital UHID. | S | RM, System | 3 |
| AB‑03 | Consent‑Based Record Linking | PHR/HIE‑CM consent flows for record share. | C | System | 4 |

> ABDM is a **competitive must‑have for PMJAY hospitals**; priority confirmable per target segment (🔲 OPEN).

### 4.12 Module 12 — Patient Experience & Feedback `[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| PX‑01 | NPS / CSAT Closed Loop | Post‑visit survey; detractor auto‑escalation to service‑recovery queue; link to doctor/branch/channel. | S | Ops | 4 |
| PX‑02 | Referral‑Doctor Management | Referring‑physician master, referral attribution & revenue (track, NMC anti‑kickback aware). | S | Marketing, Ops | 4 |
| PX‑03 | Cross‑Sell Next‑Best‑Action | Surface pharmacy/diagnostics/health‑package offers; track cross‑sell revenue in LTV. | C | RM | 4 |
| PX‑04 | Patient Mini‑Portal | Magic‑link self‑schedule, confirm, view estimate, manage consent. | C | Patient | 4 |

### 4.13 Module 13 — Data Security & Access Control `[BRD]`+`[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| SE‑01 | RBAC `[BRD]` | Roles: Super Admin/Manager/Agent (+ extended). Agents see only own leads. | M | System | 1 |
| SE‑02 | Field‑Level Masking `[BRD]` | Mask/hash phone & email on agent screens; reveal gated + audited. | M | System | 1/2 |
| SE‑03 | Comprehensive Audit Log `[BRD]` | Immutable ledger of views, exports, status/config changes. | M | System | 1 |
| SE‑04 | Encryption `[BRD]` | AES‑256 at rest, TLS 1.3 in transit, all modules/endpoints. | M | System | 1 |
| SE‑05 | PII Tokenization `[GAP]` | Tokenize phone/MRN; vault mapping separately. | S | System | 2 |
| SE‑06 | Export Controls & Watermarking `[GAP]` | Throttle/limit exports, watermark, full audit. | S | System | 2 |
| SE‑07 | Tenant Data Isolation `[GAP]` | Enforced isolation (row‑level security); optional dedicated schema/DB tier. | M | System | 1 |
| SE‑08 | SSO / MFA `[GAP]` | MFA for privileged roles; SSO (SAML/OIDC) for enterprise tenants. | S | Admin | 2 |

### 4.14 Module 14 — Notifications, Tasks & Collaboration `[GAP]`

| ID | Feature | Description | Pri | Actors | Phase |
|---|---|---|:--:|---|:--:|
| NT‑01 | Task & Follow‑up Manager | Create/assign tasks, due dates, SLA timers, reminders. | M | RM, Ops | 1 |
| NT‑02 | SLA & Escalation Matrix | Lead‑response SLA, auto‑escalation, after‑hours rules, missed‑callback SLA. | S | Ops | 2 |
| NT‑03 | In‑App Notifications | Real‑time alerts: new lead, screen‑pop, SLA breach, mention. | S | All | 1/2 |
| NT‑04 | Internal Notes & @Mentions | Collaborate on a patient record. | C | RM, Physician | 2 |

---

## 5. End‑to‑End Business Flow `[BRD]`

```
[Marketing Channel] → Lead created in CRM (UTM/click-ID captured)
        ↓ (dedup: Phone→UHID→Email; New/Repeat tag)
[RM engages] → Click-to-call / WhatsApp → Disposition logged
        ↓
[Appointment Booked] → confirmation + 24h/2h reminders → (No-show? → recovery)
        ↓
[Facility Check-in] → UHID created/linked in HIS
        ↓
[Clinical Consultation] → procedure decision
        ↓
[Invoice Generated in HIS] → webhook → CRM auto-maps to lead via relational keys
        ↓
[Closed-Loop Attribution] → Campaign → Realized Revenue → ROI dashboards
```

**Ownership map** `[BRD]`: Lead Capture **[CRM]** → Appointment **[CRM/HIS]** → Check‑In **[HIS]** → Consultation **[HIS]** → Invoice **[HIS]** → Attribution **[CRM]**.

---

## 6. Conversion Funnel Definitions `[BRD]`

| Stage | Definition | Primary Metric |
|---|---|---|
| **Leads** | Unverified inquiries across all channels. | Volume, by source |
| **Connected** | Unique leads engaged via answered call / two‑way chat. | Connect rate |
| **Appointments** | Unique patients with confirmed slot. | Lead→Appt % |
| **Visits** | Physically confirmed arrivals at reception. | Appt→Visit (show‑up) % |
| **Billing** | Unique records converted to verified invoices. | Visit→Bill %, revenue |

---

## 7. KPI & Metrics Catalog `[BRD]`+`[GAP]`

| KPI | Formula / Definition | Source |
|---|---|---|
| Lead‑to‑Conversion % `[BRD]` | Settled‑paid leads ÷ total leads | BRD |
| Cost Per Acquisition (CPA) `[BRD]` | Marketing spend ÷ unique converted patients | BRD |
| Revenue per Lead (RPL) `[BRD]` | Total revenue ÷ total leads | BRD |
| Revenue per Patient `[BRD]` | Total revenue ÷ converted unique patients | BRD |
| Repeat‑Patient Volume % `[BRD]` | Returning‑patient visits ÷ total visits | BRD |
| Campaign ROI / ROAS `[BRD]` | Realized collections ÷ campaign cost | BRD |
| Patient LTV `[BRD]`+`[GAP]` | Σ realized invoices (incl. pharmacy/diagnostics cross‑sell) | BRD+gap |
| **CAC Payback** `[GAP]` | Months to recover CAC from gross margin (target <12) | gap |
| **LTV : CAC** `[GAP]` | Ratio on gross margin (target ≥ 3:1) | gap |
| **Lead Response Time / Speed‑to‑Lead** `[GAP]` | First‑touch latency; missed‑call callback time | gap |
| **Contactability / Connect Rate** `[GAP]` | Connected ÷ attempted | gap |
| **First‑Call Resolution** `[GAP]` | Resolved on first contact ÷ total | gap |
| **No‑Show / Cancellation Rate** `[GAP]` | Revenue‑weighted, per branch/doctor | gap |
| **Appointment→Visit (Show‑up) Rate** `[GAP]` | Visits ÷ appointments | gap |
| **Channel ROAS / Cost‑per‑Booked‑Visit** `[GAP]` | By campaign & source | gap |
| **SLA Adherence % / Escalation Rate** `[GAP]` | Within‑SLA tasks ÷ total | gap |
| **NPS / Retention / Churn** `[GAP]` | Survey + repeat behavior | gap |
| **Estimate‑vs‑Actual Variance, TPA Approval %, Days‑in‑AR** `[GAP]` | Revenue‑assurance set | gap |

---

## 8. Competitive Positioning `[BRD]`+`[GAP]`

| Capability | HRIP | Salesforce Health Cloud | LeadSquared Healthcare | Zoho/Generic |
|---|:--:|:--:|:--:|:--:|
| 360° patient timeline (clinical + non‑clinical) | ✅ | ✅ | ◐ | ◐ |
| Lead→Appt→Visit→Billing journey | ✅ Core | add‑on | ✅ | ◐ |
| **Closed‑loop revenue attribution (on billed ₹)** | ✅ **Differentiator** | ◐ | ◐ | ❌ |
| Native telephony (Tata Smartflo) | ✅ | via CTI | ✅ dialer | add‑on |
| HIS + **ABDM/ABHA** integration | ✅ | EHR (Epic) | EHR | limited |
| **India compliance (DPDP/DLT/WhatsApp)** | ✅ | ◐ | ◐ | ◐ |
| Deterministic repeat/golden‑record | ✅ | ◐ | ◐ | ❌ weak |
| India mid‑market price fit | ✅ | ❌ high | ◐ | ✅ |

**Wedge:** native Tata Smartflo telephony **+** ad‑spend→billed‑revenue closed loop **+** India compliance (DPDP/ABDM/DLT) — no incumbent delivers all three for the India mid‑market.

---

## 9. Non‑Functional Requirements (Business View) `[GAP]`

| Area | Requirement |
|---|---|
| **Availability** | 99.9% monthly uptime target; planned‑maintenance windows announced. |
| **Performance** | Screen‑pop < 1s from inbound webhook; dashboard loads < 3s; list views virtualized. |
| **Scale** | Multi‑tenant; millions of leads & call/event rows; per‑tenant branch hierarchy. |
| **Data Residency** | All tenant data in an **India region** (DPDP); per‑tenant region pinning optional. |
| **Localization** | Multi‑language UI & message templates (regional languages); ₹/INR + GST. |
| **Auditability** | Immutable audit on every PHI access/export/config change. |
| **Accessibility** | WCAG 2.1 AA target for tenant‑facing UI. |
| **DR** | RPO ≤ 15 min, RTO ≤ 1–4 h; quarterly restore tests. |

---

## 10. Regulatory & Compliance Requirements (India‑first) `[GAP]`

> These are **mandatory** for an India healthcare SaaS and must be in‑scope before go‑live.

- **DPDP Act 2023 + Rules 2025:** free/specific/informed/revocable consent per purpose; data‑principal rights (access/correct/erase/grievance); erasure with ≥48h notice + ≥1yr log retention; **breach notification within 72h**; Consent‑Manager interoperability; children/guardian safeguards. HRIP is **Data Processor**, tenant is **Data Fiduciary** — contracts & sub‑processor list required.
- **ABDM/ABHA (NHA):** facility HFR + clinician HPR registration; ABHA↔UHID mapping; consent‑based record linking.
- **TRAI‑DLT (SMS):** entity + header + **pre‑registered template** registration; classify Promotional/Transactional/Service‑Explicit/Implicit; DND + consent scrubbing with proof.
- **WhatsApp Business (Meta):** prior opt‑in; pre‑approved templates (Utility/Marketing/Auth); 24h service window; quality‑tier throttling. *(No DLT requirement for WhatsApp.)*
- **International (if global):** HIPAA (BAA, access controls, audit, encryption) for US; GDPR (lawful basis, DSAR, DPO, transfer) for EU. Architect consent/rights engine **jurisdiction‑pluggable**.

---

## 11. Implementation Phases `[BRD]`+`[GAP]`

| Phase | Scope | Duration `[BRD]` | Added `[GAP]` |
|---|---|---|---|
| **Phase 1 — CRM Core** | DB architecture, user mgmt, RBAC, master lead views, manual tracking. | 6–8 wks | **+ Multi‑tenancy control plane (M0), golden‑record dedup, consent ledger foundation.** |
| **Phase 2 — Telephony & Automation** | Telephony API, click‑to‑call, screen‑pops, mandatory disposition, core messaging. | 6 wks | **+ Consent/DND enforcement, template approval, SLA/escalation, masking/tokenization.** |
| **Phase 3 — HIS & Billing Sync** | Secure HIS integration, UHID, real‑time invoices. | 6–8 wks | **+ TPA/cashless, estimate‑variance, ABDM HFR/HPR, AR.** |
| **Phase 4 — Reporting & Intelligence** | Attribution, revenue dashboards, cohorts, AI insights. | 4 wks | **+ Advanced attribution models, ROAS ingestion, NPS, forecasting.** |

> **Note:** the gap additions may extend Phase 1–2 by ~2–4 weeks each; to be confirmed in the technical estimate (companion doc §Roadmap).

---

## 12. Assumptions

1. Each hospital chain is one tenant; branches are sub‑entities within a tenant.
2. HIS exposes an API/DB/webhook surface for patient + billing sync (vendor‑specific adapters needed).
3. Telephony provider is Tata Smartflo (or equivalent with webhook + click‑to‑call API).
4. WhatsApp via official Business Cloud API; SMS via DLT‑registered provider.
5. Primary currency ₹/INR; GST‑compliant platform invoicing.
6. Patients are not primary platform users in v1 (mini‑portal is optional/Phase 4).

## 13. Out of Scope (v1)

- Full EMR/clinical documentation (HRIP integrates with HIS, does not replace it).
- Pharmacy/diagnostics POS systems (integration only, not the system of record).
- In‑house payment processing (uses gateways).
- Native mobile apps (responsive web first; mobile is a later track).

## 14. Risks & Mitigations `[GAP]`

| Risk | Impact | Mitigation |
|---|---|---|
| HIS integration heterogeneity | High | Adapter pattern + HL7/FHIR normalization; per‑vendor connectors. |
| Regulatory non‑compliance (DPDP/DLT) | High | Consent engine + audit from Phase 1; legal review pre‑freeze. |
| Telephony webhook latency → slow screen‑pop | Med | Async ingest + WebSocket push; queue + fast‑200 pattern. |
| Bad auto‑merges (golden record) | Med | Human review queue; unmerge + audit. |
| LLM exposure of PHI | High | Send only aggregated/tokenized data; DPA/zero‑retention terms. |
| Scope creep from gap additions | Med | MoSCoW prioritization; phase gating; this freeze process. |

## 15. Glossary

| Term | Meaning |
|---|---|
| **HRIP** | Hospital Revenue Intelligence Platform (this product) |
| **HIS** | Hospital Information System (source of UHID & billing) |
| **UHID** | Unique Health ID within a hospital |
| **ABHA** | Ayushman Bharat Health Account (14‑digit national health ID) |
| **ABDM** | Ayushman Bharat Digital Mission |
| **HFR / HPR** | Health Facility / Healthcare Professional Registry |
| **RM** | Relationship Manager (front‑office agent) |
| **HVP** | High‑Value Patient |
| **LTV** | Lifetime Value |
| **DPDP** | Digital Personal Data Protection Act 2023 (India) |
| **DLT** | Distributed Ledger Technology registration (TRAI, for SMS) |
| **TPA** | Third‑Party Administrator (insurance) |
| **Golden Record / MDM** | Single authoritative patient identity record |

---

## 16. Open Questions & Decisions Required
*Resolve these before requirements freeze.*

| # | Question | Why it matters |
|---|---|---|
| Q1 | Confirm "Customer Login" = **hospital tenant**, and "Super Admin" = **SaaS operator** (vs. hospital super‑admin)? | Defines the M0 control‑plane scope & two‑tier RBAC. |
| Q2 | Target segment: PMJAY/government hospitals (ABDM mandatory) vs private mid‑market? | Sets ABDM (M11) priority. |
| Q3 | Multi‑branch required at launch, or single‑facility first? | Affects data model & Phase 1 scope. |
| Q4 | Confirmed telephony = Tata Smartflo only, or multiple providers? | Adapter scope. |
| Q5 | Which HIS products must be supported first (names/versions)? | Integration estimate & adapters. |
| Q6 | Is a patient‑facing mini‑portal in scope for v1 or deferred? | Phase 4 vs backlog. |
| Q7 | Sold only in India, or global from day one? | Drives HIPAA/GDPR engineering now vs later. |
| Q8 | Billing of the SaaS itself — self‑serve cards or invoice/PO? | M0 billing scope. |
| Q9 | AI insights (M9) — in v1 scope or fast‑follow? | LLM data‑handling & DPA. |
| Q10 | Data‑retention defaults & DPO ownership per tenant? | DPDP configuration. |

---

*End of Business Requirements Specification v1.0 (Draft for Freeze).*
