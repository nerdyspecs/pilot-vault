---
type: context
updated: 2026-11-26 (law 9 footnoted — a read-shaping query may sit in the controller, `225a6fa`; the law narrows, the inline view data-prep stays owed; prior: 2026-08-31 (Session 39 — renamed from *Design laws*; prior: 2026-08-14 law #7 restated, law #9 footnoted — ADR-013, the door decomposed))
---
# Architecture laws

> Renamed from *Design laws* on 2026-08-31 (Session 39). These laws are **software-architecture
> invariants** — tenancy, ONE DOOR, the thin User — and the old name collided with [[Design system]]
> and the screen notes, which are about design-as-UI. In this vault, "design" now means UI;
> architecture rules live here. Content unchanged.

Invariants — never violate. Adopted from the 2026-07-03 foundation session.
ADRs record *choices*; these are the *rules* every choice must obey.

1. **Roles live on EDGES, never on User.** User = thin login. No STI, no `account_type`, no subclasses.
2. **Tenancy is a property of the QUERY, not the table.** One shared DB, `workshop_id` column.
   Never query a tenant table bare — always through `Current.workshop`. `Job.all` unscoped = the leak.
3. **Dashboards are queries, not tables.** New viewpoint = new scope, never new model.
4. **Vehicles always belong to a Customer.** Users/Companies never own vehicles directly —
   in v2 they *claim* customer records.
5. **Every v2 feature must be ADDITIVE.** No migration may rewrite or move v1 rows.
6. **Jobs never move between tenants.** A visit is never reopened or re-tenanted — **new visit = new
   Intake** (with its own Jobs). *(2026-08-03, [[ADR-012 Intake-Job two-level aggregate]]: "new visit
   = new Job row" was the one-job-per-visit wording; the visit is now the **Intake**, a repair is a
   **Job** under it. A returning delivered car is a fresh Intake, never a mutated old one.)*
7. **ONE DOOR — per level.** All state changes for an aggregate go through its door: `JobActions`
   for a repair, `IntakeActions` for the visit. No scattered updates: nothing outside a door
   writes a stage, an intake status, a blocker, or a crew row. *(2026-08-14,
   [[ADR-013 The door decomposed]]: was "one service object" total — reversed once building it
   showed the two levels have genuinely different verb shapes. A door owns **moves only** now —
   creation is authoring ([[ADR-013 The door decomposed|CreateIntake/CreateJob]]), and
   authorization is checked at the controller boundary (`Permissions`), not inside the door.)*
8. **A Done job is immutable.** History is append-only — you never edit a finished job; corrections
   open a **new** job. Vehicle owners are read-only everywhere.
9. **Calculations live in the model layer.** Business logic and derived values belong on models
   (or POROs like `JobActions`), never in controllers or views — so they are unit-testable in
   isolation and consistent everywhere they're reused. Controllers stay thin; a calculation you
   can't call without a request is in the wrong place. *(Added 2026-07-08; underpins the
   model-unit-test-first strategy — see [[Sprint plan]] conventions.)*
   *(2026-07-13: reaffirmed — a separate action class is justified only when cross-model
   orchestration, shared permission rules, and a mandatory audit log co-occur (e.g.
   `JobActions`); single-aggregate commands stay on the model as bang methods. A `WorkshopActions`
   layer was considered and rejected — see worklog Session 13.)*
   *(2026-08-14, [[ADR-013 The door decomposed]]: "shared permission rules" no longer justifies a
   door — that moved to `Permissions`. What still uniquely justifies one is cross-model
   orchestration plus the mandatory audit log.)*
   *(⚠ 2026-11-26, builder ruling at build — **a read-shaping query may live in the controller.**
   The job page's `HISTORY_AXES` constant and its per-kind history query moved from `Job` to
   `JobsController` (`225a6fa`), the partial taking `axes`/`axis`/`records` as locals. The session
   building it argued to keep them on the model, citing this law; the builder chose the controller.
   **Narrows the law, does not reverse it**: what belongs on the model is a *calculation* — a
   derived value reused across callers and unit-testable alone. Choosing which slice of history a
   tab displays is request-shaped presentation with exactly one caller, so "a calculation you can't
   call without a request" does not bite. Business logic, derived values, and anything a second
   caller would need still belong on the model. **Still outstanding against this law:**
   `stage_since` and `pending_handoffs` are computed inline in `jobs/show.html.slim` — in a *view*,
   which the law names explicitly — recorded as owed, not sanctioned.)*

## Related
- [[Decisions]] · [[Rejected alternatives]] · [[ADR-004 Multi-tenant foundation]] · [[ADR-005 Acknowledged handoffs in V1]]
