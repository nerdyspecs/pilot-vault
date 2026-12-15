---
type: open-questions
module: M1
updated: 2026-12-15 (Code Sync via Vault Sync — added "job category storage": Job::CATEGORIES rides the `title` column, grounding unverified) · prior: 2026-11-26 (single-vs-multiple assignees reversed — multi-technician crews with a `lead` flag shipped; prior: 2026-08-14 (R5 + blocker taxonomy re-pointed at the Intake/Job split — ADR-012))
---
# Module 1 — Open questions
Feature-level questions to resolve during feature design. These are **not** architecture
decisions — they're details of how a feature behaves.

- **Owner notification channel** — v1: generate a **copy-paste message** the service advisor sends
  manually (whichever channel is free/available). WhatsApp Business API vs email automation is
  **deferred — circle back later**; decide during the **intake feature** design.
- **Single vs multiple assignees** — ✅ resolved *(re-ruled 2026-07-16, supersedes the earlier
  "one `primary` + optional helpers" answer)*: v1 is **single technician per job, no flag at all** —
  S2.6 shipped the crew-membership model without the column. *(⚠ vocabulary: written as
  "mechanic"/`JobMechanic`; renamed **technician**/`JobTechnician` 2026-07-17 — code uses
  technician throughout. Same rename banner as [[M1-F1 Status flow and transitions]].)*
  When helpers arrive the flag lands as **`lead`**
  (not `primary` — naming settled to avoid re-litigation). See [[Deferred decisions]] (crew entry) +
  [[M1-F1 Status flow and transitions]] Settled 2026-07-16.
  *(⚠ **2026-11-26 — helpers arrived; this answer is reversed.** A job now holds several
  technicians, one flagged `lead` (`27fcaf7` the column, `0d1d213` the door). The flag landed under
  the predicted name, on `job_technicians` membership rows, with a partial unique index enforcing
  one lead per job and automatic promotion of the earliest-joined when a lead leaves. So "single
  technician per job, no flag at all" described v1 only up to this build. The **removal rule**
  changed with it — see [[M1-F1 Status flow and transitions]].)*
- **One active job per vehicle** — ✅ resolved 2026-07-15 ([[Risk ledger]] R5, commit `2c5ca91`),
  **the other way from the old leaning**: active = per-visit — the *original* shipped partial
  unique index was `jobs(vehicle_id) WHERE stage IN (0,1,2)` (registered/assigned/in_progress),
  so a Done or Delivered job did not block a new job. A follow-up job after Done was legal.
  *(⚠ 2026-08-14, [[ADR-012 Intake-Job two-level aggregate]]: the guard **moved and inverted**.
  It now lives on `intakes` — `index_intakes_one_open_per_vehicle WHERE status = 0` — and the
  ruling itself flipped meaning: a second **job** (repair) on a vehicle is now *legal and
  expected* — that's the split's whole point, parallel repairs on one visit — while a second
  **open intake** is the violation. See [[Risk ledger]] R5, [[Intake]].)*
- **Full attribute audit trail (e.g. paper_trail gem)** — leaning **later**; `JobStageTransition` + the jobsheet cover v1.
- **Blocker taxonomy** — ✅ resolved: no fixed taxonomy. `Blocker` is a **workshop-owned catalog**
  (`label`, `raised_by_role`, `cleared_by_role`); seed **"Hold For Payment"**. The workshop defines
  its own list rather than us guessing one. *(⚠ 2026-08-14, ADR-012: the catalog now also decides
  the **table** — `blocks: done` types are `JobBlocker`s, `blocks: delivered` types are
  `IntakeBlocker`s (a visit-level hold). Hold For Payment reseeds as the latter. See [[Blocker]].)*
- **Bootstrap onboarding** — ✅ superseded twice since this was written: signup creates the
  *person only*; "create workshop" is a post-signup act creating `Workshop` + `Ownership`
  ([[ADR-006 Ownership separate from Employment]]); crew joins via a fired invitation the
  invitee must accept ([[ADR-008 Crew joining requires acceptance]]). *(Stale text fixed
  2026-07-13 — it predated ADR-006 and was missed in both revision sweeps.)*

- **Job category storage** — `Job::CATEGORIES` (`maintenance` / `repair`) is kept in the `title`
  column "until it earns its own column". Flagged by Code Sync (2026-12-15) as a domain decision
  with no clear grounding in the vault: is the job-kind concept documented anywhere, and should it
  get its own column rather than riding `title`? Verify against [[Job]].

Broader **product-design** gaps (ETA, aging jobs, partial-adoption, floor access, photos, etc.) —
parked in [[Product gaps]] for a future review pass.
