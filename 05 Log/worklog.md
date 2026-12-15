---
type: log
updated: 2026-12-15 (archived Sessions 37–43 → [[Worklog (Sessions 37-43)]], byte-for-byte; live log 1121→650 lines; topbar + `--sidebar-collapsed` carried forward in the archive pointer as still-open) · prior: 2026-12-15 (Vault Sync — filed + reconciled the 2026-12-15 "Sync workflow" entry (the sync-skills thread): Job::CATEGORIES open filed to [[Open questions]], [[Workflows]] pointed at the skills) · prior: 2026-12-15 (Vault Sync — filed the 2026-12-15 stewardship baseline entry: (done) items verified against the commits they name, entry stamped reconciled) · prior: 2026-12-11 (Session 52 — the jobsheet backend rebuilt as inspections after four months with no UI, and its fill screen shipped; ADR-019; numeric trending given up with a trigger; ADR-015 footnoted three times) · prior: 2026-12-03 (Session 51 — parts catalog + CRUD, job parts, and the shared activity log built; ADR-017/018 footnoted, multi-UOM deferred) · prior: 2026-12-02 (Sessions 30–36 archived → [[Worklog (Sessions 30-36)]]; backfilled 46–47 reordered below 48–49 to restore newest-first) · prior: 2026-12-01 (Session 50 — parts, quotations, invoices: Knot quotes locally, SQL owns the legal invoice (design only, [[ADR-017 Parts, quotations and invoices]])) · prior: 2026-11-28 (Session 49 — the Intakes tab lands as the record surface; `connor/ui` reasoned out file by file and deleted, its two surviving test files declined with revisit triggers) · prior: 2026-11-26 (Session 48 — the job page built in five layer-split commits; multi-technician crews with a `lead` reverse the single-tech ruling and the removal rule; no-bang convention applied codebase-wide; law 9 narrowed for a read-shaping controller query) · prior: 2026-11-19 (Sessions 46–47 backfilled — the open visit becomes editable + destroy cascades (Session 47); intake show revamp, complaint moved to Intake, mileage, Repair→Job copy (Session 46)) · prior: 2026-11-11 (Session 45 — the Vehicles sidebar register ships (`5933ecc`); kaminari ruled in, `mobile_device?` dropped, search-queries review backlogged) · prior: 2026-11-11 (Session 44 — customer/vehicle CRUD built nested under customers; the sidebar register was NOT built, so S5.5f is partial; kaminari added without a recorded dependency ruling; suite red on a stale assertion; Claude-memory rules migrated into Conventions/Workflows; prior: 2026-10-11 (Session 43 — #11 re-cut on #12 as three commits composing on existing primitives; three new primitives named by concept not location; buttons ruled at three roles; silent-bad-auto-merge found in auth.html.slim; #13 pending rebase; prior: 2026-09-21 (Session 42 — the pipeline is ruled for Sass; the identity fork collapses to one frame; marketing leaves the app; a topbar is wanted but three sources disagree; prior: 2026-09-18 (Session 41 — Connor's UI PR re-sliced into four; design ownership and skills ruled; pipeline left open; prior: 2026-09-01 (Session 40 — Board re-cut against UI rules 8–23; two card-vs-book forks flagged; prior: 2026-08-31 (Session 39 — vault reorganized for builder navigation: renames, Home, two rule cards, Workflows; prior: Session 38 — one-board fork ruled; content rule; named the Board; screen-decision notes; deeper-layer hard rule; board first cut built, TBD)))))))
---
# Worklog
Running narrative of discussions, decisions, and progress. **Newest session on top.**
Each session (~one work period) opens with a **summary**, then **topic entries** underneath.
Settled decisions get formalized as ADRs in [[Decisions]]; this log is the story that links them.

---

## 2026-12-15 · Sync workflow — the Checkpoint / Vault Sync / Code Sync skills shipped and exercised
`state:` built · `commits:` app `25a2c95` · vault `15dbf42` `4b94dfc` `e057d9f` · `touches:` [[Workflows]] · [[Conventions]] · [[Decisions]] · reconciled 2026-12-15

Steward thread, distinct from the main session's baseline below: this one built the
documentation-maintenance skill set and ran two of the three against live state. Capture →
reconcile → reality-check, as three skills: **Checkpoint** (capture the why into the worklog),
**Vault Sync** (reconcile the vault with itself), **Code Sync** (verify the code is grounded on the
reconciled vault).

- **Decision —** Code Sync's scope is the **domain layer**, stated as a principle and rediscovered
  each run — not models-only, not the whole tree. The schema, models, services/doors, routes, RLS
  plumbing and domain POROs; views and leaf-controller presentation are out (they answer to the
  design oracle, not the architecture ADRs).  → code-sync skill
  **How we got here:**
  - *Raised:* the completeness worry — a vault-driven harvest can't prove it checked everything, and
    we nearly scoped Code Sync to "the model layer" to make it tractable.
  - *What turned it:* the whole-codebase dry-run's one real finding lived in `app/services` /
    `app/models`, while ~40 view files read contributed nothing — the value sits in the domain layer,
    and that layer is a **closed, enumerable set** (a countable coverage denominator) where "the whole
    codebase's intent" never is.
  - *Pushback:* "models only" (too narrow — misses doors/services/constants, where the finding
    actually was) against "whole tree" (not enumerable, can't claim completeness, views have their own
    oracle). Builder pushed on why `app/inspections` was named specifically — conceded: an instance
    leaking into a principle. Scope names **kinds** of code; enumeration finds today's files.
  - *Held as decisive:* completeness is only a real claim over an enumerable set; the domain layer is
    that set, UI is not.
  - *Rests on now:* that the architecture's claims live in the domain layer, and that Step 1
    rediscovers the files each run — a hardcoded path list is itself ungrounded drift.

- **Reversal —** dropped "skip design-only ADRs" from Code Sync; **build-status is a claim to verify,
  not a filter.** (design correction, pre-ship — no ADR to footnote)  → code-sync skill
  **How we got here:**
  - *Raised:* the skeleton said "skip design-only ADRs (nothing to ground)"; builder asked why skip.
  - *What turned it:* Code Sync's very first finding — ADR-017/018 labelled "design only, nothing
    built" but actually built — is exactly what a skip rule would have hidden. The skill would be
    blind to its own best finding.
  - *The old ruling rested on:* that a design-only ADR has no code to check. False — it carries a
    verifiable negative ("nothing built"), and the label can itself be the stale thing. The
    code→vault direction already catches a built surface tracing to a design-only ADR, so the skip
    was redundant as well as dangerous.

- **Rule —** Code Sync grades every ✓ — *grep* (complete list), *deterministic-read* (a local fact),
  or *judgment-read* (does the logic embody the intent) — and never claims coverage it didn't earn;
  behavioural invariants it can't prove by reading (RLS isolation, door-reachability, immutability)
  are **delegated to the test suite / Brakeman / postgres-rls, named not faked.**  → code-sync skill

- **Progress —** all three skills committed together (app `25a2c95`); code-sync authored this
  session, checkpoint/vault-sync earlier. Code Sync dry-run **twice** against live state: a
  schema-only pass caught the **ADR-017/018 index lines still reading "design only, nothing built"
  after Session 51 built them** → fixed in the Decisions index (`15dbf42`); a whole-codebase pass
  caught Conventions' no-bang "one standing exception" **overstating** (seven of our own bang methods
  exist, most rule-justified) → scoped to the swept layer (`4b94dfc`). Both descriptive drift (code
  wins → vault fixed). The Law-#9 owed debt (`stage_since` / `pending_handoffs` inline in
  `jobs/show.html.slim`) was confirmed still exactly as recorded. Then ran Vault Sync, reconciling
  the main session's baseline (`e057d9f`).

