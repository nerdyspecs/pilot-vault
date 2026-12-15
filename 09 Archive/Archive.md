---
type: index
updated: 2026-12-15 (Sessions 37–43 archived; prior: 2026-12-02 Sessions 30–36 archived; prior: 2026-08-14 Sessions 26–28 archived)
---
# Archive
Closed material that no longer needs reading each session — moved here to keep the live
docs focused on what's current. Nothing here is deleted or rewritten; it's relocated as-is.

## What belongs here
- **Closed sprint sections** from [[Sprint plan]] once ✅ closed/built and their exit
  criteria are met — the task checklist itself stops being load-bearing once the summary
  lives in the worklog and any real decisions are captured as ADRs.
- **Old worklog sessions** once they're several sprints back and no longer "recent context"
  for picking up work.

## What never comes here
- **ADRs** — permanent, binding, superseded only by dated footnotes in place. Archiving
  would break "supersede in place, never delete the reasoning history."
- **Deferred design / Open questions / Product gaps / Risk ledger** — these are open, not
  closed; they need reviewing at their stated trigger points, which is the opposite of this
  folder's purpose.
- **Rejected alternatives** — kept live on purpose, so a dead end isn't re-proposed.
- **Concepts notes** (Data model, Event log, etc.) — living reference docs describing the
  current shape of the system; they're updated in place, not sprint-scoped history.

## Index
- [[Sprint plan (Sprints 0-4, closed)]] — Sprints 0, 1, 2, 2.5, 3, 4 (setup, tenancy spine, job engine, cold-start intake, blockers, acknowledgement-as-visibility), moved 2026-07-21 (Sprint 3 added 2026-07-24; Sprint 4 added 2026-07-28)
- [[Worklog (Sessions 1-29)]] — Sessions 1–29 (vault/Rails setup through the tenant-spine collapse (ADR-010), Sprint 3 blockers, Sprint 4 acknowledgement-as-visibility, Sprint 4.5 aggregate design pass), moved 2026-07-21 (Sessions 12–25 added 2026-07-28; Sessions 26–28 added 2026-08-14; Session 29 added 2026-08-17)
- [[Worklog (Sessions 30-36)]] — Sessions 30–36 (Sprint 4.5 built + the ADR-013 split, the UI-surface map and feature-model naming, the Sprint 5/6 reorientation, the jobsheet reversal/decision/backend (ADR-014, ADR-015), and the whole-app UI design plan with the design system re-locked on Bootstrap), moved 2026-12-02
- [[Worklog (Sessions 37-43)]] — Sessions 37–43 (Sprint 5A's UI-build arc: Bootstrap→Sass pipeline ruled, the vault reorganized for the builder (Home, the cards, Workflows), UI rules 8–23 captured and ruled, the Board ruled one-board-for-everyone and named, Connor's UI PR re-sliced on primitives), moved 2026-12-15 — still-open at archival (topbar, `--sidebar-collapsed`) carried forward in the live worklog's archive pointer
