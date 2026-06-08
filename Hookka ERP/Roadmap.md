---
tags: [hookka, roadmap]
updated: 2026-04-27
---

# Roadmap

> [!summary]
> Phase plan from `CLAUDE.md` plus what's actually shipped vs pending. Phases 1–5 are live in production; Phase 6 (remaining placeholder modules) is the next push. Anything labelled "tech debt" is real but not blocking.

## Phase plan (from CLAUDE.md)

| Phase | Title                                                                                        | Status                            |
| ----- | -------------------------------------------------------------------------------------------- | --------------------------------- |
| 1     | Foundation — schema, auth, user/role admin, shell, brand tokens                              | ✅ Shipped                         |
| 2     | Masters — customers, products, fabrics, materials, pricing                                   | ✅ Shipped                         |
| 3     | BOM with template tokens                                                                     | ✅ Shipped                         |
| 4     | Sales orders + confirm flow                                                                  | ✅ Shipped                         |
| 5     | Production — plans, WOs, job cards, dept dashboards, batch print                             | ✅ Shipped                         |
| 5+    | Audit batches 1–4 + Slice A & B                                                              | ✅ Shipped                         |
| 6     | Remaining placeholder modules — inventory, procurement, warehouse, QC, accounting, employees | 🚧 In progress (delivery shipped) |
| 7     | Polish, cron handlers, error boundaries, cutover                                             | ⏳ Pending                         |

## Recently shipped (last ~2 weeks)

- **PWA conversion** (`f1f53f8`, 2026-04-27) — installable, Workbox runtime cache, offline indicator, update prompt. See [[PWA & Offline]].
- **SO Revert to DRAFT** (`7813d7c`) — cancel plan + WOs, flip SO editable. See [[Sales Order Lifecycle]].
- **SO Cancel + Meta-edit + Delete-when-cancelled** (`0ca9a4a`).
- **Multi-module sofa variant display fix** (`7e53ecf`) — see [[Multi-Module Sofa Lines]].
- **Worker station + per-piece stepper** (`55fbee8`).

## Phase 6 — what's left

| Module          | Status                                           |
| --------------- | ------------------------------------------------ |
| Delivery & Fleet| ✅ DOs + signatures + PDFs shipped               |
| Inventory       | ⏳ Stock movements wired; UI placeholder         |
| Procurement     | ⏳ Placeholder                                   |
| Warehouse       | ⏳ Placeholder                                   |
| QC              | ⏳ Placeholder                                   |
| Accounting      | ⏳ Placeholder (independent ledgers per org)     |
| Employees       | ⏳ Placeholder (overlap with Settings → Users)   |

## Phase 7 — polish

- [ ] Cron handler — clean up expired invitations, archive completed plans, prune orphaned R2 blobs.
- [ ] Error boundaries at every route segment (some pages already have them).
- [ ] Production cutover from legacy `../hookka-erp/` — final data migration script.
- [ ] PWA push notifications (worker station completions → ops lead).

## Open tech debt

- **`organisation_id` not on every join** — a few list queries trust the SO row's org without re-asserting downstream. Tighten before adding a third tenant.
- **Bedframe pricing rule engine in TS** — should mirror the legacy Prisma reference more aggressively. Sub-cases (HB-only halving, height surcharge edges) need targeted unit tests.
- **`sku_part` only on `work_orders`** — for sticker reprints we still join `sales_order_items` for the parent SO line code. Consider denormalising onto `job_cards` if reprint volume grows.
- **Audit batches 5+** — the audit log's filter UI is functional but lacks role-based slicing.

## Forward-looking ideas (not committed)

- **Continuous-scan worker mode** — instead of the per-piece stepper, an always-on QR scan loop that auto-commits each piece. Discussed; deferred until floor team requests it.
- **OHANA → external customer pricing override matrix** — currently 65% markup from HOOKKA cost; eventually per-customer override sheets.
- **PDF batch print with stickers + DO + tracker QR on a single A4** — material savings for ops.

## Reference

- Plan file: `C:\Users\User\.claude\plans\groovy-humming-corbato.md` (overall plan, kept for context).
- Specs: `docs/01-MAIN-SPECIFICATION.md` and `docs/02-DATABASE-SCHEMA.md`.

See also: [[00 Home]] · [[Decisions]]
