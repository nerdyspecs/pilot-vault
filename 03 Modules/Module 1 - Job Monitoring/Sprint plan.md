---
type: plan
module: M1
created: 2026-07-04
updated: 2026-12-11 (Session 52 — S5.1e + S5.6 ticked: the jobsheet pair rebuilt as inspections/inspection_lines and the fill screen shipped; S5.1a-d footnoted as a superseded build, ADR-019) · prior: 2026-12-03 (Session 51 — out-of-plan block: parts catalog + CRUD, job parts, the activity log, Part.created_by) · prior: 2026-11-28 (S6B.4 moved to the backlog pending a design pass; id struck, not reused) · prior: 2026-11-28 (Session 49 — Sprint 6 reframed: the Board shipped the summary forms of S6.1a/S6.2b as panels, S6.1 struck as pre-split; new Sprint 6B gives the Intakes record surface a home, first two tasks ticked) · prior: 2026-11-26 (Session 48 — S5A.10 ticked partial: the repair/job page built as five layer-split commits; out-of-plan block added for multi-tech crews, the no-bang convention, and the law-9 narrowing) · prior: 2026-11-19 (Sessions 46–47 — annotations only, nothing ticked: intake show revamp progresses S5A.10; complaint moved to Intake (`7415af7`) footnoted on S5.5, reversing the 2026-08-19 jobsheet-header placement; edit-intake page (`17499525`) + destroy cascade (`acc1452`) recorded as out-of-plan intake work) · prior: 2026-11-11 (Session 45 — S5.5f ticked done: the sidebar vehicles register shipped, `5933ecc`; pagination fork ruled — keep kaminari) · prior: 2026-11-11 (Session 44 — S5.5f ticked partial: customer-side vehicle CRUD built, the sidebar register outstanding; S5.7 partly delivered by the vehicle page; prior: 2026-09-21 (Session 42 — S5A.1/.3/.3a annotated against the unmerged `#12`; S5A.13 dropped, marketing leaves the app; nothing ticked, `#12` is not merged; prior: 2026-09-01 (Session 40 — S5A.9 re-cut against UI rules 8–23; prior: 2026-08-27 (Session 38 — S5A.3a added; S5A.9 first cut built and TBD; S6.1a partly pulled forward; prior: 2026-08-25 Session 36 — Sprint 5A added: the UI phase, ordered by fan-in, per-task detail in [[UI rollout]]; S5.5 narrowed to the two new intake screens; sequence-by-fan-in added to §Conventions)))
downstream sprints S5/S6/S7 re-pointed; prior: 2026-08-03 Sprint 4.5 inserted before Sprint 5 — Intake/Job aggregate morph, ADR-012; prior: 2026-07-28 Sprint 4 closed + archived → Sprints 0-4 archive; live file now Sprint 5 onward)
---
# Module 1 — Sprint plan (execution)

> **Change history is not in this file.** Session-by-session narrative lives in [[worklog]] (newest
> on top), and the exact diffs in `git log`. The `updated:` line above records only the most recent
> change — it used to carry every prior change back to Sprint 3 and had grown to 1,800 characters.

Small, assignable tasks per sprint — sized for a junior dev to pick up one at a time. The
[[Roadmap]] is the higher-level slice map; this is the build order. Each sprint is a thin vertical
that ends in something demoable.

## Conventions (read once)
- **Vanilla Rails MVC.** Models (AR: associations, validations, scopes) · controllers (thin, RESTful)
  · views (ERB + Hotwire) · routes (RESTful). No extra layers.
- **The one exception:** all state changes go through a **door** — `JobActions` for a repair,
  `IntakeActions` for the visit (`app/services/`), plain POROs. This is **ONE DOOR, per level**
  ([[Architecture laws]] #7). *(Renamed from `JobService` 2026-07-12, before any code existed: in
  workshop language a "service" is the repair itself — the old name confused the builder, the
  domain expert, and collided with a likely future `Service` catalog entity. One class,
  granular verb methods — builder rejected a per-action class split to keep the shared guards
  and the door auditable in one file. **⚠ 2026-08-14, [[ADR-013 The door decomposed]]:
  reversed once building it showed the two levels have genuinely different verb shapes — the
  door split by level, creation left for `CreateIntake`/`CreateJob`, and the shared guards left
  for a new `Permissions` class, checked at the controller boundary rather than inside the
  door.)*
- **Sequence by fan-in** *(named 2026-08-25, Session 36, by the builder)*. Rank build tasks by
  **how many other things depend on them**, highest first — not by what is easiest to verify or most
  interesting to build. Three criteria, strictly in this order:
  1. **Fan-in** — how many things sit on top of this?
  2. **Cost of late change** — how expensive is it to redo once things are sitting on it?
  3. **Verification leverage** — does it make checking everything else easier? This earns *early*,
     it never earns *first*.

  The pattern has names: **outside-in** or **shell-first** development; formally a topological order
  over the dependency graph. Note the **opposite** tradition — Atomic Design's atoms → molecules →
  organisms → pages is deliberately bottom-up. That suits a component library you are publishing; it
  is the wrong order for an application, where you end up with good buttons and no idea whether the
  page holds together.

  **Written down because it was violated the day it was implicit.** Sprint 5A originally opened with
  `/design-preview` — the component-inventory route — on the reasoning that it is how everything else
  gets verified. But it has **zero fan-in** (nothing depends on it) and it cannot even render until
  the tokens exist, so it was a leaf placed before its own root. The rule "do the things that change
  every screen before drawing any screen" was already recorded in [[Design system]]; sorting by
  verification convenience quietly overrode it. An implicit rule loses to whichever axis feels
  urgent.
