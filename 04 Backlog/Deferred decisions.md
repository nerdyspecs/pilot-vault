---
type: reference
updated: 2026-12-11 (multiple inspection types CLOSED — ADR-019 ships several per visit; readings-as-numbers added, given up with a trigger; photos re-anchored to InspectionLine; the answer-edit log now has a mechanism) · prior: 2026-12-03 (added: multi-UOM on a part deferred — SQL stores UOM as a child table with per-unit prices; Knot keeps one base unit for now) · prior: 2026-12-02 (added: should Part carry brand/vehicle/variant fitment to constrain search — deferred, must map to how SQL Account stores it) · prior: 2026-11-28 (per-visit acknowledgement view moved here from the sprint plan, pending a design pass) · prior: 2026-11-28 (connor/ui's two surviving test files reviewed and declined, with revisit triggers; the branch deleted) · prior: 2026-11-26 (crew `lead` flag LANDED — multi-technician crews shipped, the entry closed out; prior: 2026-11-22 (added workshop_id auto-default refactor — a before_validation on tenant models defaulting workshop_id from the association, to drop the explicit workshop_id: at every create!; DRY, not auth); prior: 2026-11-16 (back button should name its destination — UI polish); prior: 2026-11-14 (Ransack considered + declined for the check-in plate lookup; revisit with the faceted register); prior: 2026-11-13 (added "one mechanism for tenant DB access — RLS vs for_current_workshop"); prior: 2026-11-11 (added "revisit all search queries" — the Vehicles register reuses `Vehicle.search` as-is; prior: 2026-08-31 Session 39 — renamed from *Deferred design*; prior: Session 36 — job↔vehicle customer-match: the recorded two-branch confirm re-scoped as a sub-screen of a three-choice mismatch surface (§1b has four forks), and deferred past intake's first cut; prior: Session 35 — linked the recovered V2 dashboards note; prior: Session 34 — jobsheet per-answer-snapshot re-examined and re-rejected on new grounds; four new jobsheet items added — ADR-015; prior: jobsheet per-answer-snapshot item marked moot — ADR-014; prior: 2026-08-14 B2 amended — request/reply addressing rule, derive-vs-store split))
---
# Deferred decisions

> Renamed from *Deferred design* on 2026-08-31 (Session 39): the entries are parked
> **solution/schema decisions**, not visual design — the old name collided with the UI notes.
> Content unchanged.

