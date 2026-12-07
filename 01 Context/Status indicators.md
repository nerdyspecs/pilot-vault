---
type: context
created: 2026-12-07
updated: 2026-12-07 (Session 52 — status-indicator standard set with the builder over a long design discussion: momentum tones, taxonomy, the mapping lives in the view not the model, generalize-on-third; the generic refactor was deferred and the green-Idle regression fixed in the app)
---
# Status indicators — the badge standard

> The design single-source-of-truth is [[Design system]]; this note is the standing
> standard for **one primitive — the status pill** — and governs every "badge" across the
> product. Set with the builder in Session 52.

## Scope
One read-only pill showing the current state of a single object — a job's stage, an intake's
status, a vehicle's occupancy (see [[ADR-012 Intake-Job two-level aggregate]]). This is the
only "badge" primitive we have.

## Taxonomy — name it right
Three things get called "badge"; keep them distinct:
- **Status indicator** (this) — the current state of one object. Read-only. ~all of ours.
- **Tag / chip** — user-created labels, categories, filters; often interactive/removable.
  We are deliberately **not** building this (no user-customisable status).
- **Notification badge** — a count or dot. Not in use.

## Guiding principle — colour tracks momentum, not exceptions
This is a shop-floor momentum board, not an alarm panel. It should **reward progress**:
work in flight and wins get colour; waiting or settled states stay calm. A stuck job is
noticeable precisely because it is the one *not* lit up — so we need no alarm colour for it.
(This was the builder's call, reversing an earlier "colour marks the exception" framing.)

## The three tones
| Tone | Means | States |
|---|---|---|
| **Active** (loud, brightest — `--bay-blue`) | work happening — the glow | in progress; an open intake |
| **Positive** (green — `--green` / `--green-subtle`) | a win / finished | done, delivered, ready for collection |
| **Quiet** (grey) | waiting or settled, no action | unassigned, assigned, cancelled |

Two, max three tones — on purpose. The number falls out of distinct *meaning*, not a target.

## Rules
- **The label carries the meaning; colour is only an accelerant.** Never colour alone — WCAG
  1.4.1; every mature design system requires this (see [[UI rules]]). The word "Cancelled" is
  the truth; the colour just speeds the scan.
- **Read-only.** A status indicator is never an action.
- **Consistent everywhere.** The same state looks identical on every screen — that consistency
  *is* the value. (The "Idle went green" bug was a consistency break, nothing else.)
- **Danger is a different axis, not a tone.** There is no error/failure state in our status
  enums, so no red tone. When we need to flag *blocked / held / overdue*, it is a **separate**
  attention indicator sitting next to the status — never crammed into the pill. A job can be
  "in progress" *and* blocked; one pill cannot say both.

## Where the state → tone mapping lives
- It is a **product decision** (done is always "positive"), so it must be single-sourced and
  consistent.
- It is a **presentation decision**, so it lives in the **view layer, never the model.** The
  model exposes its state (data); it must not know a colour. (This is the hard line the builder
  drew — it is why we rejected a `status_tone` method on the model.)
- Shape, when it is finally built: **one dumb shared renderer** (knows the tones, no domain) +
  **per-model mapping kept local** to that model (inline for one or two sites; a small
  per-model `_status` partial when reused a lot). Never a shared helper that accrues a method
  per model — that is the dumping ground we explicitly avoided.

## When to generalise
**Generalise on the third real instance, not the first.** As of this note there are roughly
one-and-a-half consumers (Job stages, Intake status, an ad-hoc vehicle "in shop / idle"). That
is not enough to know the right abstraction, so the generic status-pill system is **deferred**
until a real third consumer forces the shape — most likely quotation statuses
([[ADR-017 Parts, quotations and invoices]]). Until then the existing `.stage-*` classes stay.
The design here is the decision; the code waits for the need.

## Decisions log
- Done badge is soft green (`--green` / `--green-subtle` tokens added). Committed in the app.
- "Idle" pills repointed off `.stage-done` to a grey class after green leaked onto them.
- Generic `.status-*` + helper/partial system: designed in full, then **shelved** (see
  *When to generalise*).
- Known pre-existing app bug: a *delivered* intake renders an unstyled badge (`stage-delivered`
  has no CSS rule). One-line fix (map delivered → `done`) when next touched.
