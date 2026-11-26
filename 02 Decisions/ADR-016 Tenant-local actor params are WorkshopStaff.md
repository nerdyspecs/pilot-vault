---
id: ADR-016
type: decision
status: accepted
date: 2026-11-14
supersedes: parts of ADR-010 (the "acting_user: params stay" consequence) + ADR-013 (§2 actor-resolution model)
superseded_by:
---
# ADR-016 — Tenant-local actor params are WorkshopStaff, not User

From the 2026-11-14 build (wiring technician assignment into the check-in / intake flow). The
schema has pointed every tenant-local actor and holding column at `WorkshopStaff` since
[[ADR-010 WorkshopStaff supersedes the edge split]] §4 (composite `(actor_id, workshop_id)` FK).
But the Ruby service/door *parameters* still carried the global `User` and re-resolved it to the
tenant row inside each verb — a seam that was load-bearing only while the door still authorized,
and became a vestige once [[ADR-013 The door decomposed]] moved authorization to
`Permissions`/controllers. This aligns the parameter layer to the schema: inside a workshop
boundary, the actor is staff.

## Decision

1. **Every service/door parameter naming a person acting within a workshop is a `WorkshopStaff`.**
   Both the **actor** (`acting_user:` → `acting_staff:`) and the **target** (`technician:` is a
   `WorkshopStaff`, not a `User`). Reads already hand back staff (`current_technician`); writes
   now take it too — the User/staff asymmetry at the boundary is gone.

2. **`User → WorkshopStaff` resolution happens once, at the controller gate.** Controllers
   already hold `Current.workshop_staff` (set per request, RLS-policed), so they pass it into
   services/doors and nothing downstream re-resolves. Non-request callers (seeds, tests, console)
   resolve their own staff — `Current.workshop_staff` after a `switch!`, or `WorkshopStaff.find_by`.

3. **Target-validation stays on the door** ([[ADR-013 The door decomposed]] §2 preserved).
   `ensure_active_technician!` still guards the move's own legality — it now checks the staff
   argument directly (`technician.technician?` + a `workshop_id` match) instead of a
   `User → find_by` lookup.

## Why

- **It generalizes to the multi-org future.** ADR-010's v2 note reuses the pattern as
  `OrganisationAffiliation` → `CompanyStaff`/`CompanyStaffRole`. A uniform "the actor is the
  tenant-local staff" param contract means company-scoped operations speak `CompanyStaff` the
  same way workshop ops speak `WorkshopStaff` — no second `User → *Staff` laundering to invent
  per org type.
- **The schema already decided this.** Every actor/holder column is `workshop_staff` with a
  composite FK (verified 2026-11-14: the only `users` FKs left are the `workshop_staff` bridge and
  pre-acceptance `invitations`). Carrying `User` in the params was the layer out of step, not the DB.
- **The resolution seam no longer earns its place at the door.** It existed so the door could
  authorize the person; ADR-013 moved that out. What remains is pure conversion — better done
  once at the boundary than re-run inside every verb. For the technician target it was worse than
  redundant: a role/staff row downcast to `User` only to be upcast back to staff.

## Consequences

- **Doors:** `JobActions` and `IntakeActions` verbs take `acting_staff:` (a `WorkshopStaff`); the
  in-door `Permissions.staff!(acting_user, …)` resolve is dropped — the staff is stamped directly
  as `created_by`. `assign_technician!` / `remove_technician!` take a `WorkshopStaff` target.
- **Services:** `CreateIntake` / `CreateJob` take `acting_staff:`.
- **Controllers:** pass `Current.workshop_staff` instead of `current_user`.
- **Tests / seeds:** resolve and pass staff.
- **No schema change, no migration, no data touch** — storage was already staff.
- The [[ADR-013 The door decomposed]] invariant — *a door verb is reached only from a gated
  controller action, or from another door verb* — is what keeps gate-time resolution safe: the
  place that authorizes is the place that resolves.

### Accepted trade-offs
- `Permissions.staff!` keeps its role at the controller boundary (resolve + authorize into the
  `WorkshopStaff`); it just no longer runs inside leaf verbs. "Who may act" stays one home.
- Non-request callers carry a little more ceremony (resolve staff before calling a door). Fair —
  they are mimicking a request that would have done exactly that at its gate.

## Related
- [[ADR-010 WorkshopStaff supersedes the edge split]] (param clause superseded) ·
  [[ADR-013 The door decomposed]] (§2 revised, target-validation preserved) ·
  [[ADR-004 Multi-tenant foundation]] · [[Architecture laws]] · [[Event log]]