- **No gem without justifying why Rails' built-in isn't enough** — currently Devise only ([[Agent guide]]).
- **Tenancy:** every workshop-owned table has `workshop_id`; never query it bare — always scope by
  `Current.workshop` ([[Architecture laws]] #2).
- **Tests (set 2026-07-08):** two layers, hollow middle. (1) **Minitest model unit tests** are
  the *priority* — calculations live in models ([[Architecture laws]] #9), so they're fast, isolated,
  and consistent everywhere reused. (2) **Capybara system tests** (`test/system/`, already
  gemmed) for end-to-end flows — written once the pages exist. Controller/request tests
  **deferred** (add when pages are present; low priority — pages are isolated, shared logic isn't).
  **⚠ 2026-08-14: layer (2) is suspended.** The Sprint 4.5 aggregate split retired the views the
  system tests drove; the suite was deleted rather than left red against a UI that's due a real
  rework. See the warning callout below. Layer (1) is unaffected and green.
- **Per-sprint test-review ritual:** at each sprint's exit, list which models were created or
  edited that sprint → decide whether unit tests need writing or revisiting. Tests need not be
  written the moment code is; they're evaluated as a batch at sprint close.
- **Commits** reference the sprint/task id (e.g. `S2.7`).
- **Dropdown-source ivars are `@<subject>_options`** *(2026-07-21)* — a controller ivar that
  populates a `<select>` is named for **what the user picks**, not the AR model behind it
  (`@technician_options`, not `@technician_roles` or `@workshop_staff_role_options`;
  `@blocker_options` in S3). Reserve the suffix for picker collections — a plain display list
  doesn't get it, or the suffix stops meaning anything.
- Each task links the design doc that explains the *why*.

> [!warning] The app has no working UI path right now (2026-08-14)
> Sprint 4.5's backend restructure retired `Customers::JobsController` and the routes it served;
> `workshops#show` and `customers#show` both raise on route helpers that no longer exist, and
> `customers/jobs/new.html.slim` is orphaned. **No tasks are scheduled to fix this** — UI work is
> deliberately parked until a real rebuild against the Intake-first flow (Sprint 6). Stated here
> as fact so it isn't mistaken for a regression to chase down.

---

> [!note] Build order *(2026-08-17, Session 32)*
> **Build order: 4.5 (closing) → 5 (next) → 6 (deferred) → 7 → 8.** The **intake vertical
> (Sprint 5) goes next, led by the jobsheet** — it's the create-path the whole app is missing
> (`bin/route-orphans` finds two orphan endpoints, both intake creates) and it's genuine model work.
> The **board (Sprint 6) is deferred** — query-over-existing-tables plus heavy UI, best built once
> real intakes flow and the designer has [[Screen map]] / [[Screen flow]].
> *(Sprint 5 ↔ 6 hard-swapped 2026-08-17: the intake vertical was Sprint 6, the board Sprint 5.
> Neither is built, so no commit ids broke; ADR-011/012 keep their original numbers with a
> forward-pointer footnote. See [[worklog]] Session 32.)*

## Sprints 0–4 — closed
Setup, tenancy spine, the job engine, cold-start intake, blockers, and acknowledgement-as-
visibility are built, tested, and shipped. Full task detail (ticks, dated annotations, commit
hashes) moved to [[Sprint plan (Sprints 0-4, closed)]] to keep this file focused on current work.

## Tenant-spine collapse — done before Sprint 3 *(2026-07-21)*
A prerequisite, not a numbered sprint: `WorkshopEmployment` + `WorkshopOwnership` collapsed into
`WorkshopStaff` + `WorkshopStaffRole` ([[ADR-010 WorkshopStaff supersedes the edge split]]) so
every tenant-scoped sprint from here builds on a DB-tenant-checkable actor. Schema squash +
reseed (no prod data), 72/72 green incl. new composite-FK isolation tests. Sprint 3's blocker
event tables adopt `created_by`/`acknowledged_by → workshop_staff` from birth — no rework.

---

## Sprint 4.5 · Intake/Job aggregate morph *(design pass + migration)*
**Goal:** split the overloaded `Job` into **Intake** (the car's visit) → **Job** (one repair). **Exit:**
the two-level aggregate is live and green, so the Sprint 6 board is built on the right unit.
**Why here, not later** — [[ADR-012 Intake-Job two-level aggregate]]: the S6 board groups by the *car*,
so it must sit on `Intake`; and with **no production data** this is the cheapest the schema change will
ever be (schema squash + reseed, like the tenant-spine collapse — never a data migration). Building S6
first would mean rebuilding it.

- [x] **S4.5.1** Design pass — model locked with the builder → [[ADR-012 Intake-Job two-level aggregate]]
      (aggregate, stored-vs-derived status, receivers across two levels, blocker split, the four
      sub-decisions). *(2026-08-03)*
- [x] **S4.5.2** Migration + model **Intake** (`workshop_id, vehicle_id, customer_id, status`;
      `has_secure_token :token` and `registered_by` move here from Job) + **IntakeStatusTransition**
      (append-only, `created_by`, composite `(actor_id, workshop_id)` FK). Busy-vehicle guard lands
      here as `index_intakes_one_open_per_vehicle` (partial unique, `WHERE status = 0`) — the R5
      index moves off `jobs` ([[Risk ledger]] R5). *(2026-08-14, `380ebbc`)*
- [x] **S4.5.3** **Job** morph: `belongs_to :intake`; enum re-split `registered → unassigned` and
      **drop `delivered`** (terminals become `done`/`cancelled`); customer/vehicle reached through the
      intake. Schema **squash + reseed** — `git diff structure.sql` on unchanged tables is the net.
      *(2026-08-14, `380ebbc`+`2070ed9`)*
- [x] **S4.5.4** **Stored `status` + derived `ready?`** (ADR-012 §2): `status` enum
      `{open, delivered, cancelled}` written **only** by a door, which reconciles it after every
      job-terminal move (`reconcile_intake!`); **`Intake#ready?`** stays a pure query — still `open`,
      all jobs terminal, ≥1 done ([[Architecture laws]] #3). Unit-tested in isolation. *(2026-08-14)*
- [x] **S4.5.5** ~~`JobActions` intake verbs (ONE DOOR stays): `register_job!` opens-or-finds the
      vehicle's open intake then creates the Job~~ **⚠ built differently — see
      [[ADR-013 The door decomposed]].** Creation left the door entirely: **`CreateIntake`** opens a
      visit (+ its first repair, one transaction, never empty); **`CreateJob`** adds a repair to an
      intake it is *given*. A new **`IntakeActions`** class (not `JobActions`) holds **`deliver!`**
      (requires every job terminal + ≥1 done, **sweeps `acknowledge_pending!` across all its jobs**)
      and **`cancel_intake!`** (cancels the remaining *open* jobs, done survives, terminal derives).
      Busy-vehicle guard → **one open intake per vehicle**, same as designed. `register_job!` is
      **deleted**; its opens-or-finds behaviour survives only as a test helper. *(2026-08-14, `33f426d`)*
- [x] **S4.5.6** **Blocker split by `blocks`**: `blocks: done` stays a `JobBlocker` vetoed in
      `Job#transition!`; **`blocks: delivered`** becomes an **`IntakeBlocker`** (+ `IntakeBlockerTransition`,
      note chain, **no ack pair** — non-acknowledgeable, per ADR-012) vetoed in intake `deliver!`. Shared
      `Blocker` catalog; widen `FORWARD_STAGES` / the DB `CHECK`. Reseed HFP as an intake blocker.
      *(2026-08-14, `380ebbc`+`33f426d`)*
- [x] **S4.5.7** Tests: derived status · deliver requires-all-terminal + the delivery sweep closes
      done-notices · `cancel_intake!` cascade (all-cancelled → cancelled; mixed → ready) · blocker veto
      on the correct door · composite-FK isolation on the new intake event tables. Also migrated every
      `register_job!` call site and extracted the role-gating assertions that no longer belong in the
      door's own tests into a new `permissions_test.rb` (see S4.5.9). 129 runs, 0 failures, 0 errors.
      *(2026-08-14, `636d47b`)*
- [x] **S4.5.8** Concept-note reconciliation: [[Stage model]], [[Job]], [[Blocker]], [[Event log]],
      [[M1-F1 Status flow and transitions]], [[Data model]], [[Job visibility]] (re-anchored to
      Intake — token/customer_id moved, Sprint 7 builds against the corrected version), plus
      **[[Overview]]** and **[[Open questions]]**, not on the original list but equally stale, and a
      **new [[Intake]]** note. (Roadmap slice 6 and [[Risk ledger]] R5 annotated 2026-08-03 during
      the vault sweep — done, not part of this task.) Annotated, not rewritten — the ADR-010/011
      pattern. [[Intake flow]] intentionally left alone: its content is the S6 UI spec, unaffected by
      the backend split. *(2026-08-14)*
- [x] **S4.5.9** *(not originally planned — discovered while building S4.5.5)* Authorization moved
      out of the door to a new **`Permissions`** class, checked at the controller boundary instead of
      inside `JobActions`/`IntakeActions` → [[ADR-013 The door decomposed]]. [[Architecture laws]] #7
      reworded ("ONE DOOR" → "ONE DOOR per level"), #9 footnoted. Controllers that previously had
      **no controller-level gate at all** (blocker + technician controllers — authorization lived
      only inside the door) gained visible `before_action` authorization tables + named param
      methods. *(2026-08-14, `33f426d`)*
- [ ] **S4.5.10** **`Intake#timeline`** (the visit's own status + blocker events, merged) and
      **`Intake#timeline_with_jobs`** (the deep trace — also pulls every job's events, batched flat
      like `Job.pending_acknowledgements_by_job`, not N+1 per job). Needs a new
      `has_many :intake_blocker_transitions` on Intake first — the table has a direct, indexed
      `intake_id` but no association exposes it yet. A `handoff_state(event)` presentation helper
      (history / waiting / picked-up) for the merged feed, since intake events are never
      `Acknowledgeable`. Designed, not built — see [[Intake]] §Timeline. *(This is what the
      builder originally asked for when this reconciliation pass started; parked mid-session
      for the Permissions/ADR-013 work and the vault catch-up — the one open S4.5 task; it completes the
      aggregate's own read surface but does **not** block Sprint 5, so land it when convenient.)*

> [!note] Downstream sprints read against ADR-012 + ADR-013
> **S6** groups the board by **Intake** (the car), with a *Done — awaiting delivery* group for intakes
> deriving `ready`. **S5** intake flow creates Customer/Vehicle/**Intake**/Job (via `CreateIntake`, not
> `Job.create!`). **S7**'s token page is now the **intake's** token — `GET /intakes/:token`, not
> `/jobs/:token`. See the task-level notes in each sprint below for what specifically needs re-pointing.

---

## Sprint 5A · Design system rollout *(the UI phase)*
**Goal:** every screen renders in the design system, and both layout archetypes are real in code.
**Exit:** all twelve existing screens restyled and sitting on a recorded archetype · `/design-preview`
renders every component · `application.css` contains **no `--brand`, no raw hex in a component, and
no spacing value at all**.

> [!note] Why this is its own sprint, and why the letter *(2026-08-25, Session 36)*
> This work was `S5.5a–i`, a sub-task list inside the intake vertical. It outgrew that: it now
> covers the auth gate and a restyle of every existing screen, neither of which is intake work.
> **Lettered, not numbered**, because `S5.1`–`S5.9` are live task ids and another renumber would rot
> citations the way the 5↔6 swap did. It is inserted *before* Sprint 5 in reading order because that
> is the build order — Sprint 5's jobsheet backend is already built, and its remaining **UI** depends
> on this phase landing first.
>
> **The two new intake screens are NOT here.** Add-vehicle and the intake front door stay in
> [[#Sprint 5 · Intake + fixed inspection jobsheet|Sprint 5]] as `S5.5` — they are features, not
> foundation, and they come after this phase.

**What each task builds — files, components, style names — is in [[UI rollout]].** This is the
order and the ticks; that note is the spec. **One fact, one place:** status only here, spec only
there. Do not re-describe a task in this file.

**Ordered by fan-in** (§Conventions) — most-depended-upon first. `/design-preview` used to open this
sprint and is now sixth: nothing depends on it, and it cannot render until the tokens exist.

**Definition of done, every task:** the seven design rules in `CLAUDE.md`.

### 1 · Tokens — fan-in: every screen
- [ ] **S5A.1** Brand layer — `application.css` rewritten ⚠ *must ship with the `--brand` fixes*
  *(2026-09-21: built on `ui-application`, **not merged** — `8bdb84b`, `aa137ef`. The file is now
  `_tokens.scss` behind the Sass build. Carries a known gap: **zero `--st-*` status tokens**, so
  the sacred palette is absent. Do not tick until that lands.)*
- [ ] **S5A.2** Flash off the reserved status hues

### 2 · Shell — fan-in: all twelve app screens
- [ ] **S5A.3** The frame — `application.html.slim` · `_sidebar` · `_topbar` (+ the law-9 width fix)
  *(2026-09-21: frame and sidebar built on `ui-application`, **not merged** — `76fcafe`, `96a89a7`.
  The three-way identity fork collapsed to **one frame**; `body` carries the grid, so there is no
  wrapper element. **`_topbar` is deliberately not built** and its shape is unsettled — see the
  ⚠ footnote on [[Design system]] §Archetype 1 item 2. This task cannot be ticked on the frame
  alone.)*
- [ ] **S5A.3a** Sidebar contents — nav items + account chip *(added 2026-08-27; lettered, not
  renumbered — `S5A.4`–`S5A.14` are live ids. It is the half of S5A.3's spec the builder chipped
  off when the frame went up empty, and it was unbuildable until the one-board fork was ruled)*
  *(2026-09-21: built on `ui-application`, **not merged** — `70517ea`. The rail follows workshop
  context: signed in without a workshop is a **state of the one frame**, and the rail simply drops
  its navigation. Icon source settled as `lucide-rails`. Four nav links are still inert
  `link_to "#"` — they cannot be finished until the work on `connor/ui` is recovered.)*
- [ ] **S5A.4** Page head — a recorded pattern, written inline per page *(not a partial)*

### 3 · Rulings — fan-in: every screen, free to decide now
- [ ] **S5A.5** Settle UI law 3 — "per screen" vs "per local area" *(a decision, no code)*

### 4 · Verification — fan-in: zero, high leverage, so early not first
- [ ] **S5A.6** Component inventory + `/design-preview`; merge the `_blocker_item` twins

### 5 · The gate — no shell dependency
- [ ] **S5A.7** Sign in + sign up *(restyle)*
- [ ] **S5A.8** Forgot + reset password

### 6 · Screens into the shell — each a re-cut, not a rebuild
- [ ] **S5A.9** The board — *first cut 2026-08-27, re-cut against [[UI rules]] 8–23 and **committed
  2026-09-01 `a70aafd`** on `s5a-sass`. Still **TBD** and not ticked: ageing, filters and the law-3
  pass are absent*
- [~] **S5A.10** The visit and the repair *(⚠ 2026-11-26 — **the repair half is built**, the visit
  half progressed. The job page shipped as five layer-split commits: routes (`fbcf062`), model
  readers (`6776941`), the door's multi-tech crew (`0d1d213`), controllers for crew assign/remove/
  lead plus tabbed history (`225a6fa`), views — crew panel, assign modal, history tabs (`28180ec`).
  The assign flow reuses the check-in searchable-modal pattern with a **deliberate full page
  reload** ("get the workflow up first"; turbo_stream later). The intake show revamp (`414af73`)
  covered the visit side. Not ticked: `stage_since`/`pending_handoffs` are still computed inline in
  `jobs/show.html.slim` — owed against [[Architecture laws]] law 9.)*
- [ ] **S5A.11** Customers
- [ ] **S5A.12** Crew and blocker types
- [ ] ~~**S5A.13** Home *(marketing page last, droppable)*~~ — **dropped 2026-09-21** (`76fcafe`).
  Marketing leaves the app entirely and moves to its own property; root now **requires auth**, and
  there is no landing page in the repo. It was droppable by design, and this is that drop. The
  deleted markup and CSS are recoverable from `76fcafe^` if the static site ever wants a start.

### 7 · Tests
- [ ] **S5A.14** System-test layer ⚠ *open call — un-suspend Capybara?*

**Three open calls carried, not decided:** the sidebar's ~~Stimulus +~~ icon-source dependency
(~~S5A.3~~ **S5A.3a** — the Stimulus half is settled by build), UI law 3's wording (S5A.5), and
un-suspending Capybara (S5A.14). *(2026-08-27: the one-board vs dashboard-per-role fork, which was
open and unscheduled upstream of all of these, is **ruled** — [[Design system]] §L1.)*

---

## Sprint 5 · Intake + fixed inspection jobsheet
**Goal:** register a car end-to-end — see [[ADR-014 Jobsheet is a fixed product-defined inspection]]
(supersedes [[ADR-003 Digitized jobsheet in V1]]'s owner-configurable core), [[Data model]].
**Exit:** full intake creates Customer/Vehicle/**Intake** (+ its first Job) + jobsheet answers in
one flow. *(⚠ 2026-08-14, ADR-012: was "…+ Job" — the visit is the thing created; a Job is its
first repair, via `CreateIntake`.)* This is also where **UI work resumes** — see the Sprint plan's
top-of-file warning: the current app has no working intake-creation UI at all.

> [!note] ▶ Next *(2026-08-19, Session 34)* — jobsheet storage decided; build is what's left
> [[ADR-015 Jobsheet answers are rows against a frozen question set]] resolves what
> [[Inspection jobsheet — design brief]] chipped out: code-defined templates + a thin `Jobsheet`
> header (1:1 per Intake, carrying `inspection_type` + a frozen `item_keys` snapshot) +
> field-level `JobsheetAnswer` rows (`choice`/`measurement` split, `inspected_by`, explicit
> `not_applicable`). No door — nothing to veto, concurrent multi-actor fill. What remains is
> **S5.1a–d below** (migration → model/catalog → seed → tests, each its own commit, per house
> pattern). See [[worklog]] Session 34.

  **Storage designed 2026-08-19, [[ADR-015 Jobsheet answers are rows against a frozen question set]].**
  Split into the four-layer build, each its own commit, per house pattern:

> [!warning] ⚠ 2026-12-11 (Session 52) — S5.1a/b rebuilt, and the fill screen shipped
> [[ADR-019 Inspection lines carry their own question]] replaced the shape S5.1a–d built. The
> `jobsheets`/`jobsheet_answers` pair is gone; `inspections` + `inspection_lines` took its place,
> a line carries the question it asked, one scale (`ok`/`attention`/`na`) answers everything, and
> a visit may carry several inspections. **The S5.1 ticks below describe a build that no longer
> exists** — kept as the reasoning trail, not as a description of the code. What ships is recorded
> in **S5.1e and S5.6** below and in [[Data model]] §The inspection.

- [x] **S5.1a** *(2026-08-19, `6041a0b`)* Migration — `jobsheets` (`workshop_id, intake_id` unique,
      `inspection_type`, `item_keys` string array, `complaint` text — see the S5.5 footnote) +
      `jobsheet_answers` (`workshop_id, jobsheet_id, item_key` unique
      per jobsheet, `choice, measurement, not_applicable, note, inspected_by_id`). RLS +
      `workshop_id` + composite FK on `inspected_by_id`, per house pattern (see
      `app/models/concerns/workshop_scoped.rb` and the intake/blocker migrations for the concrete
      shape). → [[ADR-015 Jobsheet answers are rows against a frozen question set]].
- [x] **S5.1b** *(2026-08-19, catalog `c5b8977` + models `a1889a3`)* Models + catalog — `Jobsheet` (`has_many :jobsheet_answers`, snapshots
      `item_keys` from the template on create/re-select-while-empty), *(⚠ 2026-08-19 — re-snapshot
      dropped at build: `inspection_type` and `item_keys` are both `attr_readonly`, write-once on
      create, so there is no re-select-while-empty path. A mis-typed sheet is deleted and
      recreated. Narrows ADR-015's re-snapshot rule; the frozen question set itself is unchanged.
      See [[Data model]] §The jobsheet for the full footnote.)* `JobsheetAnswer`
      (`item_key` inclusion-validated against its jobsheet's own `item_keys`; only the value
      column matching the catalog's `answer_type` populated), and
      `app/inspections/car_routine_inspection.rb` + `lorry_routine_inspection.rb` — the
      code-defined catalog modules (lorry mirrors car for now), fronted by an `Inspection` registry.
- [x] **S5.1c** *(2026-08-19 — n/a)* Seed — moot: the catalog is code (`c5b8977`), not DB rows, so
      the 39-item list ships in `car_routine_inspection.rb`, nothing to seed. Kept as a ticked
      no-op so the four-layer numbering stays intact.
- [~] **S5.1d** *(2026-08-19, `4b77664` — core done, two rules deferred)* Tests: `item_key` bounded
      to the jobsheet's frozen list · both DB CHECKs (one value column; `not_applicable` orthogonal)
      · frozen once the intake leaves `open` · one-per-item · RLS/tenancy + composite-FK isolation,
      same shape as the blocker tests. **Deferred** (need catalog *content*, the churny part): the
      `value_matches_answer_type` (numeric→measurement/else→choice) and `complete?` (required set)
      rules — write once the flagged content calls settle, or via a registry stub. **R11 orphan
      protection is NOT a unit test** — it's a deploy-time data-integrity check (see [[Risk ledger]]).
- [x] **S5.1e** *(2026-12-11 — rebuild, `5e008be` removal · `70db061` schema+checklists+models ·
      `c387661` check-in wiring · `6eeec03` dead model removed)* **Inspection replaces jobsheet.**
      `inspections` (`workshop_id, intake_id, job_id?`, `inspection_type`, unique per
      `(intake_id, inspection_type)`) + `inspection_lines` (12 columns: `position, section, label,
      required` copied from the checklist at creation, then `value, note, inspected_by_id`), RLS +
      composite FK per house pattern, one DB CHECK on the answer set. Checklists are
      `app/inspections/car_routine.rb` + `lorry_routine.rb` — a title and a list, no registry
      module, no `Question` class. `Inspection::TYPES` is one frozen hash. `CreateIntake` opens one
      at check-in and writes all 39 lines in a single insert. → [[ADR-019 Inspection lines carry their own question]].
      *(The four S5.1a–d ticks above describe the superseded August build.)*
- [x] **S5.6** *(2026-12-11, `b13c615`)* **The fill screen** — the thing S5.1's backend waited four
      months for. `/inspections/:id` with sections as **links** (the section is in the address, so a
      refresh keeps your place and only those lines are fetched — a Stimulus tab controller was
      built first and deleted), one form per line posting to `/inspection_lines/:id`, and a Turbo
      response replacing exactly two things: the row written and the progress strip. No role gate —
      `require_workshop` alone, because filling has no illegal move to refuse. An Inspections panel
      on the intake page is the way in. **Still open:** a one-tap "everything's fine" (the product
      call — 39 taps in a bay is how an inspection stops getting filled, one tap is how it becomes
      a lie), and a rating cannot be un-answered (radios do not deselect).
- [ ] **S5.5** ~~Intake flow: pick/create Customer → pick/create Vehicle → `CreateIntake` → complaint
      → jobsheet, one screen/flow.~~ **Rewritten 2026-08-25 (Session 36) into the UI build order —
      plan of record: [[Design system]].** The design session widened past the intake screen:
      the problems that block *every* screen turned out to sit above the screen level (no nav
      model, one posture of three, UI law 3 broken on `jobs/show`/`home/index`, law 2 broken in the
      layout so on all 27 templates, law 7 broken by duplicated `_blocker_item` twins). **The rule
      driving the order below: do the things that change every screen before drawing any screen.**
      Sub-tasks run in order; each leaves the app walkable one notch further than before.
      *(Prior footnotes preserved: ⚠ 2026-08-19 ADR-015 — the complaint is free text, never a fixed
      inspection item; ⚠ corrected at build 2026-08-19 — it ships on the `jobsheets` header, not on
      Intake; ⚠ 2026-08-14 ADR-012/013 — creation goes through `CreateIntake`, never a bare
      `Job.create!` or a door verb.)*
      *(⚠ 2026-11-17 — the complaint **moved to Intake** (`7415af7`), reversing the ⚠ 2026-08-19
      "ships on the `jobsheets` header" correction above: it is free-form per-visit text, so it lives
      on `intakes.complaint`, read by check-in and the intake show; the jobsheet keeps only its fixed
      inspection. The same footnote is owed on [[ADR-015 Jobsheet answers are rows against a frozen question set]]
      and [[Data model]], left to the in-flight ADR-015 edit.)*
- [ ] **S5.5a** ~~cross-cutting: component inventory~~ · **S5.5b** ~~the visual re-lock~~ ·
      **S5.5c** ~~the shell~~ · **S5.5d** ~~law-3 audit~~ · **S5.5e** ~~customers search-first~~ ·
      **S5.5i** ~~tests~~ — **all moved 2026-08-25 (Session 36) to
      [[#Sprint 5A · Design system rollout *(the UI phase)*|Sprint 5A]]**, which is where the UI
      phase now lives. They were never intake work: they cover the auth gate and a restyle of every
      existing screen. Nothing is dropped — the tasks are `S5A.1`–`S5A.13`, and the ordering rule
      and dependencies moved with them. **What stays in S5.5 is the two genuinely new screens:**
- [x] **S5.5f** **Add-vehicle screen — NEW.** ~~No `VehiclesController`, no route, no screen
      exists;~~ today a vehicle can only be born inside the intake flow. Builder ruling 2026-08-25:
      ordinary CRUD under a customer. The smaller of the two new screens. **Depends on Sprint 5A** —
      it sits in the app shell and uses the archetype.
      *(⚠ 2026-11-11 — **partial, not done.** Built as ten commits `91f025e`–`5c3de52`: nested write
      routes under customers (`91f025e`), kaminari pagination (`c97b3de`), the customer-show vehicle
      panel (`df26d15`), a Turbo-Frame add-vehicle modal (`4017144`), the vehicle page (`f33b0b0`),
      `table-mobile-responsive` (`ff6ae1c`, applied `35eb025`), the edit view (`28f61a8`) and the
      nested vehicles index (`5c3de52`). The 2026-08-25 "under a customer" ruling was **widened at
      chip time to two entry points** — the customer page AND the Vehicles sidebar register. Only
      the customer half shipped: `app/views/vehicles/index.html.slim` is still a one-line stub and
      the sidebar links at it. The outstanding half is the vehicles page, tracked as the next
      chunk. Also landed from this work: `kaminari` entered the Gemfile with no recorded dependency
      ruling, and the repo's `CLAUDE.md` gem list still omits it.)*
      *(✓ 2026-11-11 (Session 45) — **done.** The outstanding half shipped: `app/views/vehicles/index.html.slim`
      is now a searchable register — `Vehicle.search`, a plate·owner·in-shop-status table, kaminari
      pagination, honest empty states, and **no create action** (vehicles are added from a customer,
      keeping the dedup path) — reached from the sidebar. `5933ecc`. Pagination fork ruled: **keep
      kaminari**; the dependency record (a [[Conventions]] §Dependencies footnote + the app `CLAUDE.md`
      gem list) and `customers#index` convergence are backlogged, not done here. `mobile_device?`
      dropped — Bootstrap's `.d-none.d-md-block`/`.d-md-none` split, no custom CSS, which also rules
      the design-track fork toward the book over the `customers/vehicles` precedent. First take, not
      browser-verified: the report-heavy direction and brand/type faceting wait on a `vehicles`
      attributes schema, and a [[Screen decisions]] note for the register is owed.)*
- [ ] **S5.5g** **`Vehicle.find_by_plate`** + unit tests — the lookup Screen A needs, beside the
      existing `Vehicle.canonicalize` ([[Architecture laws]] #9: logic you can't call without a request is
      misplaced). Absorbs the live half of S5.8 below. **No UI dependency** — can land any time.
- [ ] **S5.5h** **Intake front door — NEW, happy path only.** `GET /intakes/new`: one autofocused
      monospace plate field, one primary "Look up", reached from the board's reserved front-door slot
      (`app/views/workshops/show.html.slim` already carries the comment; every sibling control there
      is `btn-outline-secondary`, so one solid button *satisfies* law 3 rather than straining it).
      Three outcomes: **found** → open the visit ([[Intake flow]] §1a); **found with an open intake**
      → report the car already in house and link to the visit (**§1c — not polish**:
      `index_intakes_one_open_per_vehicle` is a partial unique index, so keying an in-house plate
      without it raises `RecordNotUnique`, a 500); **not found** → a *routed* dead end to S5.5f,
      saying what to do next (UI law 8). Widen `CreateIntake` and `IntakesController#create` by
      **`complaint:` only** — not by `customer:`, since §1b is deferred. Keyboard-only on tab/Enter
      (law 10). **Depends on Sprint 5A.**
- [ ] **S5.6** *(Product-gap #1)* ETA: add `promised_ready_at` to **Intake**; SA sets at intake;
      show on the visit. *(⚠ 2026-08-14, ADR-012: was "to Job" — a promised-ready time is a per-visit
      commitment to the customer, not a per-repair one; several repairs on one visit share one ETA.)*
- [~] **S5.7** *(Product-gap #9)* vehicle history: on the vehicle/intake screen, list that vehicle's
      prior **intakes**. *(⚠ 2026-11-11 — **partly delivered** by S5.5f's vehicle page (`f33b0b0`):
      `vehicles#show` lists that vehicle's prior intakes as a visit history. The **intake** screen's
      half is untouched.)*
- [ ] ~~**S5.8** Plate normalization + existing-vehicle lookup.~~ **Superseded 2026-08-25
      (Session 36) — it was half-done and mis-ordered.** The *plate-normalization* half already
      shipped, well before S5.5, as `Vehicle.canonicalize` (called from a `before_validation`, with
      the per-workshop unique index keying on one spelling). The *existing-vehicle lookup* half is a
      **prerequisite of the intake screen, not a follow-on** — folded into **S5.5g**. The phone
      side that once sat here — extracting the canonicalization duplicated between `Customer`'s
      `before_validation` and its `search` scope, plus a `Customer.find_by_phone` — is **not needed
      for the happy path** and moves with the deferred §2a/§2b dedup tree ([[Deferred decisions]]).
      Extract it before a third caller lands.
- [ ] **S5.9** Tests: intake creates the full graph (incl. its auto-created `Jobsheet`) · complaint
      saved on Intake · jobsheet answers saved (see S5.1d for the model-level answer tests) · ETA
      persists · history shows.

> [!note] Out-of-plan intake work *(2026-11-16/19, Sessions 46–47 — recorded, not planned tasks)*
> Two capabilities landed outside the task list: the open visit became **editable** and intakes/jobs
> became **destroyable**.
> - **Edit-intake page** (`17499525`) — an "Edit intake" action (counter staff, open visit) → one form
>   editing mileage/complaint and managing jobs (update · create via `CreateJob` · `_destroy`
>   hard-delete) in a single `UpdateIntake` transaction. Technician reassignment stays a door move on
>   the job page.
> - **Destroy cascade** (`acc1452`) — jobs/intakes `dependent: :destroy` down their trees, for
>   permission-gated cleanup. **The destroy controller actions + their interim gate are not yet built.**
> - Supporting: intake **show revamp** (`414af73`), **mileage** on intake (`a2ccb1d`), **Repair→Job**
>   copy (`27c2b34`). The show revamp progresses **S5A.10**. Full narrative: [[worklog]] Sessions 46–47.

> [!note] Out-of-plan door + convention work *(2026-11-26, Session 48 — recorded, not planned tasks)*
> - **Multi-technician crews + `lead`** (`27fcaf7` column, `0d1d213` door) — reverses the recorded
>   single-technician ruling and the removal rule. Footnoted on
>   [[M1-F1 Status flow and transitions]], [[Job]], [[Open questions]] and the [[Deferred decisions]]
>   crew entry, which is now closed out.
> - **No bang (`!`) on our own methods** (`644c82c`) — a codebase-wide rename of the door verbs and
>   authorization guards. Recorded in [[Conventions]] §Method shape; the DRY card's "as bang
>   methods" line footnoted to match.
> - **A read-shaping query may sit in the controller** (`225a6fa`) — `HISTORY_AXES` and the history
>   query moved `Job` → `JobsController` at the builder's call. Footnoted as a **narrowing** of
>   [[Architecture laws]] law 9, not a reversal.
> - Carried owed, per the session's own list: destroy controller actions + their interim gate;
>   inline view data-prep; a shared `AuthorsJobs` concern for the `CreateIntake`/`UpdateIntake`
>   duplication; the unused `Job#timeline` (remove vs keep); `HISTORY_AXES` naming; the
>   `staff_role_id` → `workshop_staff_id` reconcile; folding the console-created technicians into
>   `seeds.rb`.

> [!note] Out-of-plan parts & activity build *(2026-12-01/03, Session 51 — recorded, not planned tasks)*
> The groundwork for the parts/quoting pivot ([[ADR-017 Parts, quotations and invoices]]) landed as a
> build, though Session 50 was a decision only — so it has no task number.
> - **Parts catalog + CRUD** (`00eb8c8` model/migration, `34c7f57` screens) — manager-gated catalog,
>   `Part.search`, status filter, kaminari; no show/destroy (disable, never delete). `unit_of_measure`
>   maps to SQL's base unit; multi-UOM deferred ([[Deferred decisions]]).
> - **Job parts** (`00eb8c8` model, `432e5df` UI) — an editable line on a repair; price seeded from the
>   catalog, then free to edit (not a frozen snapshot — that's the future quote/invoice line).
> - **Activity log** (`b59ce48` mechanism, `cafe4ab` parts wiring) — the shared polymorphic log,
>   [[ADR-018 Activities are a shared polymorphic log]]; explicit `log_activity`, no callback.
> - **`Part.created_by`** (`cafe4ab`) — who added a part; replaces a `part.created` log row.
> ⚠ The activity commits are on the `parts-fork` tree, **unpushed** at writing. Full narrative:
> [[worklog]] Session 51.

---

### Superseded in Sprint 5 *(kept for the reasoning, not the plan)*

> [!note] Superseded 2026-08-19 — jobsheet reversed to fixed/product-defined; storage chipped out
> [[ADR-014 Jobsheet is a fixed product-defined inspection]] reverses ADR-003's owner-configurable
> core: the jobsheet's fields are set by the product (versioned in code), not owner-CRUD at
> runtime. The EAV build (`JobSheet`/`JobSheetField` template models, branch
> `s5-jobsheet-models`, 4 commits) is **discarded** — see old S5.1–S5.4 below, all struck. A
> concrete 39-item field list (5 sections, mixed answer types) surfaced and reopens the storage
> question (wide typed table vs. code-defined catalog + answer rows vs. jsonb) — **not decided
> here**, chipped out to [[Inspection jobsheet — design brief]] for a future session to design and
> build from scratch off `main`. Two fill-layer decisions from Session 32 are folded into that
> brief rather than parked separately: the freeze condition, and jobsheet-in-the-intake-form vs. a
> later step. See [[worklog]] Session 33. **Storage decided, Session 34 — see the note above.**

- ~~**S5.1** Migration + model **JobSheet** (`workshop_id`, one per workshop).~~
- ~~**S5.2** Migration + model **JobSheetField** (`job_sheet_id, label, kind:integer(checkbox/text),
      position`).~~
- ~~**S5.3** Migration + model **JobSheetFieldValue** (`intake_id, job_sheet_field_id, value`).~~
- ~~**S5.4** Field-admin: owner **adds** fields (reorder ok; **no destructive delete**).~~

  **Dropped 2026-08-19, [[ADR-014 Jobsheet is a fixed product-defined inspection]].** S5.1/S5.2
  were built (branch `s5-jobsheet-models`, discarded) then reversed once configurability was
  judged the source of the print-control/versioning/drift problems; S5.3 (EAV values) and S5.4
  (owner field-admin) never applied to begin with once the fields aren't owner-CRUD. Replaced by:

  ~~**S5.1 (rev)** — fixed inspection jobsheet: design storage structure + build model/migration/
      tests (see [[Inspection jobsheet — design brief]]). Supersedes old S5.1–S5.4 per
      [[ADR-014 Jobsheet is a fixed product-defined inspection]].~~

---

## Sprint 6 · Live job list
**Goal:** answer "where is every job right now?" **Exit:** a filterable board of active jobs.

> [!warning] ⏸ Deferred *(2026-08-17, Session 32)* — board pushed back behind the intake vertical (S5)
> Built after Sprint 5. When picked up it's mostly UI over **new** queries not yet written (batched
> `Intake.ready` scope, aging clocks, two-level blocker/pin roll-up, filter scopes) — decompose it
> then, against real intakes + the designer's work off [[Screen map]] / [[Screen flow]]. **S6.2a is
> stale** (a car has no single stage post-ADR-012; it overlaps S6.1a — fold its "sitting time" into
> S6.1a at build time). Do the aging-clock / two-level-display design pass at pick-up, not now.

> [!important] ♻ Reframed *(2026-11-28, Session 49)* — **Sprint 6 is now mostly the Board's work**
> The Board shipped while this sprint sat deferred, and it shipped the **summary forms of this
> sprint's own tasks as panels on one page**: "In the shop" (the car-grained active list, S6.1a),
> "Needs attention" (ready + waiting handoffs), and "Crew load" (the per-technician grouping,
> S6.2b). That is the one-board ruling working as intended — a viewpoint is a scope on the Board,
> never a screen of its own.
>
> What remains genuinely unbuilt here is the **depth** behind those panels, not the panels:
> filters (S6.2), the aging highlight (S6.3), the technician phone view (S6.5), ageing colour
> (S6.7), and the batched `Intake.ready` scope / blocker roll-up S6.1a still names. Decompose
> against what the Board actually renders now, not against this list as written.
>
> **The "jobs index" this sprint opens with is not the Intakes tab.** That tab is a third surface —
> the workshop's record, not its live glance — and has its own section below.

- [ ] ~~**S6.1** Jobs index: active jobs for `Current.workshop` (`Job.active` — `unassigned`/
      `assigned`/`in_progress`; **`delivered` is no longer a Job stage to exclude**, ADR-012), showing
      stage, crew, active blockers.~~ **Stale 2026-11-28 — written in pre-split vocabulary.** A flat
      `Job.active` list is the wrong grain: the row is the **car** (S6.1a, ADR-012), which is what the
      Board's "In the shop" panel already renders. Nothing here is owed as its own screen — what
      survives of this task is absorbed into S6.1a's remaining query work.
- [ ] **S6.1a** ⏩ *partially pulled forward 2026-08-27 — the board's row is already the car
      (`intakes/_board_row`), on cost-of-late-change; the batched `Intake.ready` scope and the
      blocker roll-up are still here.* *(re-pointed 2026-08-14, ADR-012 — not in the original plan)*
      **Group the index by Intake**, not a flat job list — the whiteboard's row was always the car, and a car can now have
      several jobs. A **"Done — awaiting delivery"** group for intakes where `ready?` (every job
      terminal, ≥1 done) — the founding-pain surface, now car-level. See [[Intake]].
      *(⚠ 2026-11-28 — **the panel shipped, the queries did not.** The Board's "In the shop" panel
      renders the car-grained list, and "Needs attention" carries the ready + waiting groups this
      task describes. What is still owed is the **batched `Intake.ready` scope** and the two-level
      **blocker roll-up** — today's panel reads `@ready`/`@waiting` without them. Not ticked.)*
- [ ] **S6.2** Filters: by stage, by technician (crew), by blocker.
- [ ] **S6.2a** *(added 2026-07-24, ADR-011)* **Per-job grouping — whiteboard parity**: the car,
      its stage, and how long it has been sitting. The board a workshop already draws, made live.
- [ ] **S6.2b** *(added 2026-07-24, ADR-011)* **Per-technician grouping**: load, long-running
      `in_progress` jobs, last activity. ⚠ **Frame it as the manager's diagnostic on stuck jobs,
      never a scoreboard** — the builder's "saucy one". What keeps it honest is ADR-011's
      **symmetry**: the counter is measured identically (an unconfirmed `done` ages exactly like an
      unconfirmed assignment), so this is not a lens aimed at the floor. Stays inside the
      positioning invariant because it aggregates **jobs**, never real-time technician activity.
      *(⚠ 2026-11-28 — **summary form shipped** as the Board's "Crew load" panel (open jobs per
      technician, busiest first). The diagnostic depth this task asks for — long-running
      `in_progress` jobs, last activity — is not built. The positioning invariant above still binds
      whatever is added. Not ticked.)*
- [ ] **S6.3** *(Product-gap #2)* aging highlight: flag jobs sitting in a stage beyond N days.
- [ ] **S6.4** *(optional)* Turbo Streams for near-live updates — a plain refresh is fine first.
- [ ] **S6.5** PC layout primary; a clean "my jobs" view readable on a technician's phone.
- [ ] **S6.6** Tests: tenant scoping of the index · filters · aging flag.
- [ ] **S6.7** *(carried from Sprint 4)* **Ageing colour on the waiting pin** — under 1h neutral ·
      1h–1d amber (the palette's existing *Waiting / aging*) · over 1d red ("stuck, act now", whose
      two causes are a blocker and an unclaimed handoff — the chip text says which). **Colour the
      chip, never the row.** One workshop-wide constant, one place. Bands + the overnight-hours wart:
      [[Deferred decisions]].

---

## Sprint 6B · The Intakes record surface *(placement provisional)*
**Goal:** the workshop's own record of visits — *"what came through, and how long did it take?"*
**Exit:** a car-grained visit register answering after-the-fact questions the Board deliberately
does not.

> [!note] Why this is its own section *(2026-11-28, Session 49)*
> The Intakes tab is a **third surface**, and it had no home in this plan. It is not **Sprint 6**,
> which is the *live* glance — "what needs a move right now" — and it is not **Sprint 8**, which is
> shop-wide reporting and attribution needing its own design pass. This is the **record**: one
> workshop's visit history, scoped to itself, read after the fact.
>
> That distinction is what keeps it clear of the one-board ruling. A viewpoint on *live* work is a
> scope on the Board, never a screen — which is exactly why this tab's nav **dropped** "Active jobs"
> and "Needs attention" rather than building them: both are live reads the Board already owns
> shop-wide. The record is different ground, and [[Board]] had already reserved it ("`/intakes`
> stays free for a real visit history"). **No footnote is owed against the ruling.**
>
> ⚠ The section's **number is a placement, not a ruling** — it follows the house pattern of lettered
> insertions (Sprint 5A) and can be renumbered freely.
>
> **Foundations it builds on:** **S4.5.10** (`Intake#timeline_with_jobs`, the batched deep trace —
> designed, unbuilt) and **S5.7** (vehicle history, partly delivered by the vehicle page).

- [x] **S6B.1** *(2026-11-28, `ef3830f` + `076242e`)* The register — car-grained visit index on
      `IntakesController#index`, one row per intake with a badge per repair, paginated. The nav tab
      renamed **Jobs → Intakes** and demoted from a parent-with-subnav to a **flat link**, which also
      corrects its active state to the solid `.app-nav-link` rather than the quiet
      `.app-nav-parent`. Grain confirmed against ADR-012, S6.1a, and `intakes/_board_row`.
- [x] **S6B.2** *(2026-11-28, `f990319`)* **`Intake#time_to_deliver`** — open→delivered duration read
      off the status log, because ADR-012 stores the terminal position as a status enum and there is
      **no `delivered_at` column** to read. A model method ([[Architecture laws]] law 9), nil until
      delivered. Display stays fuzzy (`distance_of_time_in_words`); a precise duration helper was
      **deferred to a second consumer**, per extract-before-the-third-caller.
- [ ] **S6B.3** Finish the first cut: the register is **not browser-verified**, its mobile card lacks
      the "on going" indicator the desktop row carries, and the view has a trailing-whitespace line.
- [ ] ~~**S6B.4** The per-visit acknowledgement picture on `intake.show`.~~ **Moved to the backlog
      2026-11-28, pending a design pass** — it was discussion, not a settled decision, and a task id
      implies more commitment than it had. Reasoning and the trap it carries are kept in
      [[Deferred decisions]]. Number left struck rather than reused: sprint ids are referenced from
      commits and carry-backs, and a renumber has rotted one before.
- [ ] **S6B.5** What else the record owes is **undesigned** — filters, the shape of an "intake
      summary", and what analysis belongs here versus Sprint 8. Needs a design pass before
      decomposition; the tab's first cut deliberately shipped narrow.

---

## Sprint 7 · Owner status page ⚠️ *needs design pass*
**Goal:** the no-login owner view. **Do a short design pass first** (like we did for the model).
**Exit:** owner opens the token link on mobile, sees status, cannot write anything.

- [ ] **S7.1** Design pass: what the owner sees (stage, ETA, are blockers hidden?), token lifecycle
      (expire? revoke?).
- [ ] **S7.2** Public route `GET /intakes/:token` (no auth); find intake by `token`. *(⚠ 2026-08-14,
      ADR-012: was `/jobs/:token` — the token moved to Intake; the owner's page is the car's visit,
      which may show several repairs, not one job. See [[Job visibility]].)*
- [ ] **S7.3** Mobile-first read-only view (stage + ETA, no internal notes unless decided).
- [ ] **S7.4** SA "copy status message" button — generates a message containing the link.
- [ ] **S7.5** Tests: valid token shows the page · bad token 404 · no write paths exist.

---

## Sprint 8 · Reporting & attribution ⚠️ *needs design pass*
**Goal:** workshop health & bottleneck attribution — see [[Event log]]. **Design pass first.**
**Exit:** a manager dashboard + an owner mobile health summary.

- [ ] **S8.1** Design pass: which reports (time-in-stage, time-blocked-by-role, time-to-acknowledge,
      workshop health). *(Candidate from 2026-07-12 timeline talk: per-job **parallel-lanes view** —
      stage/blocker/crew lanes on a proportional time axis, "where did the time go?" Same tracker
      rows as `Job#timeline`, purely a second rendering — no data work needed.)*
- [ ] **S8.2** Scopes/queries per metric — **queries, not tables** ([[Architecture laws]] #3).
- [ ] **S8.3** Manager dashboard (PC); owner mobile health summary ([[Tech stack]] device posture).
      *(2026-08-27: these are **reporting screens of their own**, not the Board and not a reopening
      of the one-board ruling — they are where role-sensitive information belongs, per the Board's
      content rule in [[Design system]] §L1.)*
- [ ] **S8.4** Tests: each metric query is correct against seed data.

## Related
- [[Roadmap]] · [[M1-F1 Status flow and transitions]] · [[Data model]] · [[Intake]] ·
  [[Architecture laws]] · [[Product gaps]] · [[ADR-012 Intake-Job two-level aggregate]] ·
  [[ADR-013 The door decomposed]] · [[ADR-014 Jobsheet is a fixed product-defined inspection]] ·
  [[ADR-015 Jobsheet answers are rows against a frozen question set]] ·
  [[Inspection jobsheet — design brief]]