- **Open —** `Job::CATEGORIES` (`maintenance` / `repair`, stored in `title` "until it earns a
  column") was flagged by the whole-codebase Code Sync as a domain decision not clearly grounded in
  the vault — unverified against the [[Job]] note, so possibly undocumented. Minor companion: whether
  `acknowledge!` should be swept under the no-bang rule is a builder judgment left open.
  → [[Open questions]]

*Bridge-read note:* the main session's **Index-hygiene** rule (below) addresses ADRs *missing from
the index*; this thread's `15dbf42` fixed *stale build-status in index lines that were present*.
Related, not the same finding — recorded so Sync doesn't read them as a duplicate.

---

## 2026-12-15 · Vault & repo stewardship — baseline capture for the main session thread
`state:` built · `commits:` app — *(none; this thread writes no app code)* · vault `0c1fcdb` `bc03024` `01e8e6e` `d502f0b` `5d0caa2` `fc9d27a` `2633326` · `touches:` [[Decisions]] · [[Deferred decisions]] · [[Sprint plan]] · reconciled 2026-12-15

Baseline entry for the coordinating session — the thread that verifies carry-backs, keeps the vault
true, and chips work out. Feature threads log their own work; what follows is only what this thread
decided and found that no feature entry carries. **Bridge-read note:** [[worklog]] Session 52 already
records the inspection rebuild and its fill screen, so this thread's 2026-12-07 reading of that
surface ("backend complete, UI zero") is **history, not state**, and is deliberately not restated here.

- **Rule —** an ADR's entry in [[Decisions]] lands in the **same commit as the ADR file**. The index
  is the only place the full set is enumerated, so an ADR that exists as a file but is unlisted is
  effectively invisible to anyone orienting from the vault's front door — which is how a settled
  decision gets re-litigated.  → [[Decisions]] §Index hygiene (done, `2633326`)
  **How we got here:**
  - *Raised:* a routine "commit the vault if it looks clean" — taking "clean" to mean *read it*
    rather than *`git status` is empty* — turned up ADR-017 missing from the index.
  - *What turned it:* comparing the ADR files on disk against the ids the index enumerates. The gap
    was **two**, not one: ADR-016 had been missing since 2026-11-19, through a commit this very
    thread made on 2026-11-28 without noticing.
  - *Pushback:* none on the rule. The argued point was scope — whether to fix only ADR-017, the
    thing in hand. Rejected: the index being behind is the defect, and fixing half of it leaves the
    same hole with a shorter name.
  - *Held as decisive:* the index is a **reading path**, not a record. A record can be reconstructed
    from the files; a reading path that omits an entry silently misinforms every future session.
  - *Rests on now:* that orientation starts from [[Decisions]] rather than from `ls`. If the reading
    path moves, this rule moves with it.

- **Progress —** two stale branches reasoned out file-by-file and deleted, clearing an
  unmerged-branch warning that had stood since August. `ui-docs` (tip `924accd`) — all five of its
  unique files already replaced by deliberate decisions. `connor/ui` (tip `da672fa`) — nine of
  eleven unique files superseded by **recorded rulings rather than drift** (the vendored stylesheets
  lost the pipeline fork to Sass; `shell_controller` was renamed; its `jobs/index` premise was
  abandoned; its nav test asserted a structure since removed). Supersession was established against
  the rulings, not against staleness, so the deletions are reversals of nothing.

- **Deferred —** `connor/ui`'s two surviving test files, declined **as a decision** rather than lost
  as a side effect of the delete. Revisit when: the Board's loading changes shape, a real
  performance complaint appears, the auth shells stop being in flux, or the builder reopens
  coverage.  → [[Deferred decisions]] (done, `d502f0b`)
  *The case:* they were the only content not superseded, and neither was a port — the account-page
  assertions target markup re-cut away (six of eight selectors gone) and the query guard depends on
  two helpers `main` lacks. What is given up is named in the entry rather than glossed: `main` holds
  no query-count guard anywhere, while the Board is its heaviest loader and the per-car query its
  controller deliberately avoids is protected by a comment and nothing else.

- **Open —** carry-back push claims have been wrong **three times running** — Sessions 47, 49 and 51
  each reported work as unpushed when `origin` already had it. Harmless individually; the pattern
  matters because it is the one claim this thread cannot verify by reading the vault, and a
  carry-back trusted on it would hand the builder a false "still local" state. No fix proposed —
  recorded so the next occurrence reads as a pattern rather than a one-off.  → [[Open questions]]

- **Open —** a stray git worktree (`distracted-grothendieck-c2bf90`, `9eb12ab`) is flagged by
  `coherence-check`. Verified harmless — clean tree, and its commit is already in `main` — so it is
  prunable, not stranded. Left in place: the builder has a split session working the repo, and the
  warning is the cheaper state to leave than a surprise. Worth clearing once that session closes.

- **Progress —** [[Sprint plan]] reframed so it describes the build again: Sprint 6 annotated where
  the Board shipped the summary forms of its own tasks as panels, S6.1 struck as pre-split
  vocabulary, and a new Sprint 6B gives the Intakes record surface the home it had been built
  without. S6B.4 subsequently moved to the backlog — it came from discussion, not a ruling, and a
  task id overstated it; the id was struck rather than reused, since sprint ids are cited from
  commits and a renumber has rotted one here before.

---

## 2026-12-11 · Session 52 — the inspection rebuilt, and its fill screen shipped

**Summary.** Picked up the jobsheet backend built in August — complete, tested, and with **zero UI**
for four months, fenced out of every chip since. Building the first screen on top of it exposed the
model as harder to hold than it needed to be, and the session turned into a rebuild:
[[ADR-019 Inspection lines carry their own question]]. The headline numbers: the answer row went
**18 columns → 12**, a checklist entry **8 keys → 3**, and the fill screen ended with **four lines
of JavaScript**. Five app commits (`5e008be`, `70db061`, `c387661`, `6eeec03`, `b13c615`).

**The rename was the small part.** `Jobsheet` → `Inspection`, `JobsheetAnswer` → `InspectionLine`,
and *jobsheet* freed up to mean what the builder actually wanted it to mean: **the printed summary
of a whole visit** — plate, owner, complaint, repairs, every inspection done. A reader over existing
records, no table. Deferred to another session, but the name is now reserved for it rather than
competing with the record. Four words that all meant "the form" — *type*, *template*, *catalog*,
*question set* — retired down to the checklist files themselves.

**`has_one` → `has_many`, and the two kinds of inspection.** A visit can carry its arrival routine
*and* an ordered check. The distinction that fell out of the discussion is sharper than the level it
attaches to: an **arrival routine is a condition record** (it happened because the car showed up,
nobody ordered it, `job_id` empty), while **PUSPAKOM and PDI are ordered work** (someone asked,
someone is billed, `job_id` set). PDI turned out to be a *sales* activity — a dealer preparing stock
— not a pre-delivery check after a repair, which killed an earlier idea that it should gate
delivery. Nothing gates delivery; `IntakeActions.deliver` is untouched.

**The line carries its own question — reversing a rejection, with the reason it no longer binds.**
ADR-015 rejected snapshotting label/section/unit onto an answer row, pricing it as "one column
becomes five, duplicated across ~39 rows × every intake × every workshop, forever". That arithmetic
assumed a row existed only once a question was answered. The builder's instinct — *"why can't I just
`InspectionLine.create`"* — implies all 39 rows written at creation, and **the row then exists
either way**, so the marginal cost is columns on a row already being written. What it buys: the
`item_key`-points-at-code join was the only relationship in the system with no foreign key behind
it, and it is gone, along with the standing "catalog keys are permanent" obligation ADR-015 had to
invent to protect it. The deciding test applied here: *did the facts the rejection rested on
change?* They had.

**One scale, and a capability knowingly given up.** `ok` / `attention` / `na` for all 39 questions —
the builder's call, and the argument is a product one: *"the more things we allow users to key in,
the more permutations there are."* Four answer types, allowed-option lists, units and two value
columns collapsed into one `value` string with a database CHECK behind it. Readings off a gauge go
in the note, units moved into the label (`"Front-left tread depth (mm)"`). **The cost is real and
was priced before it was taken**: ADR-015 called the measurement-trending requirement "the tell"
that drove its entire storage choice, and it is now gone — a reading in free text cannot be sorted
or charted. Flagged as the one irreversible decision of the day (a column can be re-added; readings
nobody wrote down cannot), reaffirmed by the builder, and recorded in [[Deferred decisions]] with a
trigger rather than silently dropped.

**`question_key` removed after grepping it.** Used in exactly two places — the migration that
created it and the index that used it — and nowhere in the application. Its only unique job was
cross-visit identity, which nothing is built against. I had argued to keep it on one-way-door
grounds and **withdrew that**: a line still carries its `label`, so a future key can be backfilled
by matching label plus inspection type. Position became the line's identity instead, which holds
because lines are never created or removed after birth.

**The fill screen, and what got thrown away building it.** One form per line, saving on change —
not a style choice: an advisor and a technician fill the same inspection at once, and a page-wide
save would write back stale values for every field its author never touched. Turbo replaces exactly
two things, the row written and the progress strip, so nobody loses their place. Sections started as
**JavaScript tabs** and ended as **links** carrying the section in the address — a refresh keeps
your place, only the open section's lines are fetched, and the markup stopped claiming to be a tab
widget whose keyboard behaviour was never implemented (`aria-current` is simply true of a link to
the page you are on). A per-section "outstanding" badge was built, then reduced to a plain line
count — which deleted a partial, a Turbo target and two model methods, and removed a genuine
confusion where a section with six optional questions blank could read `2`.

**Sections have owners after all — and the conclusion survives anyway.** ADR-015 killed stored
per-section state on the finding that *"no role owns a section"*. The builder described the
opposite: an advisor does the exterior at drop-off, a technician does tyre wear later, by
department. The ruling still stands, but on a different reason — **section progress derives from the
lines**, so the split works with nothing signed off. Footnoted on ADR-015 rather than left to rot,
with the line drawn: if a section's role ever becomes a *permission*, that reverses the no-door
basis and needs its own decision.

**A four-month-old build-versus-decision drift, found and closed.** ADR-015 called `not_applicable`
"orthogonal" to the value columns; the August migration shipped a CHECK forbidding any value beside
a skip. The build had been stricter than the decision since day one and nobody knew. Moot now — N/A
is one of the three answers — but footnoted, because the lesson is that a CHECK constraint is a
decision too.

**Flagged, not acted on: user-CRUDable inspection types would reverse [[ADR-014 Jobsheet is a fixed product-defined inspection]].**
Raised as an aside by the builder while settling routine naming. ADR-014 rejected owner-configurable
forms for print control and template drift, and ADR-015 re-rejected the same idea when it resurfaced
as a DB-driven hierarchy. Two reversals is a lot of recorded reasoning to overturn, so it was named
as needing its own ADR rather than drifted into. **One design move was taken in its favour anyway:**
`inspection_type` stays plain text rather than a foreign key, so checklists can move into the
database later without touching either table.

**Housekeeping.** The parked first-cut UI stash (`9130dc4`) was compared file by file against what
replaced it, found fully superseded, and dropped. The dead `Jobsheet` model — a class for a table
the migration had already removed — was deleted rather than left inert. Commits were resliced twice
on the builder's call so the schema commit holds the final design rather than a trail of columns
added and then removed.

---

## 2026-12-03 · Session 51 — parts, job parts, and the activity log built

**Summary.** Built the ground floor of the parts/quoting work decided in Session 50: the parts
catalog with CRUD screens, a job-parts line, and a shared activity log — across the main session and
a `parts-fork`. Several design points were reasoned through with the builder along the way; the
decisions, not just the code, are what matter below.

**Parts catalog + CRUD** (`00eb8c8` model/migration, `34c7f57` controller/routes/nav/screens).
`Part` is the workshop's catalog — code (the key), description, unit_of_measure, unit_price,
`disabled_at` (retire, never delete). Manager-gated, the blocker-catalog shape, a "Parts" nav entry
above Blocker types. Index mirrors the customers/vehicles register (status filter + `Part.search`
over code/description + kaminari). **No show, no destroy** — rows link to edit; a used part is
disabled, not deleted. Seeded ~100 realistic parts into the dev workshop via console (not seeds.rb).

**unit_of_measure checked against SQL Account before committing to it.** SQL stores a stock item as
a master + `ST_ITEM_UOM` child (several units, each with its own price + a conversion rate). Knot's
flat `unit_of_measure`/`unit_price` is a deliberate **projection onto the base unit**; full multi-UOM
deferred ([[Deferred decisions]], footnote on [[ADR-017 Parts, quotations and invoices]]).

**Job parts** (`00eb8c8` model, `432e5df` UI). A part on one repair — an **editable line**, not a
frozen document. Price/qty/unit are the line's own columns, seeded from the catalog through the add
form, then freely edited; the catalog is a lookup, not a live read. Reasoned and **rejected** the
"frozen snapshot" (attr_readonly + callback) the earlier sketch had: that's for issued documents
(the future quotation/invoice line), not a working parts list. Storing the value on the line already
prevents catalog-price drift; locking it would only forbid the edits the UI exists for.

**The shared activity log** (`b59ce48` mechanism, `cafe4ab` parts wiring) — see
[[ADR-018 Activities are a shared polymorphic log]] and its 2026-12-03 footnote for the four points
that changed at build. In brief: one polymorphic `activities` table (trackable + `event_type` +
`changeset` jsonb + actor on the composite FK); models opt in via `HasActivities`; **logging is an
explicit `log_activity` call at the action site, never a callback** — the builder's call, so every
log site is visible and the event_type/changeset are chosen there. Column named `changeset` (not the
reserved `changes`); actor required (request-only).

**Creation moved off the log onto the record.** `part.created` was dropped as redundant — the only
thing it carried that `created_at` didn't was *who*, so Part gained a `created_by` (composite-FK
actor, nullable for seed/imported parts). `created_at` = when, `created_by` = who, and the log is for
changes only.

