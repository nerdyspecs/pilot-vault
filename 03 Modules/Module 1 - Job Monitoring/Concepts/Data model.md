---
type: concept
module: M1
updated: 2026-12-11 (Session 52 — §The jobsheet rewritten as §The inspection: lines carry their own question, one answer scale, several inspections per visit; ADR-019) · prior: 2026-11-26 (complaint moved back onto intakes, `7415af7` — the jobsheets-header placement is superseded; prior: 2026-08-19 (Session 35 — S5.1 built (catalog/migration/models); at build re-snapshot dropped (item_keys/inspection_type attr_readonly) and complaint moved to the jobsheets header — both footnotes narrowing ADR-015; prior: Session 34 — jobsheet storage decided, ADR-015; entity map + freeze rule filled in; prior: jobsheet section rewritten for the fixed/product-defined model — ADR-014; storage structure deferred to design brief))
---
# Data model
Customers, vehicles, jobs, and who's allowed to touch them.

**The shape: a routing problem, not a customer database.** Every entity answers, per job,
*"who's responsible and who do we talk to?"* — see [[Product overview]]. Tenancy + user rules
live in [[ADR-004 Multi-tenant foundation]] and [[Architecture laws]]; this note is the entity map.

> [!warning] The entity map below predates [[ADR-010 WorkshopStaff supersedes the edge split]] (2026-07-21)
> The `WorkshopEmployment` / `WorkshopOwnership` edges shown below **no longer exist** — they
> collapsed into one **`WorkshopStaff`** record (`owner` boolean) + append-only
> **`WorkshopStaffRole`** rows, and every actor/holder column points at `WorkshopStaff`. The old
> shape is kept for its reasoning; the reconciliation is the `[!note]` under §Resolved and ADR-010.

