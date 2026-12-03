---
id: ADR-018
type: decision
status: accepted
date: 2026-12-02
supersedes:
superseded_by:
---
# ADR-018 — Activities: one shared, polymorphic, tenant-scoped log

Parts need a change log (who added / changed / disabled, when). [[ADR-017 Parts, quotations and invoices]]
puts quotations and invoices next, which need the same — three named consumers, not a guess. So the
log is **one shared table**, not one per model.

## Decision
A single `activities` table, **hand-rolled**, polymorphic on the subject. Models opt in via a
`HasActivities` concern.

| column | role |
|---|---|
| `workshop_id` | tenancy — RLS + composite-FK anchor |
| `trackable_type` / `trackable_id` | the subject (Part, later Quotation, Invoice) — polymorphic |
| `key` | the action, namespaced: `part.updated`, `part.disabled` |
| `changes` (jsonb, nullable) | per-field `{field => [old, new]}`; null for lifecycle rows |
| `created_by` | the actor — **WorkshopStaff**, composite `(id, workshop_id)` FK |
| `created_at` | when |

## Rules
- **Actor is WorkshopStaff, never User** — composite FK makes a cross-tenant actor a DB violation (ADR-010).
- **Tenant-scoped** — `workshop_id` + RLS, like every other table. No untenanted rows.
- **Append-only** — written, never updated or deleted.
- **The write lives in the model method that owns the change**, feeding `saved_changes` into `changes`
  — so the diff is Rails-computed, not hand-passed, and can't lie.
- `changes` is **display-only**: never queried or sorted. Trending on price lives on the frozen
  job-part line, not here.

## public_activity — considered, rejected
The gem's `owner` is polymorphic (points at `User`) and its table has no `workshop_id`/RLS — it
breaks both invariants above, and installing it on Rails 8 is unverified. This is its data model
rebuilt to fit: polymorphic on the subject, rigid on the actor and the tenant.

## jsonb, against ADR-015
[[ADR-015 Jobsheet answers are rows against a frozen question set]] rejected jsonb for *queried,
sorted* answer values. A changeset is display-only, so that objection doesn't apply — and a
multi-field edit (description + price in one save) genuinely needs a structured payload. First jsonb
column in the schema; recorded as a deliberate precedent.

## Consequences
- New: an `Activity` model + `HasActivities` concern; Part is the first consumer.
- `created` rows store no `changes` (full-attribute diff is noise); the row + actor is the fact.
- Every future audited model follows this shape — no second mechanism.

> [!note] Footnote 2026-12-03 — four build refinements (ADRs are never edited)
> The log was built as its first consumer (Part) wired up; four decisions changed from this ADR's
> letter, all recorded here:
> 1. **`changes` → `changeset`.** `changes` is a reserved ActiveModel::Dirty method — a column by
>    that name fails to load (DangerousAttributeError). Mandatory rename; the stored shape is unchanged.
> 2. **`key` → `event_type`.** `key` was inherited from public_activity, where it is the i18n lookup
>    key; we aren't rendering via i18n, so the column is named for what it holds — the event name.
> 3. **Actor required + logging explicit, not a callback.** created_by is NOT NULL (every logged
>    change has an author; the nullable-for-system-writes premise is dropped — logging is request-only).
>    And logging is an **explicit `log_activity` call at the action site**, never an after_save
>    callback — which actually *realigns* with this ADR's "the write lives in the method that owns the
>    change", and gives the caller control of the event_type and changeset. Trade accepted: a dev can
>    forget to log. A non-request writer (seed, console, future sync) must set Current or not log.
> 4. **No `part.created` row.** Creation is a property of the record, so Part gained a `created_by`
>    column (created_at = when, created_by = who) and the create path logs **nothing**. The log is
>    for *changes*. Other consumers (Quotation, Invoice) may still choose to log their own `.created`.

## Related
- [[ADR-017 Parts, quotations and invoices]] · [[ADR-010 WorkshopStaff supersedes the edge split]] ·
  [[ADR-015 Jobsheet answers are rows against a frozen question set]] · [[Architecture laws]]
