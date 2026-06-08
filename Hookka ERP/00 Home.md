---
tags: [moc, hookka, erp]
type: map-of-content
updated: 2026-04-27
---

# Hookka ERP — Vault Home

> [!abstract] What this is
> Internal ERP for **HOOKKA INDUSTRIES SDN BHD** (Malaysian furniture manufacturer — bedframes & sofas) and its sibling trading arm **OHANA MARKETING**. Cloudflare Workers + D1 + R2 backend, React/Vite SPA frontend, installable PWA. Two companies share one system with independent accounting. This vault is the human-readable counterpart to the codebase — concepts, decisions, and module guides that don't belong in `git log`.

---

## Start here

- [[Tech Stack]] — what runs where, and why
- [[Architecture]] — backend + frontend layout
- [[Database Conventions]] — Prisma → SQLite translation rules
- [[Auth & ACL]] — sessions, permissions, multi-org scoping
- [[Glossary]] — vocabulary unique to this system

## Modules

| Module                          | One-line                                                  |
| ------------------------------- | --------------------------------------------------------- |
| [[Sales Orders]]                | Customer orders, confirm flow, cancel/meta-edit/revert    |
| [[Production]]                  | Plans, work orders, job cards, department tracker         |
| [[BOM]]                         | Per-product material recipes with `{token}` resolution    |
| [[Pricing]]                     | Bedframe rule engine: base × tier + divan + leg + height  |
| [[Customers & Products]]        | Master data for the four product categories               |
| [[Fabrics & Materials]]         | Fabric tiers, raw materials, stock movements              |
| [[Worker Stations]]             | Per-piece stepper for shop-floor entry                    |
| [[Delivery & Fleet]]            | DOs, signatures, PDF rendering                            |
| [[Settings & Audit]]            | Users, roles, invitations, audit log                      |
| [[PWA & Offline]]               | Installable PWA + Workbox runtime caching                 |

## Concepts (the "why" pieces)

- [[Two Companies One System]] — HOOKKA + OHANA in one tenant
- [[Multi-Org Isolation]] — `organisation_id` everywhere
- [[Production Departments]] — the 8-dept dependency graph
- [[Sales Order Lifecycle]] — DRAFT → CONFIRMED → … → INVOICED
- [[Confirm-to-Job-Cards Pipeline]] — the 350-LOC fan-out
- [[Multi-Module Sofa Lines]] — LHF + CNR + RHF and the variant bug
- [[Bedframe Pricing]] — five additive components, halved if HB-only
- [[BOM Tokens]] — `{divanInch}` → 12 at runtime
- [[Sen Integer Money]] — RM stored × 100
- [[Brand & Aesthetic]] — light theme, Manrope, ERP-Houzs cousin

## Decisions log

- [[Decisions]] — ADRs in one place

## Forward-looking

- [[Roadmap]] — phases shipped, what's next

---

## How this vault is organised

```
Hookka ERP/
├── 00 Home.md                  ← you are here
├── Tech Stack.md
├── Architecture.md
├── Auth & ACL.md
├── Database Conventions.md
├── Glossary.md
├── Decisions.md
├── Roadmap.md
├── Modules/
│   ├── Sales Orders.md
│   ├── Production.md
│   ├── BOM.md
│   ├── Pricing.md
│   ├── Customers & Products.md
│   ├── Fabrics & Materials.md
│   ├── Worker Stations.md
│   ├── Delivery & Fleet.md
│   ├── Settings & Audit.md
│   └── PWA & Offline.md
└── Concepts/
    ├── Two Companies One System.md
    ├── Multi-Org Isolation.md
    ├── Production Departments.md
    ├── Sales Order Lifecycle.md
    ├── Confirm-to-Job-Cards Pipeline.md
    ├── Multi-Module Sofa Lines.md
    ├── Bedframe Pricing.md
    ├── BOM Tokens.md
    ├── Sen Integer Money.md
    └── Brand & Aesthetic.md
```

> [!tip] Convention
> Module notes describe **what** the surface does. Concept notes describe **why** a pattern exists. Decisions capture **trade-offs** at the time of choice. If a piece of knowledge would rot when the code changes, it belongs in code comments — not here.

> [!info] Sibling vault
> See [[Houzs ERP/00 Home|Houzs ERP]] — the same code skeleton was used as the starting point. Patterns shared between the two are noted in [[Decisions]].