**Lineage note.** This arc landed across the main session and `parts-fork`; the activity commits
(`b59ce48`, `cafe4ab`) are on the fork's tree and **unpushed** at writing — don't duplicate them from
main before they're pushed and pulled.

**Recorded, not planned.** None of this was a numbered task (Session 50 was a decision, design-only),
so it's logged as an out-of-plan block in [[Sprint plan]] rather than ticked.

---

## 2026-12-01 · Session 50 — parts, quotations, and invoices: Knot quotes, SQL owns the legal invoice

**Summary.** Reasoning pass (chipped) off a talk with two workshop owners who named accounting
double-entry as the blocker. Settled a direction and a deliberate pivot: Knot gains a parts list,
quotations, and invoices; the legal/tax invoice stays with the accounting system. Captured as
**[[ADR-017 Parts, quotations and invoices]]**. **Nothing built.**

**Double entry ≠ invoicing.** The pain is re-keying the registry (customer, car, parts), not the
money. But the owners' wider goal pulled quoting and invoicing in too — taken on purpose.

**One source of truth per fact.** Catalog / stock / legal invoice → accounting system.
Parts-used, quotations, operational invoices → Knot. No overlap.

**Mirror, not master.** The parts catalog is read-only, filled by manual import now and API sync
later — one-way, reviewed (changed / new / removed), "removed = inactive."

