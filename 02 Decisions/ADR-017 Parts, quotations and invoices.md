---
id: ADR-017
type: decision
status: accepted
date: 2026-12-01
supersedes:
superseded_by:
---
# ADR-017 — Parts, quotations and invoices: Knot quotes locally, SQL owns the legal invoice

> **Extends [[ADR-002 V1 scope]]** — parts were V2 and pricing/invoicing was deferred there.
> This is a deliberate pivot: Knot gains a parts list, quotations, and invoices. The legal/tax
> invoice stays with the accounting system. **Design only — nothing is built.**

## The pivot (named on purpose)
Knot stops being "not a pricing tool." It becomes **monitoring + quoting + invoicing**. This is
a conscious positioning change from ADR-002, not a field added quietly.

## One source of truth per fact
- Parts **catalog, stock, purchasing, legal invoice** → the **accounting system** (SQL / AutoCount).
- Parts **used on a job**, **quotations**, **operational invoices** → **Knot**.

Knot never holds stock levels and never manages inventory.

## Parts
- A job carries a **parts list** (what the repair used).
- The parts **catalog is a read-only mirror** of the accounting system — filled by **manual
  import** first (part code, description, unit price), by an **API sync** later.
- Fill is **one-way** (accounting → Knot) and **reviewed before applying**: the screen shows
  **changed / new / removed**. **"Removed" = mark inactive, never delete** (old jobs keep their
  history — same rule as the jobsheet catalog).

## Quotations
Knot owns quotations fully — parts (mirrored price) + labour + a total. A quote is operational,
not a legal document, so it lives in Knot with no integration needed. The approved quote also
serves as the customer-approval record (closes [[Product gaps]] #8).

## Invoices
- Knot can create an invoice from an approved quote.
- A **Knot invoice is operational only.** The **legal/tax invoice always comes from the
  accounting system** — it owns the official number, SST, and e-Invoice (LHDN) validation.
- In Phase 2, Knot **posts** its invoice into SQL, which assigns the real number and tax and
  becomes the source of truth; Knot keeps a reference back (number + status).

## Two milestones
**Phase 1 — local, no integration**
1. Manual parts import
2. Quotation in Knot
3. Invoice in Knot (operational)

**Phase 2 — the full fetch (needs the accounting API)**
1. Sync parts from SQL (replaces manual import)
2. Quotation in Knot → post into SQL
3. Invoice in Knot → post into SQL

## Priority
**SQL Account first, AutoCount second** — the two largest in Malaysia. Everyone else → manual
import only, no dedicated integration until there is demand.

## Why
- A parts *list* is monitoring ("what went in / what's it waiting on"). A parts *master* in Knot
  would be a second catalog that must agree with the accounting one — double entry one level down.
- Quotations are operational and safe to own; they need no integration, so they ship first.
- The legal invoice carries a statutory number, tax, and e-invoice — those must stay with the
  accounting system, or two masters drift and compliance breaks.

## Consequences
- New concepts: a **parts catalog mirror** (read-only), a **parts-used line** on a job,
  **quotations**, and **operational invoices**.
- Knot now computes money on quotes/invoices — a real move past ADR-002's "no price fields."
- **Phase-1 local invoice is operational only; the legal/tax invoice always comes from SQL
  (e-invoice mandate).**
- Two integrations to maintain eventually (SQL, AutoCount); different APIs; the write side
  (posting documents) is heavier and licensed per workshop.
- **Sequencing open:** the V1 core loop (owner status page, ETA, live board) is not shipped.
  This does not jump that queue unless decided separately.

> [!note] Footnote 2026-12-03 — unit of measure maps to SQL's base unit; multi-UOM deferred
> The parts model built under this ADR carries a `unit_of_measure` string and one `unit_price`.
> Checked against SQL Account before settling: SQL stores a stock item as a **master + a UOM child
> table** (`ST_ITEM_UOM`) — several UOMs per item, each with its own price and a conversion rate to a
> base unit (PCS / CTN etc.). So Knot's flat `unit_of_measure` + `unit_price` is a deliberate
> **projection onto the base UOM** (`ISBASE`): a faithful, lossy mirror that Phase-2 sync maps cleanly
> by reading the base row. **Full multi-UOM (per-unit prices, conversions) is deferred** — see
> [[Deferred decisions]]. Also built: `created_by` on a part (who added it) and a parts-used line on a
> job (`job_parts`, editable, price seeded from the catalog at add-time).

## Related
- [[ADR-002 V1 scope]] · [[Data model]] · [[Intake flow]] ·
  [[ADR-014 Jobsheet is a fixed product-defined inspection]] · [[Product gaps]]
