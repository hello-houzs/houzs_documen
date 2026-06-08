---
tags: [hookka, glossary]
updated: 2026-04-27
---

# Glossary

> [!summary]
> Terms that mean something specific in Hookka ERP. If a word here also has a generic industry meaning, the entry covers what *we* mean by it.

---

**Accessory** — One of the four product categories. **Stock-only** — never enters production. SO line is just product + qty + unit price.

**Apps Script** — The legacy Google Apps Script system this ERP replaced. Reference, not gospel — see [[Decisions#Don't port Apps Script literally]].

**Audit log** — Append-only `audit_events` table. Settings → Audit page renders it. Batches 1–4 are shipped.

**Base price** — Bedframe pricing component derived from `fabric tier × SKU pricing column`. See [[Bedframe Pricing]].

**Bedframe (BF)** — One of the four product categories. Full 8-dept production chain. Components: **Divan** + **HB** (headboard).

**BOM** — Bill of Materials. Per-product recipe with qty + unit per material. Supports `{token}` resolution at sales-order time. See [[BOM]].

**Card** (job card) — A single piece-level work unit. Workers tick off cards in their station. Sticker-printed for the shop floor.

**Confirm flow** — The 350-LOC backend transaction that turns a DRAFT SO into a real production plan with work orders + job cards. See [[Confirm-to-Job-Cards Pipeline]].

**CNR** — A **module** of a sofa SO line (centre/corner). Peers with LHF and RHF. Not a product on its own.

**Custom Order** — One of the four product categories. Free-form bespoke item. Sales clerk types description + price; can route through any subset of departments.

**Department** (`dept`) — One of 8 production stages. See [[Production Departments]].

**Divan** — A **component** of a Bedframe (NOT a category). The base box the mattress sits on.

**DO** — Delivery Order. Generated from a confirmed SO; signed via `SignaturePad` and PDF-rendered.

**Fabric tier** — Pricing band (`A`, `B`, `C`, …) attached to each fabric. Multiplied with the SKU's per-tier column to get the [[Bedframe Pricing|base price]].

**HB** — Headboard. Component of a bedframe. **HB-only orders halve the base price** — see [[Bedframe Pricing]].

**Hookka** — `HOOKKA INDUSTRIES SDN BHD` — the manufacturing company. One half of the multi-tenant setup. See [[Two Companies One System]].

**Job card** — One row in `job_cards`. Represents a single piece going through one department. Multiple cards per work order (one per piece × per dept).

**LHF** — Left-hand-facing sofa **module**. Peer with CNR and RHF. See [[Multi-Module Sofa Lines]].

**Module** (sofa) — A logical sub-product of a sofa SO line. A 3-seater might be `LHF + CNR + RHF`. Each module gets its own resolved SKU and its own work-order chain. NOT to be confused with "feature module" in the UI sense.

**OHANA** — `OHANA MARKETING` — the B2B trading arm. Buys from HOOKKA at a 65% markup, sells to external customers. Independent accounting. See [[Two Companies One System]].

**Organisation** (`organisation_id`) — The multi-tenancy boundary. HOOKKA and OHANA each have one. See [[Multi-Org Isolation]].

**Per-piece stepper** — Worker UI for marking individual job cards complete one at a time, instead of bulk-completing a whole work order.

**Plan** (`production_plans`) — Container for all work orders generated from one confirmed SO. Status mirrors the SO at high level.

**PWA** — Installable web app. See [[PWA & Offline]].

**Revert to DRAFT** — SO operation that cancels the plan + work orders and flips the SO back to DRAFT for re-editing. See [[Sales Order Lifecycle]].

**RHF** — Right-hand-facing sofa **module**. Peer with LHF and CNR.

**Sen** — 1/100 of a Malaysian Ringgit. Money is stored as integer sen. See [[Sen Integer Money]].

**SKU part** — `work_orders.sku_part`. The per-module resolved code (e.g. `5531-CNR`). Distinct from `product_code` which is the SO line's primary product. Critical for [[Multi-Module Sofa Lines|multi-module display]].

**SO** — Sales Order. Lifecycle: DRAFT → CONFIRMED → IN_PRODUCTION → READY → DELIVERED → INVOICED → CLOSED. Plus CANCELLED at any non-terminal point. See [[Sales Order Lifecycle]].

**Sofa (SF)** — One of the four product categories. Full 8-dept production chain. Components: Base + Cushion + Arm 1 + Arm 2 (variable).

**Special order surcharge** — Sum of matching rows in `price_special_order` added to a bedframe's total. See [[Bedframe Pricing]].

**Stock-only** — A product type that never enters production. **Accessory** is the only category with this property.

**Token** — A `{name}` placeholder inside a BOM template. Resolved at SO confirm time using the line's variant/dimension context. e.g. `{divanInch}` → `12`. See [[BOM Tokens]].

**Tracker** (public) — `/track/:code` — unauthenticated SO progress page for customers. Shows status, dept progress, ETA.

**WO** — Work Order. One row per module per SO line. Has its own `sku_part`, status, dept progression.

---

## See also

[[00 Home]] · [[Database Conventions]] · [[Production Departments]]