Consciously parked — **revisit later**, not dropped. Each is additive (won't require rewriting v1).

- ~~**Jobsheet per-answer snapshot (level-3)** — freeze `label`/`kind` onto each
  `JobSheetFieldValue` at fill time, so even a field *rename* can't change how an old sheet
  reads.~~ **Moot, 2026-08-19** — [[ADR-014 Jobsheet is a fixed product-defined inspection]]
  drops the EAV model this depended on (there is no owner-editable `label`/`kind` to snapshot
  against once fields are fixed and code-defined; a product release can't retroactively change
  what an old answer meant). Not carried into [[Inspection jobsheet — design brief]].
  **Re-examined and re-rejected on new grounds, Session 34** — the idea resurfaced independently
  once the concrete answer-row shape existed (freeze `label`/`section`/`unit` onto each
  `JobsheetAnswer`). Rejected again: a usable printed line needs label *and* section *and*
  position *and* unit, so one snapshot column grows to four or five, duplicated across ~39 rows ×
  every intake × every workshop, forever — the exact per-answer-snapshot cost ADR-014 already
  priced. [[ADR-015 Jobsheet answers are rows against a frozen question set]] gets the same
  fidelity for one array column (`item_keys`, frozen per jobsheet) plus an append-only catalog —
  git already preserves label history for free.
- **Inspection photos** *(design-for, not built — [[ADR-015 Jobsheet answers are rows against a frozen question set]];
  the anchor is now `InspectionLine`, [[ADR-019 Inspection lines carry their own question]])* —
  Active Storage, `has_many_attached :photos` on the line, so a
  photo anchors to the specific finding ("rear bumper → attention") rather than the whole sheet or
  the whole visit. Deferred because attachments are their own topic; the model is shaped to not
  preclude it — the payoff (a per-item photo organizer, not a binder pile) only exists because
  answers are real rows to attach to. **Trigger:** when photo evidence at collection/delivery
  becomes a real ask — see [[Product gaps]] #7.
- **Inspection line edit activity log** — who changed which question, from what value to what, at
  when. *(2026-12-11: [[ADR-018 Activities are a shared polymorphic log]] now exists and is the
  obvious mechanism — this is wiring, not a design problem, the day it is wanted.)* Deferred: answers are mutable by design (a later inspector may correct an earlier one),
  and v1 doesn't yet need the trail. **Not free to defer indefinitely** — unlike most entries
  here, an unlogged edit is unrecoverable after the fact; there's no migration that reconstructs
  "what did this used to say." Decide before it's needed if a dispute/audit case makes "who
  changed the tread reading" matter.
- ~~**Multiple inspection types** (PDI, lorry, passenger-car variants) — mechanism built, content
  later.~~ **Closed 2026-12-11** — [[ADR-019 Inspection lines carry their own question]] makes a
  visit carry several inspections, unique per type, and a third routine is one file plus one entry
  in `Inspection::TYPES`. `car_routine` and `lorry_routine` ship. PUSPAKOM and PDI are *ordered*
  inspections (someone asked, someone is billed) and point at the job that ordered them; the
  arrival routine leaves `job_id` empty. Content is all that's outstanding, and that is authoring,
  not a decision.
- **Exterior damage diagram** — a base vehicle image, dot-annotated for cracks/nicks, with an
  optional photo per mark. Carried forward from [[Inspection jobsheet — design brief]] §5,
  untouched by ADR-015 — still its own design pass (a coordinate/annotation model plus
  attachments, not a per-item rating). **Trigger:** the storage/build work above lands and a
  concrete workshop asks for it.
- **Inspection readings as numbers** *(given up 2026-12-11,
  [[ADR-019 Inspection lines carry their own question]])* — tread depth, tyre pressure, battery
  voltage and pad thickness were a `measurement` decimal column; one scale (`ok`/`attention`/`na`)
  replaced it and a reading now goes in the line's free-text note, units in the label. **Not free
  to defer like the rest of this list** — re-adding the column is a cheap migration, but a reading
  nobody wrote down cannot be reconstructed, so every inspection filled before that day stays
  un-chartable. **Trigger:** a concrete ask to show a vehicle's wear across visits — predictive
  maintenance, or arguing a tyre claim.
- **`lock_version` (optimistic locking on Job)** — guards against silent lost-updates when two staff
  edit the same job's free-text at once. Deferred: audit trail covers stage; concurrent free-text
  edits are rare in a small trusted team. Add the column + a "stale, reload" handler if it bites.
- **Stage-change row lock in `JobActions` (2026-07-12)** — two people moving the same job's stage
  in the same second (e.g. SA cancels while tech marks Done) can both pass the allow-list check
  read on stale state. Deferred by the builder pre-Sprint-2: the append-only transition log makes
  the failure *loud* (two exits from the same stage, visible, reconstructable — never silent
  corruption), and most "concurrent editing" in real workflow is inserts into different tables,
  which can't collide. The fix is one line (`job.with_lock` around read-check-write) in the one
  door, so the cost of waiting doesn't compound. **Trigger to revisit:** a workshop reports a job
  that "changed twice at once", or the log shows two transitions out of the same stage.
  **⚠ WOKEN 2026-07-16 (Phase 3 rulings, builder):** superseded before it ever bit — the
  Phase 3 design session ruled every `JobActions` verb wraps its read-check-write in
  `job.with_lock`, from day one. The cost turned out to be one shared line in the door, so
  the original "wait until it hurts" trade lost its upside. No longer deferred; kept here
  as the record of the original reasoning.
- **Trapped last owner — the escape routes from account deletion (2026-07-14).** Since a
  workshop cannot exist without an Ownership (lifetime invariant, ADR-009), the **last owner
  of a workshop can never delete their account** while the workshop stands — that refusal is
  settled. What's parked is the *escape route*, a functional-design question: builder leaning
  = either **add another owner, then remove yourself** (needs an add-owner flow — none in v1)
  or **delete the workshop first, then the account** (needs workshop deletion — none in v1;
  and whether that's a real delete, soft delete, or disable is itself TBD). Pre-launch the
  trap has zero occupants; "contact support" bridges v1. Revisit when designing workshop
  lifecycle (close/transfer) — likely v2. See [[Risk ledger]] R1 / ADR-009.
- **PDPA / anonymization — the whole question (2026-07-14, builder ruling: after v1 is up).**
  Everything is additive (scrub columns, no schema change), so deferring costs nothing
  structurally. **Trigger: anonymization must exist before the first real workshop's data
  enters the system** — that's the moment Knot becomes a *processor* of someone else's
  customers, the heavier PDPA role. Two insights preserved so future-us doesn't re-derive:
  (1) **data user vs processor split** — for accounts (users/edges) Knot is the data user and
  requests land on us; for customers/vehicles/jobs the *workshop* is the data user and Knot
  processes on its behalf, so requests land on the workshop; (2) anonymization is therefore
  **two features**: Knot-side (scrub a User, keep the edge/history skeleton — the ADR-009
  path) and workshop-side (a crew-facing tool to scrub a Customer, keep the job history as
  business records — retention principle covers that). At trigger time also re-check the 2024
  PDPA amendments (breach notification, DPO, portability, processor liability) and add a
  privacy-notice line at signup. See [[ADR-009 Account deletion is refusal-first]].
- **Job↔vehicle customer-match validation (2026-07-15, builder: "a little too far — circle
  back").** Phase 1 planned a create-time rule: the job's stamped `customer_id` must equal
  `vehicle.customer_id` at registration (refuse "Lim's van billed to Speedy's file").
  Parked as **too rigid without a recovery path**: legitimate mismatches exist (borrowed car
  where the borrower pays, informal sale nobody filed, third party covering a repair), and a
  hard block at intake with the car on the lift is workflow poison. **The stamp itself
  stands** (gate 2, [[Data model]] §Resolved) — the door still *copies* the vehicle's
  customer by default; what's parked is only the law forbidding an explicit different
  choice. Circle back when the intake UI exists (Phase 4 / Sprint 5). **Recorded leaning
  (2026-07-15, designed with the builder): a two-branch SA-facing confirm, not a generic
  warning.** Happy path: registration number → vehicle → customer auto-fills (the door's
  default-copy), no warning ever. On mismatch: "vehicle filed under Lim, billing Tan" with
  two explicit choices — **[Just this visit]** (stamp only; file untouched — borrower/third-
  party payer) vs **[Vehicle changed hands]** (also `vehicle.update!(customer:)` in the same
  transaction — informal sale; future visits auto-fill right). Two buttons because the two
  stories need different writes; one generic "confirm" would leave stale files and train
  click-through. Mechanically: `register_job(customer: ...)` defaults to `vehicle.customer`;
  cue = ids differ. Schema untouched — Phase 1 already supports it. **2026-07-15: the full
  SA decision tree (both lookup keys, the script question, all real-world forks incl.
  first-visit dedup) is now documented in [[Intake flow]]** — that note is the intake spec
  this entry's circle-back builds from. **Consequences audited
  2026-07-15:** (1) payer-with-no-vehicle became possible → Customer must restrict deletion
  on **jobs directly**, not just vehicles (patched into Phase 1); (2) no ownership-change
  log (accepted — the frozen stamps form a de facto timeline); (3) v2 nuance: a borrowed-car
  job is visible to the payer, not the vehicle's owner — person-inward being consistent;
  note it in the v2 design pass. See [[Job visibility]].
  **⚠ 2026-07-17 (Session 23) — Sprint 2.5 lands the LOOKUP half, this confirm stays parked
  to Sprint 5.** The new Sprint 2.5 intake ([[Sprint plan]]) builds customer/vehicle *create*
  + plate-first lookup, but deliberately has **no "who's paying?" override**: the stamp
  defaults silently (`vehicle.customer` on a plate hit, the just-created customer on a miss),
  so `job.customer == vehicle.customer` at birth in both branches — a mismatch is
  **structurally unrepresentable** in 2.5, which is exactly what keeps this two-branch confirm
  cleanly deferred (nothing in 2.5 can produce the state it resolves). It circles back with
  the **plate-first override** at Sprint 5, alongside the phone-first dedup tree. Accepted 2.5
  gap in the meantime: **weaker dedup** (no phone-first dedup) — mitigated cheaply by
  plate-first screening + a name/phone-searchable customer index (S2.5.2), the full tree
  still S5.
  **⚠ 2026-08-25 (Session 36) — the recorded two-branch confirm is a SUB-screen, not the
  mismatch screen; and it is deferred past intake's first cut.** Two separate findings:
  **(1) The prose above covers two of four forks.** `[Just this visit]` / `[Vehicle changed
  hands]` answer only the *payer* question. [[Intake flow]] §1b has **four** forks, and a screen
  offering just these two silently drops **1b-i** ("bill my husband as usual" — file untouched,
  stamp stays the file-holder; creates exactly as the happy path, no confirm needed) and
  **1b-iv** ("that's my old number" — correct the card's phone, *never* a new card; the sneakiest
  dedup trap, since missing it splits one person into two cards). So the mismatch surface, when
  built, offers **three** choices — bill the file · correct the file's phone · bill the person at
  the counter — and **the recorded two-branch confirm is the tail of the third**, reached only
  after the payer's own phone has been looked up. Two buttons stays right *at that point*, for
  exactly the reason recorded above (the two stories need different writes). It simply is not the
  whole screen. **(2) Deferred past intake's first cut** (builder ruling 2026-08-25, plan of
  record in [[Design system]]): customers and vehicles now get ordinary CRUD screens *ahead*
  of the visit, so the intake front door ships [[Intake flow]] **§1a plus §1c only** and the whole
  §1b tree — with the §2a/§2b dedup forks — waits. Code consequence: `IntakesController#create`
  stays narrow, widening by `complaint:` only and **not** by `customer:`, even though
  `CreateIntake` already accepts `customer:` and `inspection_type:`. The circle-back trigger is no
  longer "when the intake UI exists" (it will exist without this) — it is **when §1b lands**.
  Also recorded there, so it is not re-derived: the §1 silent-compare rule means the phone
  comparison is **server-side on submit** — no client-side compare, no hidden field, no `data-`
  attribute — while the file-holder's *name* may be shown (builder ruling, same date).
- **Crew: helpers + the `lead` flag (2026-07-16, builder ruling).** v1 crews are a single
  responsible mechanic; S2.6 ships `job_mechanics` **without** any lead/primary flag — all
  v1 technicians on a job are treated the same. When helpers arrive, the flag lands as
  **`lead`** (boolean, `default: true` — which honestly backfills v1 engagements, since every
  v1 mechanic *was* the lead). Named `lead`, not `primary`: PRIMARY is a reserved SQL keyword
  (quoting tax on the raw-psql audit sweeps run every session) and reads ambiguously next to
  "primary key". **Naming settled now so it isn't re-litigated.** See
  [[M1-F1 Status flow and transitions]] Settled 2026-07-16. *(2026-07-17, Design B: when it
  lands, the `lead` flag lives on **membership rows** (`job_technicians`) — current stints
  only; past stints are event pairs and carry no flag. `default: true` still honestly
  backfills — every membership row that exists at flag-time is a v1 single-technician crew's
  lead. Table renamed from `job_mechanics` in the same restructure.)*
  *(✅ **LANDED 2026-11-26** — `27fcaf7` added the `lead` column to `job_technicians`, `0d1d213`
  taught the door multi-member crews, lead changes and removal-to-`unassigned`. Design B held: the
  flag sits on membership rows, not on the event pairs. One divergence from the plan above —
  `default: true` was **not** needed as a backfill device, since the column arrived with no
  production data; a partial unique index enforces one lead per job instead. The companion
  "free-standing remove is a v2/helpers motion" line below is also overtaken: removal shipped in
  v1. See [[M1-F1 Status flow and transitions]] for the reversed removal rule.)*
- **Crew self-join / self-leave (2026-07-16).** The event shape supports it (`joined`/`left`
  events don't care who `created_by` is — the receiver derivation already handles "the party
  who didn't act"), but v1 capability is counter-only: one `ensure_counter!` guard in the
  door (SA + manager/owner). Waking self-service crew motion **supersedes M1-F1's permission
  matrix** — dated note there when it lands. Free-standing "remove" as a motion is
  conceptually for helpers (v2); v1's single-mechanic crews make the reassignment swap the
  only in-progress crew change (the responsibility rule, M1-F1). *(2026-07-16 later that
  day: the swap itself was then dropped for v1 — see the `swap_mechanic!` entry below;
  v1 has **no** in-progress crew motion at all.)*
- **`swap_mechanic!` — mid-job crew handover (2026-07-16, Phase 3 rulings, builder).**
  Dropped from v1 entirely (amends Session 17's wording that made the swap "the only
  in-progress crew motion" — v1 now has none). Consequence accepted: once a job has started
  work, its crew is fixed — a sick tech shows on the board, truthfully, as the responsible
  party until the job reaches done/cancelled. **The escape hatch that makes this safe:** the
  manager/owner exemption in the crew gate means a manager can still drive a stuck job to
  `done` themselves — the workshop is never trapped, the job just keeps naming the sick tech
  as responsible. **Trigger to revisit:** the first real mid-job handover need from the
  floor. When it lands it's one door verb (old member's `left` + row deleted, new member +
  `joined`, one transaction — Design B shape, 2026-07-17; crew verbs now named
  `assign_technician!`/`remove_technician!`) — purely additive. See
  [[M1-F1 Status flow and transitions]] Settled 2026-07-16 (Phase 3).
- **Token page × RLS — how the note reaches Postgres (2026-07-14).** The Sprint 7 status page
  is unauthenticated: no `app.user_id`, no `app.workshop_id` — under fail-closed RLS the page
  can't even look up the job by token (zero rows). Needs its own read key at build time: either
  a token-keyed `FOR SELECT` policy (`USING (token = current_setting('app.job_token', true))`,
  set before the lookup) or a `SECURITY DEFINER` lookup function. Purely additive — `token`
  is stamped at birth (S2.3). Decide at Sprint 7 kickoff. See [[Job visibility]].
- **CanCanCan — gem for permission checks (2026-07-16, builder: park, might need it).**
  Rejected for the door itself (Session 19): `JobActions` permissions are
  verb+stage+crew-membership *business rules* — an Ability class would split ONE DOOR
  across two files, and the M1-F1 matrix already compiles to three guards on eight verbs,
  readable in one screen. Where it *could* earn its keep later: **controller/view-level
  checks** — "which buttons does this user see" (S2.11+), authorizing RESTful resources
  outside the door (crew admin, blocker catalog, jobsheet fields), or v2's truly dynamic
  per-workshop permissions (the Blocker catalog's `raised_by_role`/`cleared_by_role` is
  already the data-driven case). Rails-built-in rule applies at revisit: show first why
  plain guard methods + shared predicates aren't enough. **Trigger:** permission checks
  spreading across controllers/views faster than the guard-method pattern keeps tidy —
  likely visible at S2.11 or Sprint 6's role-shaped screens. Adds a dependency — builder
  decides at trigger time.
- **JSON responses for door mutations (2026-07-17, builder ruling at S2.11: HTML first).**
  [[ADR-001 Core stack]] commits to "every mutation available as JSON", but S2.11's
  controllers ship HTML-only — `rescue_from ActionRefused` *(2026-08-14: was
  `JobActions::Refused`, [[ADR-013 The door decomposed]])* renders flash, success
  redirects. Consciously deferred, not dropped: no non-browser consumer exists yet, and all
  business logic lives in the doors, so adding JSON later is ~2 lines per action
  (`respond_to` + a status payload) with zero logic movement. **Trigger to revisit:** the
  first non-browser consumer — a mobile app or a React front-end.
- **Dark mode = steel-blue chrome (2026-07-05).** v1 ships light mode only (high-contrast, per
  device-posture decision). When dark mode comes, the dark theme's surfaces derive from the brand
  steel blue (~`#22456B` family) — chosen because the navy app-bar sample read as "dark mode" and
  was liked exactly for that. Keep status colors (gray/blue/red/amber/green) identical in both modes.
- **`workshop_id` auto-default on tenant models (2026-11-22).** A `before_validation` on tenant
  models that defaults `workshop_id` from the parent association would let the doors and authoring
  code drop the explicit `workshop_id:` at every `create!` (the `JobActions` transitions,
  `job_blockers`, and friends). **DRY, not auth** — authentication stays at the controller and the
  actor (`created_by` / `acting_staff`) stays an explicit parameter, so the doors remain testable and
  usable from non-request callers (`CreateJob`, seeds, console). RLS already guarantees the row lands
  in the right tenant, so this is pure boilerplate reduction, not a safety change. **Trigger:**
  revisit once the current job / multi-technician flow is complete. See [[ADR-013 The door decomposed]].

## 2026-07-24
- **Staff off-boarding — one sign-off path + does `workshop_staff` need its own `ended_at`?** Decide whether to add a single `WorkshopStaff#retire!`-style helper that ends **all** of a person's active roles atomically, so the only way to sign someone off is the one door (today roles are ended one at a time via `WorkshopStaffRolesController#destroy`, so a multi-role staffer can be left half-off-boarded — the "left the company but a role still active" contradiction). Second half of the decision: whether a **company-level `ended_at` on `workshop_staff`** is ever warranted, or whether employment periods stay wholly on the append-only role rows (leaning **no for v1** — access = holding an active role, so "here but roleless" isn't a real state; a single `ended_at` can't survive a rehire; multiple staff rows would revert [[ADR-010 WorkshopStaff supersedes the edge split]] into two nested period tables. Revisit only for owner-lifecycle or v2 tenure/rehire-eligibility). **The sign-off is a tenant-policed write — it MUST set RLS context** (`SET app.workshop_id` inside its transaction, same pattern as `Workshop.create_with_owner!` / `Invitation#accept!`/`#decline!`/`#release!`), or the role-ending updates are denied by `tenant_isolation`.

- **Directed blocker notes (B2)** *(deferred out of Sprint 4; was S4.8)*. Decide whether a `noted`
  (or `raised`) blocker event can carry a **stored `receiver_id` pinned to a specific person** — a
  parts advisor's "arrived, please verify" showing as *"waiting on"* that technician on the board —
  rather than pinning nobody as B1/Sprint-4 shipped. The hard part, and why it keeps sliding: **the
  receiver can flip mid-thread**, so it isn't one fixed role per item. Purely additive whenever it
  lands — the `receiver_id` column already exists; `raise`/`note` just start stamping it, old rows
  reading as neutral, **no rework**. **Trigger:** the base acknowledgement loop (ADR-011) meets a
  real workshop and the note chain is observed actually needing direction — deliberately not before,
  so a second traffic generator isn't added on a guess. See [[Blocker]] B1/B2 split.

  > [!note] Two advances from 2026-08-14 (Sprint 4.5 wrap session)
  > **1. A rule that reframes "flips mid-thread" as expected, not a blocker.** *Address a
  > **request** by capability, a reply by identity.* Raising/noting outbound ("waiting for
  > parts") wants *someone who can act* — a role. Resolving/replying wants the specific person
  > who's been waiting — an identity. That's the pattern the five shipped pins already follow
  > (assign/remove = the person **is** the subject; `send_back!` = the responsibility rule;
  > `mark_done!` = context continuity, the registering SA holds the customer's story;
  > `resolve_blocker!` = reply-to-requester). B2's stalling point — "the receiver can flip" — is
  > this rule working correctly, not a design flaw: a request is role-addressed, its reply is
  > person-addressed, by design.
  > **2. `raise`/`note` may need no schema change at all.** The catalog already stores
  > `cleared_by_role` on `Blocker` — so *"who should act on this active blocker right now"* is
  > already derivable, a board **query**, not a stored column. But that collides with ADR-011's
  > whole point (a stored receiver survives a later catalog edit; a derived one doesn't) — so
  > the two questions must stay separate: **"who should act now"** (present tense, over *active*
  > work) is safe to derive from current config; **"who was this addressed to"** (history) must
  > still be stored, exactly as ADR-011 already established for every other pin. Still messy:
  > a `note` from a manager/owner override has no clear "other side" to address. Doesn't change
  > the Trigger above — still waiting on a real workshop, not decided today.
- **A universal "Got it" button** *(parked 2026-07-28, ADR-011 reshape)*. A single explicit receipt
  on a board item, letting someone signal *"seen, not yet actionable"* — a state the two-column
  schema deliberately can't represent (it measures "has acted", stored as `acknowledged_at`).
  Deferred as not-important-now; would need a third state (seen ≠ acted). **Trigger:** a real
  workshop wanting to distinguish "I saw it" from "I did it".
- **Multi-technician crew vs a single receiver** *(chipped 2026-07-24, [[ADR-011 Acknowledgement as stored visibility]])*. Decide how the receiver stamping survives a crew of two: `assign_technician!` / `send_back!` / `mark_done!` each pin **one** `receiver_id`, which currently rests on `assign_technician!` refusing a job that already has crew (`app/services/job_actions.rb:44`). Two shapes on the table: **per-member receipts** (each crew member gets their own `joined` row and receiver; any/all confirm — decide which) or ride the **already-deferred `lead` flag** (the lead is the receiver, helpers aren't). Naming for the flag is already settled (`lead`, not `primary`) in the crew-helpers entry above. **Trigger:** the first real two-technician job.
- **Workshop opening hours** *(chipped 2026-07-24, [[ADR-011 Acknowledgement as stored visibility]])*. Decide whether ageing should pause outside business hours. The Sprint-6 waiting-pin colour (S6.7) will colour on raw elapsed time, so a handoff made at 6pm goes amber by 9am next morning purely from the shop being shut — a known accepted wart, not a bug. Fixing it needs opening hours per workshop, which is outside [[ADR-002 V1 scope]] and would also feed Sprint 6's aging highlight (Product-gap #2) and any future ETA maths. **Trigger:** a real workshop complaining that overnight jobs look late.

## 2026-08-03
- **✅ PROMOTED 2026-08-03 → [[ADR-012 Intake-Job two-level aggregate]]** (sequenced as **Sprint 4.5**,
  before S6). All four open sub-decisions settled with the builder: (1) all-cancelled car → derives
  `cancelled` (no deliver path); (2) cancel-cascade cancels remaining *open* jobs, outcome derives,
  confirm names both sides; (3) `mark_done!` keeps the registering SA as receiver (stored at write
  time), and intake `deliver!` sweeps its jobs to close the done-notices; (4) HFP → a **non-acknowledgeable**
  intake blocker (no direction = no ack pair), `blocks` is the single discriminator. Vocabulary locked:
  **intake = the visit, job = a repair.** The original chip is kept below for the reasoning trail.
- **Intake/Job aggregate morph — split the single `Job` into `Intake` (the visit) + `Job` (one repair)** *(chipped from the routing/screen-map session)*. Decide whether to break today's overloaded `Job` (car + visit + one repair + one stage + one technician) into a two-level aggregate: **Intake** = one car's visit (Customer → Vehicle → **Intake** → Job), **Job** = one repair carrying its own stage machine, its own `job_technicians`, and its own blockers. Motivation: a car realistically comes in for several services worked by several technicians in parallel, which the one-job-per-visit model can't represent. **Needs its own ADR and a real design pass (weight of the tenant collapse), and Sprint-plan edits to sequence it BEFORE the board/dashboard build** — no production data means this is the cheapest the migration will ever be, and the S6 screens would otherwise be built on the wrong aggregate. Working model already reasoned with the builder (not yet locked): stages split — old `registered` splits into intake `open` + job `unassigned`; `assigned`/`in_progress`/`done`/`send_back` stay on Job; `delivered` is the one stored intake fact; intake **status is derived** from its jobs (ready = all terminal w/ ≥1 done; cancelled = all cancelled), never stored (Design law #3). Deliver requires every job terminal (done|cancelled); "defer" = cancel-now + rebook as new job/new intake (laws #6/#8). Cancel-the-car = cancel all *remaining open* jobs (done work survives), terminal then derives itself. Every backward move lives on Job; Intake only steps forward to a boundary. **Open sub-decisions:** (1) all-jobs-cancelled car that leaves — delivered or cancelled? (builder lean: cancelled); (2) cancel cascade confirm UX; (3) the ADR-011 handoffs (register/assign/ready/deliver) now span two levels — receiver still **stored at write time, never derived** even though status is derived; (4) blocker `blocks` guard now spans two models (work-blockers veto job `done`, HFP vetoes intake `delivered`). **Alternative to rule out first:** if shops actually run one tech + a task checklist, the Sprint-5 jobsheet already covers multi-item-per-visit for less — the split only earns its keep if repairs need independent technicians AND independent blockers. Vocabulary to lock before any code: "intake" = the car's visit, "job" = a repair (avoid a repeat of the JobActions/JobService confusion). See [[M1-F1 Status flow and transitions]] · [[Job]] · [[ADR-011 Acknowledgement as stored visibility]] · [[Sprint plan]].

- **Customer soft delete** *(2026-11-11)* — customers should be soft-deleted, not hard-deleted.
  No `destroy` action exists yet; when built, add a `discarded_at` timestamp (or similar) rather
  than removing the row. A customer with vehicle and visit history must not vanish from the
  database. Scope default queries to exclude discarded records; keep them accessible for
  historical lookups. Decision: which gem/pattern (Discard, paranoia, or hand-rolled
  `default_scope`) — revisit when implementing.

- **Revisit all search queries** *(2026-11-11)* — review the `search` scopes across the app as
  **one set**, not model by model. Today `Customer.search` matches name + canonicalized phone, and
  `Vehicle.search` reaches through a `customers` join to match plate / VIN / owner name / exact
  phone. Questions to settle together: (1) **consistency** — substring `ILIKE` vs exact match,
  which fields each surfaces, and the phone canonicalization that is duplicated between a model's
  `before_validation` and its `search` scope (the extract-before-a-third-caller note under the
  superseded S5.8); (2) **behaviour at scale** — leading-wildcard `ILIKE` can't use a btree index;
  decide if/when that matters and whether a trigram/`pg_trgm` index earns its keep (a dependency —
  builder decides); (3) **fit to purpose** — the Vehicles register (`vehicles#index`) reuses
  `Vehicle.search` unchanged, including the reach-through to the customer; confirm that is right for
  an admin database view, or whether that screen wants its own narrower match. **Trigger:** before
  search becomes load-bearing on a report-heavy screen, or when a third caller needs the shared
  phone canonicalization.
  **⚠ 2026-11-14 — Ransack considered and declined for the check-in plate lookup; revisit with the
  register.** The check-in quick-find (`vehicles#registration_number_search`) ships as a plain
  plate-only scope (`registration_number ILIKE`, canonicalized), **not** Ransack. Reasoning:
  Ransack's value is param-driven *multi-field / multi-operator / sortable* search — a single `cont`
  predicate doesn't need it, and it can't canonicalize the plate (you'd still hand-roll the
  space-strip/upcase before handing the term to `_cont`), so this endpoint gets no cleaner while
  gaining a dependency + `ransackable_attributes` config. Where it *could* earn its keep is the
  **faceted register** (`vehicles#index` — brand/type facets + column sorting, once those columns
  exist), which is exactly the "does the register want its own matcher" question in (3) above.
  Decide **Ransack vs hand-rolled scopes vs pg_trgm as one call** when the faceted register is
  built — not before. Builder decides the dependency at trigger time.

- **One mechanism for tenant DB access — RLS alone vs RLS + `for_current_workshop`** *(2026-11-13,
  builder lean)* — tenant isolation is currently enforced **twice**: Postgres RLS (`FORCE ROW LEVEL
  SECURITY` + the per-request `app.workshop_id` GUC) *and* app-layer `for_current_workshop` scopes
  on every lookup (`Intake`/`Job`/`Vehicle` `.for_current_workshop.find`, plus the tenancy invariant
  "scope via `Current.workshop`"). Builder's preference: **one mechanism should own database access**,
  and RLS is the natural home — it can't be forgotten per-query. Question to settle as one sweep: can
  the app-layer `for_current_workshop` scoping be dropped in favour of RLS alone, and what is lost.
  Trade-offs captured so they aren't re-derived: (1) **RLS only protects when the GUC is set** — a
  console, a background job, or any path that skips `set_current_context` runs unscoped by RLS but
  still scoped by `for_current_workshop`; (2) **consistency/readability** — every lookup is explicitly
  scoped today, so "is this tenant-safe?" is answerable at a glance; dropping it for RLS-only makes
  the DB config the single point of truth; (3) it **contradicts the stated "scope via `Current.workshop`"
  invariant**, so this is a conscious convention change, not a cleanup. Immediate context:
  `CreateIntake` resolves the vehicle via `Vehicle.for_current_workshop.find(vehicle_id)` — **kept for
  now**. **Trigger:** a deliberate tenancy-layer review — e.g. before adding non-request DB entry
  points (background jobs), or when the double-scoping becomes real friction. See
  [[Architecture laws]] §Tenancy.

- **Back button should name its destination.** The `page_header` back control is a bare chevron with
  an aria-label only (intake show → "Board", vehicle show → "Back to customer"), so the destination
  isn't visible on screen. Make it explicit text — "Back to Board", "Back to vehicles",
  "Back to <customer>" — so a user always knows where it leads. Small UI change in the `page_header`
  component + each page's `back_label`. **Trigger:** a navigation/polish pass. (noted 2026-11-16)

- **`connor/ui`'s two surviving test files — reviewed and declined (2026-11-28).** The branch was
  deleted after a file-by-file supersession pass; these two were the only content on it not already
  superseded by a recorded ruling, so they are declined **as a decision**, not lost as a side effect.
  - **What they were.** `test/controllers/account_pages_test.rb` (5 cases — the auth shell signed
    out, account navigation without a workshop, account settings with no workshop selected, the
    workshop-switching shell, sign-out) and `test/controllers/workshops_controller_test.rb` (4 cases
    — the shell rendering without a topbar or floating action button, technician navigation hiding
    counter and manager actions, the account-menu link, and **a query-count guard asserting the
    Board's SQL count stays flat from 6 to 18 open vehicles**).
  - **Why declined rather than lifted.** Neither is a cherry-pick. `account_pages_test` asserts
    against markup that no longer exists — six of its eight selectors (`.auth-page`,
    `.auth-heading`, `.auth-form-panel`, `.auth-badge`, `.account-shell`, `.account-sidebar`) were
    removed when the account/auth screens were re-cut from scratch. The query guard depends on two
    helpers main does not have (`count_sql_queries`, `create_open_intake!`). Both would be rewrites
    against the current shell, not ports — and a rewrite is a fresh decision, which is exactly what
    this entry defers.
  - **What is genuinely given up.** One property, and it is worth naming: **main holds no
    query-count guard anywhere**, and the Board is now the app's heaviest loader (open intakes with
    nested jobs and technicians, plus the ready / waiting / crew-load reads and
    `pending_acknowledgements_by_job`). Its controller carries a comment explaining the per-car query
    it deliberately avoids — that avoidance is currently protected by nothing but the comment.
  - **Revisit when any of these happens** — not on a date:
    1. **The Board's loading changes shape** — a new panel, a new per-row read, or the eager-load
       chain in `WorkshopsController#show` is edited. That is the moment the unprotected avoidance
       can regress silently.
    2. **A real performance complaint appears** on a board with many open cars. Then the guard is
       written from the symptom, which is better evidence than this one had.
    3. **The auth / account shells get re-asserted** — if their markup is ever locked rather than
       in flux, the account-pages assertions become worth restating against the shell that exists.
    4. **The builder reopens the subject** of test coverage generally.
  - Written fresh against main's own helpers when revisited. The deleted branch tip was `da672fa`
    (recoverable from the reflog for a while); the two files are reachable there if the text is ever
    wanted as a starting point rather than a specification.

- **The per-visit acknowledgement picture on `intake.show` (2026-11-28).** Where a reader sees, for
  one visit, who is waiting on whom — by rendering **`Intake#timeline_with_jobs`**, the batched deep
  trace designed in **S4.5.10** and still unbuilt. Briefly held a sprint id (S6B.4) and was moved
  here: it came out of discussion rather than a ruling, and it needs a design pass before it is a
  task.
  - **The trap, which is the reason this entry exists at all.** ADR-011's acknowledgement mechanism
    is **complete and deliberately minimal** — the receiver is stored at write time, visibility is a
    plain query, and there is **no inbox and no confirm button** by decision. So "acknowledgements
    are missing" is false in a way that invites real damage: what is absent is a **view**, not
    plumbing. Do not reopen the model, add a notification channel, or reintroduce an inbox — all
    three were argued and refused.
  - **Scope fence.** This is the **per-visit** picture and it belongs on the visit's own page.
    **Aggregate** acknowledgement analysis — time-to-acknowledge, dropped handoffs, patterns across
    visits — is **Sprint 8** (reporting and attribution), is role-sensitive, and needs its own design
    pass. Keep the two apart; collapsing them is how a visit page turns into a dashboard.
  - **Revisit when** the Intakes record surface gets its design pass (the same pass S6B.5 names), or
    when S4.5.10 is built for another reason — `timeline_with_jobs` is the dependency, and it has to
    stay batched, not N+1 per job.
- **Multi-UOM on a part — per-unit prices and conversions (2026-12-03).** Knot stores one
  `unit_of_measure` + one `unit_price` per part — the base unit. SQL Account stores a stock item as a
  master plus a `ST_ITEM_UOM` child table: several units (PCS / CTN…), each with its own price and a
  conversion rate to the base. Modelling that in Knot is a child table (`part_units` or similar), not
  a column. Deferred because no production data and the immediate need (quoting) only wants one price;
  the flat column is a clean projection onto SQL's base-UOM row until then. **Revisit** when a
  workshop actually buys-by-carton / sells-by-piece, or at Phase-2 accounting sync. Pairs with the
  fitment entry below — both are "the parts catalog gains structure; check how SQL stores it first".

- **Should a part carry vehicle-fitment dimensions — brand / vehicle brand / variant? (2026-12-02)**
  Today a `Part` is flat (code, description, unit, price); the catalog is a flat searchable list.
  The question: should it also carry **fitment** — the make/model/variant a part applies to — so the
  parts picker can be **constrained** (search *within* "Myvi 2018" rather than scanning the whole
  list)? This is the parts-side twin of the vehicle register's reserved facet slot.
  - **Why it's attractive:** on a real catalog a flat search is noisy; narrowing by the car in front
    of you is how a counter actually thinks. Fitment turns search into faceted lookup.
  - **Why it's deferred, and the hard constraint:** the catalog is a **read-only mirror of SQL
    Account** ([[ADR-017 Parts, quotations and invoices]]), so fitment must map to **how SQL stores
    it** — don't invent a Knot-side brand/variant structure the accounting system can't feed. Known
    from the Session-50 research: SQL's stock item has a `STOCKGROUP` and user-definable grouping,
    but **no verified vehicle-brand/variant/fitment field** — so step one of the revisit is checking
    what SQL actually offers (stock group? categories? custom fields?) before modelling anything. If
    SQL has no fitment concept, the choice narrows to Knot-local annotations vs not doing it.
  - **Also weigh:** fitment is often many-to-many (one part fits several variants), which is a child
    table, not a column — real modelling weight. And it interacts with the **multi-UOM deferral**
    above (both are "parts catalog gains structure; check SQL first").
  - **Not now — revisit** when the catalog has real use and the SQL mapping is confirmed. See
    [[ADR-017 Parts, quotations and invoices]].

## Related
- [[M1-F1 Status flow and transitions]] · [[Blocker]] · [[Job]] ·
  [[ADR-015 Jobsheet answers are rows against a frozen question set]] ·
  [[V2 - Customer and company dashboards]] (the v2 read-surface vision — customer/company
  dashboards, the claim-flow token bridge, QR self-enrollment; recovered 2026-08-19, carries its
  own drift banner)
