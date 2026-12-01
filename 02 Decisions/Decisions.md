---
type: index
updated: 2026-12-02 (ADR-018 accepted — activities are one shared polymorphic tenant-scoped log; the schema's first jsonb) · prior: 2026-12-01 (ADR-017 accepted — parts/quotations/invoices, extends ADR-002; ADR-016 indexed late, both were missing from this list) · prior: 2026-08-19 (ADR-015 accepted — jobsheet storage decided, extends ADR-014; prior: ADR-014 accepted — jobsheet reversed to fixed/product-defined, supersedes ADR-003's owner-configurable core)
---
# Decisions
Why the product is built the way it is. **One file per decision (ADR).** Once accepted, an
ADR is not edited — if you change your mind, write a *new* ADR that supersedes the old one,
so the reasoning history never disappears.

New structural choice → new ADR with the next number.

## Accepted
- [[ADR-001 Core stack]] — Rails monolith + Hotwire + Postgres, Devise auth, PaaS hosting (the founding technical decision)
- [[ADR-002 V1 scope]] — V1 = job monitoring only; parts → V2, technician → V3; pricing deferred
- [[ADR-003 Digitized jobsheet in V1]] — V1 also includes an owner-configurable jobsheet (the adoption wedge) — **superseded by [[ADR-014 Jobsheet is a fixed product-defined inspection]]** (2026-08-19; the owner-configurable core is dropped, the per-visit anchor stands)
- [[ADR-004 Multi-tenant foundation]] — Workshop tenant, thin User, Employment edges, session re-verification
- [[ADR-005 Acknowledged handoffs in V1]] — every ownership handoff (stage / blocker / technician) is acknowledged; the ack lives on the event record
- [[ADR-006 Ownership separate from Employment]] — Ownership edge (governance) split from Employment (operations); signup creates the person, workshop creation is a post-signup act; access resolved through one door
- [[ADR-007 Row-Level Security pulled into Sprint 1]] — database-enforced tenant isolation (Postgres RLS) built alongside the tenant tables, not deferred; schema-per-tenant re-examined and rejected again
- [[ADR-008 Crew joining requires acceptance]] — joining a workshop is bilateral (invitee accepts); leaving is unilateral (termination needs no ack); the `Invitation` becomes a `pending → fired → accepted/declined` state machine; supersedes ADR-006's passive add-crew clause
- [[ADR-009 Account deletion is refusal-first]] — **carries the lifetime invariant: a workshop cannot exist without an Ownership.** Deletion refused for accounts with edges/history (derived from that invariant + append-only history); bare accounts delete freely; last owner can never delete while the workshop stands (escape routes parked); PDPA/anonymization deferred with a dated trigger
- [[ADR-010 WorkshopStaff supersedes the edge split]] — `WorkshopEmployment` + `WorkshopOwnership` collapse into one `WorkshopStaff` record (`owner` boolean, governance) + append-only `WorkshopStaffRole` rows (operations); actors AND holdings point at the tenant-local person via a composite `(actor_id, workshop_id)` FK (DB-enforced actor isolation); supersedes ADR-006 §1 and Data model's "actions → User"
- [[ADR-011 Acknowledgement as stored visibility]] — **extends ADR-005, does not supersede it**: the receiver is **stored at write time** (`receiver_id`), so "waiting on whom" is a plain, always-answerable query — **no inbox, no confirm button**, just a *"Waiting on &lt;name&gt;"* line on the manager's board, cleared implicitly by acting on the job. Restores ADR-005's original `to_user` and fixes an append-only bug; settles [[Product gaps]] #5 (the Sprint 4 gate). *(Reshaped 2026-07-28 — the 2026-07-24 holder model was studied and dropped.)*
- [[ADR-012 Intake-Job two-level aggregate]] — **extends ADR-011**: splits the overloaded `Job` into **Intake** (the car's visit) → **Job** (one repair, its own stage/crew/blockers). Intake stores its terminal position (`status` enum, door-written); **`ready` is the derived reading** — all jobs terminal with ≥1 done ([[Architecture laws]] #3). `deliver!` moves to the Intake; receivers stay **stored at write time** across both levels, and intake `deliver!` sweeps its jobs to close the done-notices. HFP moves to a **non-acknowledgeable** intake blocker (no direction = no ack pair); `blocks` is the single discriminator (`done`→JobBlocker, `delivered`→IntakeBlocker). Sequenced as **Sprint 4.5** (design pass + schema squash) before the S6 board — no prod data = cheapest migration now.
- [[ADR-013 The door decomposed]] — **extends ADR-012**, reverses its "single service object" ruling. A door owns state moves only: creation left for `CreateIntake`/`CreateJob` (a birth isn't a transition), authorization left for a new `Permissions` class (checked at the controller boundary, returning the `WorkshopStaff` to stamp), and the door split by level — `JobActions` (repair) + `IntakeActions` (visit), one shared `ActionRefused`. Standing invariant recorded: a door verb is reached only from a gated controller or another door.
- [[ADR-014 Jobsheet is a fixed product-defined inspection]] — **supersedes ADR-003's owner-configurable core**: the jobsheet's fields are set by the product and versioned in code, not owner-CRUD at runtime — reverses the S5.1/S5.2 EAV build (discarded, branch `s5-jobsheet-models`). Reason: configurability was the sole source of lost print control plus template-versioning/drift complexity; a fixed sheet deletes both. The filled sheet stays per-visit (ADR-012, unchanged). Storage structure for the drafted 39-item mixed-type field list is undecided, deferred to [[Inspection jobsheet — design brief]] along with two noted-not-designed expansions (multiple inspection types; an exterior damage diagram). S5.4 (owner field-admin UI) is dropped. **Storage decided by [[ADR-015 Jobsheet answers are rows against a frozen question set]]** (2026-08-19).
- [[ADR-015 Jobsheet answers are rows against a frozen question set]] — **extends ADR-014**, decides the storage the design brief deferred: templates as Ruby constants (per inspection type, mechanism for multiple types built now, content added later); a thin `jobsheets` header (1:1 per Intake) carrying `inspection_type` + a frozen `item_keys` snapshot; field-level `jobsheet_answers` rows with two value columns (`choice` for rating/boolean/enum, `measurement` for numeric) and an explicit `not_applicable`. No door — nothing to veto, concurrent multi-actor fill, `inspected_by` per row. Frozen `item_keys` closes the drift-on-addition gap ADR-014 didn't anticipate; catalog keys are permanent (retire, never rename/delete). Freeze-on-terminal applies [[Architecture laws]] #8; completion is derived per [[Architecture laws]] #3. Customer complaints move off the jobsheet entirely — they're Intake free text, not a fixed-form field.
- [[ADR-016 Tenant-local actor params are WorkshopStaff]] — every tenant-local actor param and column names a **`WorkshopStaff`**, never a `User` and never a `WorkshopStaffRole`; settles the `staff_role_id` naming drift the job page surfaced. *(Accepted 2026-11-19; indexed late — see the note below.)*
- [[ADR-017 Parts, quotations and invoices]] — **extends [[ADR-002 V1 scope]]**, where parts were V2 and pricing/invoicing deferred: a deliberate **pivot** from "not a pricing tool" to monitoring + quoting + invoicing. One source of truth per fact — catalog, stock, purchasing and the **legal/tax invoice** stay with the accounting system (SQL Account first, AutoCount second); **parts-used-per-job, quotations and operational invoices** are Knot's. The parts catalog is a **read-only mirror**, never a master (a Knot master would be double entry one level down), filled by manual import then API sync, one-way and reviewed before applying, with "removed = mark inactive, never delete". Quotations ship first — operational, no integration — and double as the customer-approval record (closes [[Product gaps]] #8). A Knot invoice is operational only; Phase 2 posts it into the accounting system, which owns the statutory number, SST and e-Invoice. The pain diagnosed as **double entry ≠ invoicing** — the re-keying is the registry, not the money. **Design only, nothing built**, and the ADR itself fences the sequencing: it does not jump the unshipped V1 core loop (owner status page, ETA, live board) unless decided separately.
- [[ADR-018 Activities are a shared polymorphic log]] — who changed what, when, across models. **One shared `activities` table**, hand-rolled, polymorphic on the subject (`trackable`), models opt in via a `HasActivities` concern — driven by [[ADR-017 Parts, quotations and invoices]] naming parts, quotations and invoices as three consumers. Actor is **WorkshopStaff** on the composite `(id, workshop_id)` FK, never `User`; `workshop_id` + RLS; append-only; the write lives in the model method that owns the change, feeding `saved_changes` into a `changes` **jsonb** column (display-only — the schema's first jsonb, justified by multi-field edits, and clear of [[ADR-015 Jobsheet answers are rows against a frozen question set]]'s queried-value objection). `public_activity` was considered and rejected: its `owner` is a polymorphic `User` and its table carries no tenant/RLS — both invariant breaks. **Design only, nothing built.**

See also [[Architecture laws]] (invariants) and [[Rejected alternatives]] (dead ends, do not re-propose).

> [!note] Index hygiene *(2026-12-01)*
> ADR-016 and ADR-017 existed as files before they were listed here — the index had fallen two
> behind. This list is the only place the full set is enumerated, so an ADR that is written but
> unindexed is effectively invisible to anyone orienting from the vault's front door. Add the entry
> in the same commit as the ADR.

## Open questions (not yet decided)
Not decisions yet. When one is settled, promote it to a numbered ADR.
- *(none currently)*

**Resolved:**
- ~~Account deletion semantics~~ → promoted to [[ADR-009 Account deletion is refusal-first]]
  (2026-07-14; all three open edges ruled — escape routes and PDPA parked in [[Deferred decisions]]).
- ~~Exact job stages~~ → defined in [[Stage model]]. Kept deliberately adjustable (add/remove as we learn), so **not** frozen as an ADR.

*(Feature-level questions, like the owner notification channel, live with their module — see [[Open questions]] in Module 1 — not here.)*

## Later
- When this list gets long, replace the manual "Accepted" list with a Dataview query over `type: decision`.