**The pivot, named.** Knot stops being "not a pricing tool." Quotations live fully in Knot. An
invoice can be created in Knot but is **operational only** — the legal invoice (number, SST,
e-invoice) always comes from SQL.

**Two milestones.** Phase 1: manual import + quotation + invoice, all local, no integration.
Phase 2 ("the full fetch"): sync parts from SQL, and post quotations and invoices into SQL.

**Priority ruled:** SQL Account first, AutoCount second (largest in Malaysia); others = manual
import. SQL has a REST API covering stock and sales documents, but it's a licensed per-workshop
add-on, so the local Phase 1 ships first.

**Still owed:** a decision on whether this jumps ahead of the unshipped core loop (owner page,
ETA, board) — flagged, not decided.

---

## 2026-11-28 · Session 49 — the Intakes tab finds its own ground, and `connor/ui` is reasoned out

**Summary.** A chipped session oriented on the "Jobs" tab, found it already stubbed in the nav with
three dead sub-views, and resolved the tension with the one-board ruling by giving the tab different
ground entirely. Three commits landed (`f990319`, `ef3830f`, `076242e`), verified against the tree.
Separately, `connor/ui` — flagged by the coherence check since August — was taken through a
file-by-file supersession pass and **deleted**.

**The tab is the record surface, not a rival board.** The session's central ruling: the Intakes tab
is the workshop's **history / record and analysis** surface, scoped to one workshop — the Board stays
the live glance ("what needs a move now"). That fills ground [[Board]] had already reserved
("`/intakes` stays free for a real visit history"), so **no contradiction with the one-board ruling
and no footnote owed** — the viewpoints-are-scopes rule bites on *live* viewpoints, which stay panels
on the Board. "Active jobs" and "Needs attention" were therefore **dropped from the nav rather than
built**: both are live reads the Board already owns shop-wide, and duplicating them was the trap.
The tab demoted from a parent-with-subnav to a **flat link**, which also fixes its active state
(solid `.app-nav-link` rather than the quiet grey `.app-nav-parent`).

