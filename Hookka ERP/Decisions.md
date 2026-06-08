---
tags: [hookka, decisions, adr]
updated: 2026-04-27
---

# Decisions

> [!summary]
> Architectural / behavioural decisions that won't be obvious from reading the code. Each entry captures the trade-off at the time of choice. If a later decision overrides an earlier one, append a note rather than rewriting history — context is the value.

---

## ADR-001 — No ORM, raw SQL

**Date**: Phase 1, late 2025.
**Decision**: Skip Prisma/Drizzle. Use `env.DB.prepare(...)` directly.

**Why**:
- D1 is small. Schema fits on one screen.
- Migrations are just `.sql` files — no codegen lifecycle.
- Bundle size and cold-start matter on Workers; an ORM is dead weight.
- The legacy app *did* use Prisma — and the team knows enough SQL that the abstraction was a net negative.

**How to apply**: Reusable queries live in `backend/src/services/*.ts`. Don't inline non-trivial SQL in route handlers. Always use prepared statements with bind params (no string concat).

---

## ADR-002 — Money as integer sen

**Date**: Phase 1.
**Decision**: All monetary columns are `INTEGER`, in sen. RM 1,234.56 = `123456`.

**Why**:
- SQLite has no `DECIMAL`. `REAL` drifts.
- Multiplication in pricing rules (e.g. fabric × tier × qty) compounds error fast.
- One canonical formatter (`formatRM`) keeps display consistent.

**How to apply**: Never store floats for money. Convert to sen at the API boundary (`Math.round(rm * 100)`). Display only via `formatRM(sen)`. See [[Sen Integer Money]].

---

## ADR-003 — Don't port Apps Script literally

**Date**: Phase 1, before Phase 4.
**Decision**: The Apps Script's 39-column flat grid + 6-pass auto-fill + colour-as-state shape is a *spreadsheet workaround*, not a business rule. Redesign for web-app strengths.

**Why**:
- Forms, real-time updates, proper state machines, SQL queries — none of these fit a 39-col spreadsheet.
- Slavish ports drag bad assumptions (e.g. colour as primary state) into a relational model.

**How to apply**:
- If the script does X because *spreadsheets can't do Y* → redesign.
- If the script does X because *the business rule requires it* (e.g. pricing math, dept dependencies) → port faithfully.
- The legacy app's `confirmSalesOrder` 350-LOC handler is the gold reference for *rules*, not *shape*.

---

## ADR-004 — Light theme, Manrope, ERP-Houzs aesthetic

**Date**: Phase 1 polish.
**Decision**: The brand-guideline PDF leans dark/industrial, but the day-to-day surface is **light cream + Manrope sans + paper-grain canvas**, mirroring the sibling [[Houzs ERP/00 Home|Houzs ERP]] visual language.

**Why**:
- The team uses both apps. Visual continuity reduces context-switch cost.
- A pure dark surface fatigues over an 8-hour office shift; sidebar-only dark is enough industrial accent.
- Manrope is a free open analog to Acumin Variable, which is the brand spec.

**How to apply**:
- Sidebar = dark raisin (`raisin-900`), everything else light (`stone-50` page, `white` cards).
- Page titles: 28px extrabold with a taupe eyebrow ornament.
- Tables, not cards, for data-dense pages. See [[Brand & Aesthetic]].

---

## ADR-005 — Dual wrangler env deploy

**Date**: Phase 2 cutover.
**Decision**: Backend deploys to **both** `default` and `--env production`. The Pages frontend's `.env.production` points at the `-production` worker.

**Why**:
- The default-env worker is what local dev / preview hit; missing a deploy there breaks the dev preview.
- `--env production` is what prod Pages hits; missing that one breaks customers.
- Skipping either has bitten us once already — see the project memory entry on this.

**How to apply**: After any backend change, run **both**:

```bash
npx wrangler deploy
npx wrangler deploy --env production
```

If only one is needed (rare), say so explicitly in the commit message.

---

## ADR-006 — Sofa modules are peers, not "primary + extras"

**Date**: Phase 5 audit.
**Decision**: A sofa SO line's modules (e.g. `LHF + CNR + RHF`) are equal peers. There is no "main" module. Display every module's own variant suffix everywhere.

**Why**:
- The original implementation stored only the *primary* in `sales_order_items.product_id`, with the rest as text in `additional_product_codes`. The frontend joined `product_code` from this primary, so all 3 work orders showed `LHF` regardless.
- The `confirm` flow already resolved per-module SKUs into `work_orders.sku_part`, so the data was there — just not displayed.

**How to apply**: Frontend prefers `wo.sku_part ?? wo.product_code ?? "—"` for variant chips, base-model derivation, and sticker output. See [[Multi-Module Sofa Lines]].

---

## ADR-007 — SO state can move backwards via Revert to DRAFT

**Date**: Phase 5 audit.
**Decision**: Add an explicit **Revert to DRAFT** transition that cancels the plan + WOs and flips the SO back to editable.

**Why**:
- Real workflow: a sales clerk confirms early, the customer adjusts a spec, and the team needs to re-edit without manually unpicking the production plan.
- Hard-deleting and re-creating loses the `customer_po_no`, `notes`, and audit trail.

**How to apply**:
- Allowed when SO status is `CONFIRMED` or `IN_PRODUCTION` *and* no piece has been completed downstream (the endpoint checks this).
- Plan + WOs are CANCELLED, not deleted — they remain queryable in the audit history.
- Blocked from `DELIVERED`, `INVOICED`, `CLOSED`. See [[Sales Order Lifecycle]].

---

## ADR-008 — App is an installable PWA

**Date**: 2026-04-27.
**Decision**: Convert the SPA into a fully-fledged PWA via `vite-plugin-pwa` + Workbox.

**Why**:
- Shop-floor workers use phones with patchy wifi. Standalone mode + offline cache lets the worker view + tracker keep functioning.
- "Add to home screen" gives the team a feel of a real app without a native build.
- API NetworkFirst with a 4s timeout means online users don't see stale data unnecessarily.

**How to apply**: See [[PWA & Offline]].

---

## ADR-009 — Cancel + Meta-edit + Revert as three separate operations

**Date**: 2026-04-27.
**Decision**: Provide three distinct SO post-DRAFT operations rather than one generic "edit".

**Why**:
- **Cancel** is a soft-delete with cascading status updates — irreversible from the user's POV.
- **Meta-edit** changes only `customer_po_no`, `delivery_date`, `notes` — never line items or pricing.
- **Revert to DRAFT** is the heavy hammer for re-editing line items.

Three buttons make the user's intent explicit and the audit trail clean.

**How to apply**: Wire each to its own backend endpoint with its own permission gate. Don't fold them into a generic `PATCH /sales-orders/:id`.

---

## See also

[[Roadmap]] · [[Architecture]] · [[Tech Stack]]