> [!warning] The entity map also predates [[ADR-012 Intake-Job two-level aggregate]] (2026-08-03)
> **`Job` no longer sits directly under `Vehicle`.** An **`Intake`** (one car's visit) now sits
> between them and carries the triple-stamp + jobsheet + token this note used to put on `Job`;
> a `Job` (one repair) `belongs_to :intake` and reaches vehicle/customer through it. The diagram
> below is redrawn to the current shape; §Resolved's "Job stamps its customer" reasoning is kept
> — it now applies to **Intake**, not Job (a visit is stamped once at intake; a job never was
> the thing that should have carried it). See [[Intake]] for the full note.

> [!warning] The jobsheet section predates [[ADR-014 Jobsheet is a fixed product-defined inspection]] (2026-08-19)
> The `JobSheet` / `JobSheetField` / `JobSheetFieldValue` EAV model described below **no longer
> exists** — that build (branch `s5-jobsheet-models`) was discarded. The jobsheet is now a
> **fixed, product-defined** inspection form; owners no longer CRUD fields. The per-visit anchor
> (keyed on `intake_id`) is unchanged. §The jobsheet below is rewritten to the new shape.

> [!note] Storage decided — [[ADR-015 Jobsheet answers are rows against a frozen question set]] (2026-08-19)
> The structure this warning left open is now settled: templates in code, a thin `Jobsheet`
> header, field-level `JobsheetAnswer` rows. *(⚠ 2026-12-11 — that shape is itself superseded; the
> section is now §The inspection, see its own warning.)*

## Entities (v1)
```
User (thin login) ─*─ WorkshopEmployment ─*─ Workshop (tenant)
      role: technician | service_advisor | parts_advisor | workshop_manager
User (thin login) ─*─ WorkshopOwnership ─*─ Workshop   (governance — ADR-006)

Workshop ─*─ Customer (person | company; name, phone, email)
Workshop ─*─ Vehicle ── belongs_to Customer (required)
Vehicle  ─*─ Intake  ── triple-stamped: workshop_id + vehicle_id + customer_id; has_secure_token
Intake   ─*─ Job     ── belongs_to :intake only; reaches vehicle/customer through it
Intake   ─*─ Inspection ─*─ InspectionLine   (ADR-019 — see §The inspection below)
              fields are product-defined (code catalog), not owner-CRUD; keys on intake_id

Intake   ─*─ IntakeStatusTransition             (open→delivered / open→cancelled; NOT ack'able)
Intake   ─*─ IntakeBlocker ─*─ IntakeBlockerTransition (visit-level hold, e.g. Hold for payment;
              └ belongs_to Blocker                     NOT ack'able — no direction to pin)

Job      ─*─ JobStageTransition                 (stage events + ack)
Job      ─*─ JobTechnician                      (crew membership NOW — deleted on remove)
              └ belongs_to WorkshopEmployment   (the stint, not the login — see Resolved)
Job      ─*─ JobTechnicianTransition            (joined/left history — self-contained:
              carries job_id + workshop_employment_id directly; no FK to membership)
Job      ─*─ JobBlocker ─*─ JobBlockerTransition (blocker items + events — Sprint 3)
              └ belongs_to Blocker
Workshop ─*─ Blocker                            (workshop's blocker catalog — shared by both levels)
```
*(2026-07-17, Session 21: edges renamed `Employment`→`WorkshopEmployment`,
`Ownership`→`WorkshopOwnership` — organisation-prefixed, mirroring v2's
`CompanyEmployment`/`CompanyOwnership`; crew tracker restructured to "Design B" —
membership + self-contained events, technician vocabulary; a stale `owner` in the role
list above was also dropped, removed by ADR-006 long before.)*

- **User** — global, thin Devise login. No role, no org. Roles live on **Employment** ([[Architecture laws]] #1).
- **Workshop** — the tenant. Every tenant row carries `workshop_id`, queried via `Current.workshop` ([[Architecture laws]] #2).
- **WorkshopEmployment** — User↔Workshop edge + role + `ended_at` (renamed from `Employment`
  2026-07-17; `WorkshopOwnership` likewise from `Ownership`). See [[ADR-004 Multi-tenant foundation]].
- **Customer** — tenant-scoped owner *record* (not a login). `kind: person | company`; holds `name, phone, email` directly.
  **Phone is required** *(builder ruling 2026-07-15: no customer without a phone — it's the
  person-lookup key ([[Intake flow]]) and the notification channel; NOT NULL + validation,
  `0e4204d`)*; contact keys canonical at storage, blank → nil never `""`.
- **Vehicle** — tenant-scoped; `belongs_to :customer` (required). **`registration_number`**
  (renamed from "plate" 2026-07-15 — verbose JPJ term), canonicalized (ALL whitespace
  collapsed + upcased); `unique(workshop_id, registration_number)`. VIN = optional identity.
- **Intake** — tenant-scoped, `belongs_to :vehicle` **and `belongs_to :customer`** (stamped at
  intake — see Resolved below). One car's visit; owns one or more Jobs ([[Intake]]).
- **Job** — tenant-scoped, `belongs_to :intake` only; reaches vehicle/customer through it. One
  repair on a visit ([[Job]]). Per-repair, not per-visit — a visit can own several.
- **Inspection** — a fixed, product-defined routine; several per Intake, unique per
  `inspection_type`. `Inspection` (header + nullable `job_id`) + `InspectionLine` (one per question,
  carrying the question it asked), decided by
  [[ADR-019 Inspection lines carry their own question]] (below).
- **Trackers** *(restructured 2026-07-16; crew re-restructured to Design B 2026-07-17)*:
  `JobTechnician` (present-tense membership, deleted on remove) + `JobTechnicianTransition`
  (self-contained joined/left history); `JobBlocker` (item, written once) +
  `JobBlockerTransition` (Sprint 3); stage events ride `Job` itself via `JobStageTransition`.
  Ack columns live on **event rows only**, never membership/items ([[Event log]],
  [[ADR-005 Acknowledged handoffs in V1]]).
- **Blocker** — the workshop's catalog of blocker types, each with `raised_by_role`/`cleared_by_role` (seed "Hold For Payment"); all state lives in `JobBlockerTransition` ([[Blocker]]).

## The inspection — a fixed, product-defined routine

> [!warning] This section was rewritten 2026-12-11 — [[ADR-019 Inspection lines carry their own question]]
> Everything below used to describe `Jobsheet` + `JobsheetAnswer` with a frozen `item_keys` array,
> two value columns, and an `item_key` pointing at a code catalog. **None of that exists.** The
> reasoning trail is preserved in [[ADR-015 Jobsheet answers are rows against a frozen question set]]
> and its three 2026-12-11 footnotes; this section describes what ships.

**A jobsheet is now the printed summary of a whole visit** — plate, owner, complaint, repairs and
every inspection done. A reader over records that already exist, **not a table**. Deferred, not
built; the name is reserved for it.

**An inspection is one routine performed on one visit.** The questions are set by the product and
versioned in code — an owner never adds, edits or removes one
([[ADR-014 Jobsheet is a fixed product-defined inspection]], unchanged).

```
Intake ─*─ Inspection ─*─ InspectionLine
         (unique per inspection_type)
```

`Intake has_many :inspections`, **unique on `(intake_id, inspection_type)`** — a car can carry its
arrival routine and an ordered check side by side, but not the same routine twice. This widens
[[ADR-012 Intake-Job two-level aggregate]]'s per-visit anchor from one to many; the anchor itself is
unchanged.

**`job_id` is nullable, and the distinction it draws is real.** Empty means a *condition record* —
the arrival routine, which happened because the car showed up and which nobody ordered. Set means
*ordered work*: a PUSPAKOM pre-check or a dealer's PDI, where somebody asked and will be billed.
A validation requires the job to be on the same visit, which also makes a cross-tenant job
impossible.

**Checklists are code.** `CarRoutine` / `LorryRoutine` each supply a `title` and a list of lines.
`Inspection::TYPES` is one frozen hash doing two jobs — the allowed names *and* the lookup — so a
routine name can no longer pass validation and then fail to resolve. Adding PDI or PUSPAKOM is one
file plus one hash entry, no migration. The two files are deliberate copies: they diverge as
lorry-specific checks arrive, and one shared list would let a car edit change what a lorry is asked.

**`InspectionLine` carries the question it asked.** All of them are written at creation, in one
insert, unanswered — `position`, `section`, `label`, `required` copied from the checklist, then
`value`, `note`, `inspected_by_id` for the answer. **Nothing reads a checklist again afterwards.**
That is what lets a checklist be edited freely: an edit reaches only inspections created after it,
dropping a question needs no retirement flag, and the `item_key`-points-at-code handshake that
forced ADR-015's "keys are permanent" obligation simply does not exist.

**One scale answers every question: `ok`, `attention`, `na`** — enforced by a database CHECK, which
was impossible while the vocabulary lived in a Ruby file. A reading off a gauge (tread depth,
pressure, voltage) goes in the **note**, which is why units sit in the label (`"Front-left tread
depth (mm)"`). Every extra way to answer is another way for two technicians to record the same car
differently. Not applicable is one of the answers rather than a flag beside them, so a skip sitting
next to a value cannot be expressed.

**Position is a line's identity** within its inspection — unique on `(inspection_id, position)`.
Lines are never created or removed after birth, so it never shifts, and nothing else about a
question is stable enough to key on.

**No door, no state machine.** Unlike Job/Intake, nothing about filling has an illegal move to veto
— any staff member may write any line, concurrently (an advisor checking the exterior with the
customer while a technician is in the engine bay is the normal case). The controller is gated on
`require_workshop` alone, with no role test. **A line is only ever updated**, never created or
deleted from a screen. `inspected_by` (not `created_by`, a deliberate exception — see ADR-015)
is stamped on every write and cleared when a line goes back to empty, so the name beside a finding
is whoever stands behind it now.

**Sections are display grouping.** A section's natural owner — an advisor does the exterior at
drop-off, a technician does tyre wear later — is real, but it is affinity, not ownership: anyone
must be able to pick up an inspection someone else started. Section progress **derives** from the
lines, which is how that split works with nothing signed off. If a section's role ever becomes a
*permission*, that reverses the no-door basis and needs its own decision.

**Completion is derived, never stored** — a required line with no value is outstanding. No flag, no
progress column.

**What's settled:**
- The question *set* changes only by a product release, never by a workshop.
- Catalog keys are no longer load-bearing — a line does not point at one. (ADR-015's standing
  "retire, never rename" obligation is retired with the mechanism that needed it.)
- S5.4 (owner field-admin UI) is dropped — there is nothing left to administer.
- **The complaint is not an inspection question.** It is free-form text on the **Intake**
  (`7415af7`), as ADR-015 originally ruled. Only the fixed routine lives on the inspection.
- **Numeric trending is given up.** ADR-015 called the measurement requirement "the tell" that drove
  its storage choice; readings now live in free text and cannot be sorted or charted. Priced and
  accepted — see ADR-019 §Consequences for the trigger to revisit.

**The freeze rule:** an inspection becomes read-only once its Intake reaches a terminal state
(`delivered`/`cancelled`) — [[Architecture laws]] #8 (*a Done job is immutable*) at this aggregate.
`ready?` was considered as the cutoff and rejected: a ready intake is still `open` and a technician
may still correct a finding before the car leaves.


## A Job's two responsibility sides
- **Internal** — which staff/role acts. Resolved by WorkshopEmployment role; all changes via a
  door, per level ([[M1-F1 Status flow and transitions]], [[ADR-013 The door decomposed]]).
- **External** — who we notify. v1: the Customer's own `phone`/`email` + the **intake's** token
  link (moved from Job — [[ADR-012 Intake-Job two-level aggregate]]).

## Resolved
- **Vehicle key:** registration = lookup key; VIN = optional identity. `make/model/year/origin` loose → seed v2 `VehicleModel`.
- **Job stamps its customer** *(2026-07-14, builder — raise again at S2 Phase 1 kickoff,
  alongside R5)*. **⚠ 2026-08-14, [[ADR-012 Intake-Job two-level aggregate]]: the stamp moved
  up a level — `intakes.customer_id`, not `jobs.customer_id`. The reasoning below is unchanged,
  read "the intake" wherever it says "the job" — a visit is stamped once at intake; a job
  reaches its customer through its intake, never directly.** Vehicles change owners: if a job's customer is only reachable through
  `job.vehicle.customer`, selling the car retroactively rewrites who every past job was for —
  history derived through a **mutable pointer** violates the same append-only principle behind
  [[Architecture laws]] #8 (frozen answers) and ADR-009's leaning. So `jobs.customer_id` is written
  **once at registration** (fact at the moment it was true): `job.customer` = who brought the
  car in and pays (immutable history); `vehicle.customer` = who owns it *now* (mutable
  present). They legitimately diverge after a sale — that divergence is the correct answer.
  One creation-time validation: the stamped customer must equal the vehicle's customer at
  registration (divergence may only arise later, by reassignment — never at birth).
  *(2026-07-15: the match **validation** is deferred — too rigid without a recovery path;
  legitimate payer≠file cases exist. The stamp + default-copy stand; see [[Deferred decisions]].)* Also pins
  the job's notification target ("External" side) against mid-job reassignment. A
  `VehicleOwnership` period-edge table was considered and rejected for v1 (over-engineering).
- **Who tracker rows point at — the actor/holder split** *(2026-07-16, builder ruling,
  Session 19; app commit `6799438`)*. **Pinned as the general law (2026-07-17): holdings
  point at the stint, actions point at the person.** Two different questions, two different
  FK targets:
  - **Crew rows point at `WorkshopEmployment`** (`workshop_employment_id`, not `user_id`) —
    both the membership and its history events, post-Design-B. A crew membership is a
    *responsibility held by a stint* — "Ah Boy-as-technician-here",
    not "login #42". No owner gap: every legal assignee holds an active technician
    employment by the door's own guard. Payoff is direct stint attribution —
    `workshop_employment.jobs` answers "what did he do while employed here" (current work
    via membership; full per-stint history via the events); a re-employed technician's
    two stints each own their work; an event pointing at an ended employment reads
    truthfully as history.
  - **Actor/audit columns stay `User`** (`created_by`/`acknowledged_by` on all event
    tables). Actions are taken by *people*, and owners act through the door constantly but
    hold no Employment (ADR-006) — an employment FK there is unrecordable for them. The
    considered fixes were all rejected: polymorphic actor (loses FK integrity), auto-created
    owner employments (fictional records — would reintroduce the `owner` role as data and
    quietly rewrite the Employment-OR-Ownership access rule). Role-at-action-time stays
    derivable: `(user_id, workshop_id, created_at)` finds the exact employment — **because
    employments are append-only**, the invariant this ruling makes load-bearing (below).
- **Employments are append-only** *(pinned 2026-07-16, now load-bearing)*: terminate =
  `end!` (sets `ended_at`), role change = end + new row, **delete = never** once referenced
  — crew rows FK to employments *(post-Design-B: membership AND every history event —
  the history FK makes this pin harder, not softer)*, so deletion would orphan job history.
  Enforced twice: `dependent: :restrict_with_error` + the DB FKs. If in-place role edits
  ever appear, the audit story above collapses — don't.

> [!note] Superseded 2026-07-21 by [[ADR-010 WorkshopStaff supersedes the edge split]]
> The actor/holder split's **"holdings → stint" half stands**; its **"actions → person
> (`User`)" half is reversed** — actions point at the tenant-local person too. Both halves
> now target one record: **`WorkshopStaff`** (`WorkshopEmployment` + `WorkshopOwnership`
> collapsed into it; roles moved to append-only `WorkshopStaffRole` rows). `created_by` /
> `acknowledged_by` and the crew holding (`job_technicians.workshop_staff_id`) are all
> `WorkshopStaff`, each with a composite FK `(actor_id, workshop_id) → workshop_staff`.
> **Why the 2026-07-16 rejection above no longer holds:** "actions stay `User`" existed *only*
> because owners held no `Employment`, so an employment FK was unrecordable for them — that was
> the polymorphic-actor trap. Collapsing the two edges removes it: an owner is a `WorkshopStaff`
> like anyone (an `owner` boolean, no role), so the actor is a single non-polymorphic FK that
> the DB can tenant-check. Role-at-action-time no longer needs the `(user_id, workshop_id,
> created_at)` derivation — the stamped `WorkshopStaffRole` is immutable per row and carries it
> directly. The append-only invariant migrates from employments to `WorkshopStaffRole`. See
> ADR-010 for the full shape and accepted trade-offs (no ownership history in v1).

## v2 — additive, do not build
> **Feature vision + relational design for the dashboards these seeds enable:**
> [[V2 - Customer and company dashboards]] (designed 2026-07-18, Session 23).

- **Company + CompanyEmployment** (roles: owner / fleet_manager / driver); Company claims company-kind Customers via `customers.company_id`.
  *(2026-07-13, builder: Company also gets its own **governance edge** (`CompanyOwnership`-style),
  mirroring Workshop's Ownership — both are instances of one reusable pattern: organisation ─
  membership edges ─ people, governance on top. Same **pattern**, never the same **table**:
  Workshop is the tenant and the RLS boundary; Company is a *customer* whose vehicles cross
  workshop boundaries. Merging them into one "organisation" entity would tangle tenancy at the
  root. ⚠ Open for the v2 design pass: how RLS serves Company reads **across** tenanted
  workshops — see worklog Session 14.)*
- **Owner logins:** `customers.user_id` (nullable = unclaimed); check constraint — `user_id` and `company_id` never both set.
- **Fleet** (grouping inside Company) — replaces the old v1 "Group" idea.
- **Household / shared claims** *(2026-07-15, from the intake discussion)*: let two Users
  see each other's claimed customer records ("Lim and his wife see each other's vehicles").
  Same claim machinery as Company — a small membership edge over customer records — so it
  rides the identical v2 rails (person → claim → frozen stamp), zero v1 cost. Motivating
  case: a household's history legitimately split across two file cards; perfect intake can't
  (and shouldn't) always prevent it — filing under "who deals with us" is correct routing.
- **Global vehicle identity** (plate/VIN) → cross-shop history, owner-side read only.

## Related
- [[Job]] · [[Intake]] · [[Job visibility]] · [[Intake flow]] · [[Overview]] ·
  [[ADR-004 Multi-tenant foundation]] · [[Architecture laws]] · [[ADR-003 Digitized jobsheet in V1]] ·
  [[ADR-012 Intake-Job two-level aggregate]] · [[ADR-013 The door decomposed]] ·
  [[ADR-014 Jobsheet is a fixed product-defined inspection]] ·
  [[ADR-015 Jobsheet answers are rows against a frozen question set]] ·
  [[Inspection jobsheet — design brief]]