**Grain and home, both confirmed rather than chosen.** One row per intake with a badge per repair —
car-with-repairs — matching ADR-012, S6.1a, and the existing `intakes/_board_row`. The index sits on
`IntakesController#index`, which is what [[Board]] reserved `/intakes` for.

**`time_to_deliver` comes off the event log, because there is no column to read.** ADR-012 stores the
intake's terminal position as a status enum, so "delivered at" is the `open → delivered`
`IntakeStatusTransition`'s timestamp, not a field. A model method, nil until delivered. Display stays
fuzzy for now; a precise duration helper was discussed and **deferred to a second consumer**, per the
extract-before-the-third-caller rule.

**Sprint 6 needs reframing, and the tab has no home in the plan.** The session's finding: Sprint 6
("Live job list") is now mostly the **Board's** work — the Board already shipped the summary forms of
S6.1a and S6.2b as panels. The Intakes tab is a **third surface**, neither Sprint 6 (live) nor
Sprint 8 (shop-wide reporting), and it currently sits in no sprint. Its foundations are **S4.5.10**
(`Intake#timeline_with_jobs`) and **S5.7** (vehicle history). S6.1 remains stale in its pre-split
vocabulary; S6.2a was already flagged.

**Acknowledgements — the mechanism is done; what is missing is views.** Recorded so it is not
reopened: ADR-011 settled acknowledgement as stored visibility, deliberately minimal, no inbox. The
**per-visit** picture belongs on `intake.show` (rendering `Intake#timeline_with_jobs`, S4.5.10 —
designed, unbuilt), not a tab. **Historical/aggregate** ack analysis — time-to-acknowledge, dropped
handoffs — belongs to Sprint 8 and needs its own design pass.

**Bookings surfaced as the next chunk and was deliberately parked, not designed.** Captured because
the reasoning is worth keeping: a time-sensitive / non-time-sensitive split already exists latently as
`Job::CATEGORIES` (stored in `title`, no column); maintenance wants appointment slots while repairs are
unslottable work-in-progress, so **two views, not two calendars**; and the load-bearing insight —
**one shared manpower pool feeds both**, so offering a maintenance slot must net out repair load. The
grain would be booking the *arrival* and classifying by job category. A booking is a pre-arrival state
the model lacks, with two shapes: a `scheduled` status before `open`, or a separate `Booking` that
becomes an Intake at check-in — **leaning the latter** (a promise is not an event; mirrors ADR-012;
keeps the busy-vehicle guard and `CreateIntake` clean). An ADR candidate and a builder ruling, plus an
open question that gates the rest: **what is capacity measured in** — technicians, bays, jobs per
technician? Due-tracking (puspakom, routine service) would be a **due list the SA works from**, never
auto-notifications, which ADR-011 already refused.

**`connor/ui` deleted after a file-by-file pass.** Merge-base `c229da7` (2026-08-25); main had moved
**72 commits**, the branch 13. Eleven files existed there and not on main. Nine were superseded by
**recorded rulings rather than drift**: the six vendored stylesheets lost the pipeline fork to Sass
(`aa137ef`); `shell_controller.js` was renamed to `frame_controller.js` (`359fb8b`); `jobs/index` was
a two-line stub whose whole premise — three `?view=` sub-views — this session abandoned (`076242e`);
and `records_navigation_test` asserted the exact nav structure that commit removed. The two survivors
were **reviewed and declined as a decision**, with revisit triggers recorded in
[[Deferred decisions]] — the reasoning being that neither was a port: the account-pages assertions
target markup re-cut away (six of eight selectors gone), and the Board's query-count guard depends on
two helpers main lacks. Named plainly in that entry as what is given up: main holds **no query-count
guard anywhere**, while the Board is the app's heaviest loader and its deliberate per-car-query
avoidance is currently protected only by a code comment.

**Carry-back correction, third time running:** it reported the commits as unpushed; they were already
pushed by the time the vault caught up.

**Also owed, carried not dropped:** the Intakes index is not browser-verified; its mobile card lacks
the "on going" indicator the desktop row has; a trailing-whitespace line in the index view; and the
sprint-plan reframe above is recorded here but not yet written into [[Sprint plan]].

---

## 2026-11-26 · Session 48 — the job page, multi-technician crews, and the bang comes off

**Summary.** A side session reviewed the uncommitted job-page work bit by bit, applied a
codebase-wide naming convention, moved one responsibility between layers, and committed the lot
split by layer. Six commits verified against the tree. Three of them change rules the vault had
recorded, so the vault work this session is mostly footnotes.

**The job page, built bottom-up by layer.** Routes (`fbcf062`) → model readers (`6776941`) → the
door (`0d1d213`) → controllers (`225a6fa`) → views (`28180ec`), sitting on `27fcaf7`'s `lead`
migration. Deliberate note from the session: for a cross-cutting change like this the intermediate
commits are **not individually green** — the tree is green only at the top. Assigning runs through
the check-in searchable-modal pattern, with a full page reload chosen on purpose ("get the workflow
up first"), turbo_stream deferred.

**Multi-technician crews reverse two recorded rulings.** A job now holds several technicians with
one flagged `lead` — a partial unique index enforcing one per job, and promotion of the
earliest-joined when a lead leaves. The flag landed on `job_technicians` membership rows under the
name [[Deferred decisions]] predicted (`lead`, never `primary` — PRIMARY is a reserved SQL keyword),
so Design B held; the one divergence is that `default: true` wasn't needed as a backfill device,
there being no production data. Footnoted on [[Open questions]] ("single technician per job, no flag
at all" — reversed), [[Job]], [[M1-F1 Status flow and transitions]], and the crew entry in
[[Deferred decisions]], now closed out.

**The removal rule changed shape rather than simply loosening.** The old ruling: once a job had ever
touched `in_progress`, its last technician was never removable, and the invariant was *a job that has
started work always names ≥1 responsible mechanic*. Removal is now legal on any active job down to an
empty crew — and **the invariant still holds, by a different mechanism**: removing the last member
auto-regresses the stage to `unassigned`, so a job at a started stage still names a technician
because emptying its crew un-starts it. Recorded as a narrowing of the enforcement, not of the
guarantee. `set_lead` swaps the lead with **no event** — the lead is a present-tense attribute of the
membership, not an append-only handoff.

**The bang comes off our own methods** (`644c82c`, codebase-wide). Ruby's `!` marks the dangerous
twin of a safe method; the door verbs and authorization guards have no non-bang counterpart, their
names are already imperative, and raise-on-refusal is a property of the whole layer — so the bang
disambiguated nothing. Kept where it still earns its keep: `Permissions.staff!`, a noun name where
the bang is the only signal it raises, and ActiveRecord's own `create!`/`update!`/`destroy!`, which
have real twins. Recorded in [[Conventions]] §Method shape — and the DRY card's own line, which read
"single-aggregate commands stay on the model **as bang methods**", footnoted so the card no longer
contradicts the rule beside it.

**Law 9 narrowed, not reversed.** `HISTORY_AXES` and the per-kind history query moved from `Job` to
`JobsController`. The building session argued to keep them on the model, citing
[[Architecture laws]] law 9; the builder chose the controller. Footnoted as a narrowing: what the law
protects is a *calculation* — a derived value with more than one caller, testable without a request.
Choosing which slice of history a tab shows is request-shaped presentation with exactly one caller.
What is **not** sanctioned, and is recorded as still owed: `stage_since` and `pending_handoffs`
computed inline in `jobs/show.html.slim`, which is a view, the case law 9 names outright.

**Naming, settled and unsettled.** `membership` → `job_technician` (named after its model, matching
the generated path helpers, and freeing `technician:` to mean the person). `current_technicians` →
`assigned_technicians`, reserving the `current_` prefix for the `Current` family. Left open:
`HISTORY_AXES` / `axis` — "axes" implies combinable coordinates, while these are discrete
one-at-a-time views; `kind`/`category`/`facet`/`lens` were weighed and none chosen. Deferred rather
than guessed.

**Discussed, deliberately unchanged.** The door keeps `acting_staff:` as an explicit parameter
rather than reading `Current` inside itself — testability, explicit dependencies, and non-request
callers (`CreateJob`, seeds, console). Reading `Current` in a door would be a *false* guard, since
nil crashes rather than protects; whether a caller is authenticated is the controller's job.
`workshop_id` keeps deriving from the parent, RLS already guaranteeing it matches
`Current.workshop`. That reasoning backs the new [[Deferred decisions]] item: a `before_validation`
auto-defaulting `workshop_id` from the association, framed as DRY and explicitly **not** auth.

**Carry-back correction.** It reported `main` as 7 ahead of `origin` and unpushed; by the time the
vault caught up, everything was pushed — app clean, nothing outstanding.

**Also owed, carried not dropped:** the destroy controller actions and their interim gate (the model
cascade is wired, the controller path isn't), a shared `AuthorsJobs` concern for the
`CreateIntake`/`UpdateIntake` duplication, the dead `ordered_jobs_params_by_position` re-sort, the
unused `Job#timeline` (remove on YAGNI vs keep for a combined view), folding the console-created
technicians into `seeds.rb`, and the `staff_role_id` → `workshop_staff_id` reconcile.

---

## 2026-11-18/19 · Session 47 — the open visit becomes editable; destroy cascades

**Summary.** An open intake can now be edited end-to-end, and intakes/jobs are destroyable for
cleanup. Cascade-delete wiring (`acc1452`) and the edit-intake page (`17499525`), plus a seed bulk
fleet (`624a92a`) and a dead-partial removal (`3c8188b`). Not browser-verified — Slim parse-checked,
`UpdateIntake` exercised via rollback runners.

**Edit-intake page (`17499525`).** The show page gains an "Edit intake" action (counter staff, open
visit only) → one form mirroring check-in: edit mileage + complaint, manage jobs in a single list.
Each row self-identifies so one submit covers every case — a hidden id updates a persisted job's
type/description, no id creates one (via `CreateJob`, the door), a `_destroy` flag hard-deletes it
(the row hides client-side, its id still posts). `UpdateIntake` applies the three branches in one
transaction; the jobsheet is never touched (inspection_type write-once, complaint on Intake).
Technician reassignment stays a stage-gated door move on the job page — read-only on persisted rows.

**Two partials, not one flag.** The row partial was switching on `if job` (prefill vs blank;
read-only vs editable technician), which both broke check-in — an unpassed `job` local is a method
call on the view, not nil, so `new.html.slim` raised `undefined method 'job'` — and read as a runtime
switch. Split into `_new_job_fields` (blank/editable, shared by check-in and the edit "Add" template)
and `_job_fields` (persisted/prefilled, read-only technician). One partial per shape; neither template
branches on existence.

**Why not `accepts_nested_attributes_for`.** It would hand back indexed rows and a `jobs_attributes=`
setter for free — but that setter writes jobs around the doors (no `CreateJob`, no birth transition).
Rejected: full nested forms trade a view-logic smell for an architectural one; writes stay in the
service. `position` stays too — new rows need a client key so field names and Type-radio groups don't
collide, and the Stimulus counter starts past the server-rendered rows so a new row never lands on a
persisted index. The only dead part is the params re-sort (`UpdateIntake` is order-independent), left
as a cosmetic cleanup.

**Cascade delete (`acc1452`).** Jobs and intakes are `dependent: :destroy` down their trees (jobs:
stage/crew/blocker history; intake: status + blocker events; jobsheet: answers). The two
blocker→events guards moved from `restrict_with_error` to `:destroy` since cleanup deletion is now
intentional; the "never deleted" comments were corrected. Destroy is meant to be **permission-gated**,
but roles aren't built — **the destroy controller actions and their interim gate are NOT yet built;
only the model cascade is wired.**

**Also:** a deterministic bulk vehicle fleet in seeds (`624a92a`); removed the unreferenced
`jobs/_board_row` (`3c8188b`); a comment pass over the feature (hidden-info-only); and a style ruling
— multi-line method chains break with a **leading dot, 2-space continuation**, not aligned under the
receiver.

**Still owed:** the destroy controller actions + interim gate; a `UpdateIntake` test (deferred);
browser verification; the params-sort simplification; a [[Screen decisions]] note for the edit page;
and extracting the `CreateIntake`/`UpdateIntake` shared job-authoring (an `AuthorsJobs` concern).

---

## 2026-11-16/17 · Session 46 — the intake surfaces catch up to the model

**Summary.** The visit's screen and data aligned to the Intake/Job aggregate. Mileage + vehicle
detail columns (`a2ccb1d`), enriched seeds (`184dabd`), Repair→Job UI copy (`27c2b34`), the intake
show revamp (`414af73`), and the complaint moved off the jobsheet onto the Intake (`7415af7`).
*(Session boundary 46↔47 inferred from commit timestamps — renumber if these were more sittings.)*

**Complaint → Intake (`7415af7`) — reverses the 2026-08-19 build placement.** The complaint is
free-form per-visit text, so it belongs on the Intake, not the fixed-vocabulary jobsheet; the build
had put it on `jobsheets`. Realigned: migrated the column to `intakes`, `CreateIntake` writes
`intake.complaint`, check-in and show read it off the intake, the jobsheet keeps only its fixed
inspection; the obsolete complaint-freeze jobsheet test is dropped. **This reverses the ⚠ 2026-08-19
"ships on the jobsheets header" footnotes on [[ADR-015 Jobsheet answers are rows against a frozen question set]]
and Sprint plan S5.1a/S5.5** — footnoted on S5.5; ADR-015 / [[Data model]] owed the same, left to the
in-flight ADR-015 edit.

**Intake show revamp (`414af73`).** Reframed as an intake, not a vehicle: title "Intake — <plate>",
a metric strip (Opened · Jobs done/total · Attention = active holds + blocked jobs), the vehicle/owner
identity rail mirroring check-in, status in the Intake panel, clickable job rows. Metrics prepped in
the controller off one shared jobs collection. Progresses S5A.10 (the visit screen) — annotated,
not ticked.

**Mileage + vehicle columns (`a2ccb1d`).** Migrations add make/model/year/description to vehicles
(columns only — form/display land with the vehicle work) and mileage to intakes; check-in captures an
optional odometer reading stored at open.

**Repair→Job copy (`27c2b34`).** User-facing wording aligned to the Intake/Job vocabulary
(vehicle-delete flash, customer metric hints, job-timeline birth-row label).

**Seeds (`184dabd`).** Eight customers (private + fleet) with detailed vehicles and mileage; seeded
visits span open, in-progress multi-job, ready, delivered, blocked, cancelled — real data for the
board and visit pages.

---

## 2026-11-11 · Session 45 — the vehicles register ships

**Summary.** A chip briefed to *orient only* on the Vehicles tab became a build once the forks were
ruled. S5.5f's outstanding half now exists: `app/views/vehicles/index.html.slim` is a searchable
register — search over `Vehicle.search` (plate / VIN / owner / phone), a plate · owner ·
in-shop-status table, kaminari pagination, honest empty states, and **no create action** — reached
from the sidebar. `5933ecc`. First take, not browser-verified.

**Pagination fork — keep kaminari (Option A).** Three of four list actions already use it, including
the register's own sibling. The honest basis is consistency + sunk cost, **not** necessity:
`customers#index` proves the built-in `offset`/`limit` suffices, so the card's "why isn't the
built-in enough" bar is not cleanly cleared — ratified rather than re-litigated. **Still owed:** the
dependency record (a [[Conventions]] §Dependencies footnote + the app `CLAUDE.md` gem list) and
converging `customers#index` off its hand-rolled pager when next touched — both backlogged.

**`mobile_device?` dropped; the register uses Bootstrap's responsive split.** The builder's reason —
*prefer Bootstrap, refrain from custom unless the value outlives the cost of "which rules are mine
vs Bootstrap's"* — is UI rule 1, and it also settles the fork Session 44 left unruled: the register
follows **the book's track**, not the shipped `customers/vehicles` precedent (the orphan
`_table_mobile_responsive.scss`, `btn-ghost`, in-table icons). The register ships zero new custom CSS.

**Purpose clarified — the Vehicles page is an admin database/monitor, potentially report-heavy.**
This resolves the earlier two-audience tension toward the admin/overview job. But the model is thin
(`registration_number`, `vin`, customer, intakes), so real reporting — brand / type / year mix — is
gated on a `vehicles` attributes schema (backlogged). In-shop is a **column**, not a filter:
filtering by "in the shop" is the Board's job, and the only facet with data today would need a model
scope. The toolbar reserves the facet slot structurally without shipping a dead control.

**Backlog added:** *revisit all search queries* ([[Deferred decisions]]) — review `Customer.search`
and `Vehicle.search` as one set (match consistency, the duplicated phone canonicalization, `ILIKE`
at scale, and fit-to-purpose of the register's reach-through to the customer).

**Still owed (not done this session):** the kaminari dependency record (both repos), `customers#index`
convergence, the `vehicles` attributes schema, a [[Screen decisions]] note for the register, and a
[[Screen map]] status update (stub → built).

**Next:** the builder verifies the register; then the report-heavy direction (a metric strip of the
counts available today) and the attributes schema that makes it substantive.

---

## 2026-11-11 · Session 44 — customer/vehicle CRUD lands nested; the sidebar register does not

**Summary.** A chipped session built vehicle registration as ten commits (`91f025e`–`5c3de52`),
all under a customer: nested write routes, a Turbo-Frame modal, the vehicle page, an edit view,
a paginated vehicles index under the customer, and a `table-mobile-responsive` CSS component that
replaces the dual desktop/mobile markup. Verified file by file against the commits named, per the
carry-back check. The build is real and the artifacts all exist. **Four things did not match the
carry-back**, one of them load-bearing.

**The sidebar register was not built — S5.5f is partial, not done.** The builder's ruling when the
work was chipped was **two** entry points: the Vehicles sidebar entry and the customer show page.
The customer side shipped in full. `app/views/vehicles/index.html.slim` is still the one-line
`content_for :title` stub it was before the session, and the sidebar still links `vehicles_path`
at it — so the dead end that motivated the whole chip is still there. The carry-back's "customer
vehicles index" is the *nested* `/customers/:id/vehicles` page, not `/vehicles`, and it reports
S5.5f as done. Ticked `[~]` instead.

**Three smaller mismatches.** (1) "All on main, pushed" is off by one — `5c3de52` was unpushed.
(2) The suite is **red**: `35eb025`'s table conversion removed the `.d-none.d-md-block` dual
markup that `CustomersControllerTest:124` asserts on — a stale assertion against deliberately
changed markup, not a product bug, but it shipped red and unmentioned. (3) **`kaminari` was added
to the Gemfile with no recorded dependency ruling**, and `69a8a77` — which rewrote `CLAUDE.md` in
the same batch — left the gem list reading "devise, slim-rails, lucide-rails". The instruction
file now contradicts the Gemfile and loads that way into every session: the same failure shape as
the CSS paragraph retired in Session 42.

**The best thing in the batch wasn't in the carry-back.** Two vault notes were edited and not
reported: [[Conventions]] gained §CSS naming, §Skeleton-first, §Query style and §Build sequence,
and [[Workflows]] gained §Session briefing — all **migrated out of Claude's memory into the
vault**, which is where rules belong. Claude's memory went from 14 entries to 4. Checked whether
anything was lost in the pruning: nothing was. The tests-later rule landed at [[Conventions]]
§Build sequence, and sequence-by-fan-in was already in [[Sprint plan]] §Conventions.

**Patterns established.** Turbo-Frame modal (an empty `turbo_frame_tag "modal"` in the layout,
links target it, Stimulus owns the lifecycle — scroll lock, escape, refresh on submit);
`button_to` over `link_to` + `turbo_method: :delete` for destructive actions (form-based, no
double-click risk, no JS dependency); one `table-mobile-responsive` table that reflows to cards
below 768px, replacing dual markup. Pagination settled at 25/page for full-page lists, 10/page for
panels embedded in another page.

**One precedent to rule.** `_table_mobile_responsive.scss` has no partner partial, and
[[Conventions]] §CSS naming — added by this same session — says a component's stylesheet is named
after its partial, and if no partial names it the class probably shouldn't exist. It is CSS-only
behaviour applied to any table, so it may genuinely earn the exception; left unruled rather than
set as a silent precedent.

**Deferred, recorded:** customer soft delete ([[Deferred decisions]] — `discarded_at`, gem/pattern
open) and two visual nits in the new [[UI polish]] backlog.

**Next:** the vehicles page — the sidebar register that this session left stubbed.

---

## Earlier sessions — archived
Relocated to keep this file focused on the current arc (Session 44 onward). Each line carries the
arc, what it completed (and where that lives now), and anything left **open at archival** — so a
bridge-read sees outstanding threads without opening the archive:
- **Sessions 1–29** — vault/Rails setup through Sprint 4 (acknowledgement as stored visibility) and the Sprint 4.5 aggregate design pass (ADR-012). → [[Worklog (Sessions 1-29)]]
- **Sessions 30–36** — Sprint 4.5 built (ADR-013), the UI-surface map, the Sprint 5/6 reorientation, the jobsheet decisions (ADR-014/015), and the whole-app UI design plan + design-system-on-Bootstrap re-lock. → [[Worklog (Sessions 30-36)]]
- **Sessions 37–43** (2026-08-26 → 2026-10-11) — Sprint 5A's UI-build arc. **Completed & homed:** the Bootstrap→Sass pipeline ruled ([[Tech stack]]); the vault reorganized for the builder — [[Home]], the [[Conventions]] / [[UI rules]] cards, [[Workflows]] (Session 39); [[UI rules]] 8–23 captured, with rule 22 (validation red, narrow) and rule 23 (text-only icons) ruled; the **Board** ruled one-board-for-everyone and named ([[Board]], [[Design system]]); Connor's UI PR re-sliced onto primitives, then `connor/ui` + `ui-docs` reasoned out and deleted (Session 49). → [[Worklog (Sessions 37-43)]]
  - *Still open at archival (verify against current UI before acting):* the **topbar** — wanted but unruled, three/four sources disagree, footnoted on [[Design system]] §Archetype 1; **`--sidebar-collapsed`** as a 7th component dimension — flagged in the Sass, adopted into [[Design system]]'s six nowhere.
