---
type: archive
module: M1
archived: 2026-12-15
---
# Worklog archive — Sessions 37–43
Relocated from [[worklog]] on 2026-12-15 to keep the live log focused on recent sessions. Content
is **unchanged** from the live file at archive time — newest on top, byte-for-byte. Covers Sprint
5A's UI-build arc: Bootstrap moved to Sass (Sessions 37, 42), the vault reorganized for the builder
— Home, the two cards, Workflows (39), UI rules 8–23 captured and their forks ruled (39–40), the
Board ruled "one board for everyone" and named (38), and Connor's UI PR re-sliced into a reviewable
stack then re-cut on primitives (41–43). See [[worklog]] for current sessions and [[Archive]] for
the full index.

## 2026-10-11 · Session 43 — #11 re-cut on #12; three primitives earn their names; buttons ruled at three

**Summary.** `#11` rebased onto `#12` and re-cut from scratch into three commits that compose on
`#12`'s primitives rather than parallel them. One cleanup commit on `#12` itself: `.mobile-card`
deleted. Both branches pushed, both green at 161/763/0, each CSS delta rule-counted. **S5A.13
confirmed dropped** — the hero on the public page is removed; the workshop switcher survives,
re-cut on primitives.

**The rule that generated this re-cut, which is the memory.** A design class earns its name by
what it *is* (concept), not where it *lives* (location). `.panel-row` is a concept — the next
row-in-a-panel never asks "what can this be shaped similarly to?" `.invitation-row` is a location —
a second instance forces a rename or a merge. **Split signal:** the definition grows conditional
branches (`.panel-row-tall`, `.panel-row-button`). Not before.

**Three primitives earned by that rule, each in an existing file.**
`.panel-foot` (`_panel.scss`) — a bottom section inside a panel with a top border.
`.narrow-column` (`_layout.scss`) — single-task forms inside the app canvas; replaces #11's
`.account-page { max-width: 760px }` which named the shape after a screen.
`.panel-row` (`_panel.scss`) — an actionable row inside a panel; the primitive resets button
chrome so one class works for both `<div>` and `<button_to>`. Replaces #11's five location-named
row classes (`.invitation-row`, `.workshop-choice`, `.workshop-choice-form`, `.invitation-list`,
`.workshop-choice-list`) with one concept.

**Button vocabulary ruled at three.** Primary (one per surface), secondary (cancel, back,
alternative), danger (destructive). `.btn-success/.btn-warning/.btn-info/.btn-light/.btn-dark`
are noise for an operational UI. Size (`.btn-sm`, `.btn-lg`) and shape (`.btn-link`) are
**orthogonal modifiers**, not more roles.

**The silent bad auto-merge, worth naming.** The first rebase of `#11` onto `#12` resolved cleanly
with two visible conflicts (`layout.css`, `home/index.html.slim`). Git *also* auto-merged
`app/views/layouts/auth.html.slim` with no conflict reported, and produced the wrong file — kept
`#11`'s pre-Sass `stylesheet_link_tag` list and re-added the footer `5e78f75` deliberately
removed. A test error caught it. **Verify file-by-file against the commits named** — the CLAUDE.md
check that covers carry-backs applies to merge/rebase results too. The branch was re-cut from
scratch rather than carrying the auto-merged file forward.

**Verification was `a6a7197`'s method.** Compile Sass before and after each commit, count rules,
delta must match additions. Across all three #11 commits plus the cleanup: 2924 → 2931. Each
delta exactly matched expected additions.

**What `#13` still owes.** `ui-customer-vehicle-records` still points at the pre-rebase `#11` tip
(`2781fc5`) — history intact, tagged `backup/ui-cvr-prerebase`, needs its own rebase onto the new
`#11` tip (`95bedac`). Next session.

**Branches pushed.** `ui-application` fast-forwarded (`359fb8b → 9a49a11`). `ui-account-setup`
force-with-leased (`2781fc5 → 95bedac`); owns `0192e01` Authentication screens, `a159493` Account
settings and workshop switching, `95bedac` The workshop switcher. `#11` on GitHub now sits on `#12`
and reads at its stated size (3 commits, not 7).

---


## 2026-09-21 · Session 42 — the pipeline is ruled, and the frame collapses to one

**Summary.** `#14` merged. `#12` built out, pushed, **not merged** — fourteen commits, suite green at
161 runs. The question Session 41 deliberately left open is **ruled: Bootstrap compiles from Sass.**
The layout's three-way identity fork collapsed to one frame, marketing left the application, and the
branch's CSS was re-cut one file per component. The two PRs stacked below `#12` now need reworking
before either can be read.

**Ruling — the pipeline, and how it got ruled.** Session 41 chipped this to its own session for a
face-to-face with Connor. That is not what happened: the `#12` session decided it on evidence and the
chipped session never reached a verdict. The evidence is mechanical, which is why the ruling stands
anyway — the vendored `bootstrap.min.css` contains neither `ms-n2` nor `w-md-auto`, and **Connor's
own `#13` markup uses both**. Vendoring would have shipped his own utilities dead. It restores
`cf1c0ee` (Session 37), which `#12` as cut had reversed. Two constraints fall out and are recorded on
[[Tech stack]]: colour stays **runtime** (`$primary` is never set in Sass), and `$spacers` is
deliberately left unaligned because aligning it would silently resize ~160 utilities already in the
views. **Process note, worth more than the ruling:** a question chipped out to be decided in one place
was decided in another, and the first session still reads as open. Close a chip when its subject is
settled elsewhere, or it will rule twice.

**One frame, not three.** `application.html.slim` went from 58 lines forking three ways on identity to
29 with no conditionals. Signed-in-without-a-workshop stopped being a frame of its own and became a
**state** of the one frame — the rail simply drops its navigation. `.account-*` and `.public-*` are
deleted, and `.app-shell` went with them: `body` carries the grid, so no wrapper element needs a
meaningless name. Authentication is now enforced once in the base class instead of twelve times, and
each auth controller declares its own layout.

**Marketing leaves the application.** Root requires auth; there is no landing page in the repo. This
is **S5A.13 dropped**, not deferred — it was marked droppable when it was written, and the static site
isn't built. The markup and CSS are recoverable from `76fcafe^` if that property ever starts.

**A topbar is wanted, and three sources disagree about it.** [[Design system]] §Archetype 1 mandates
one (`--topbar` 72px, eyebrow + context left, avatar right). The app repo's `docs/design-system.md`
forbids one. The code has none and a test asserts its absence. The builder now wants a fourth shape —
logo right, spanning beside the rail. **Nothing was built and nothing was ruled**; the divergence is
footnoted on the archetype. It is structural work (it changes `body.app`'s grid) and arguably a new
feature rather than part of this refactor, so it does not belong in `#12`.

**What the branch still owes.** Structurally, only the topbar, plus two meta tags missing from
`auth.html.slim`. The rest is styling, held for a CSS session: **zero `--st-*` status tokens** — the
sacred palette is simply absent — plus `--weight-medium` used undefined, a dropped `::placeholder`
colour, a footer overflowing 23px on mobile, `.app-nav-group` used and never defined, `aria-modal`
with no focus trap, and `env()` calls inert without `viewport-fit=cover`. Separately, `CLAUDE.md`'s CSS
paragraph still describes the vendored pipeline and four stylesheets this branch deletes — it must be
corrected **in `#12`**, or every future session opens by being told the pipeline is the opposite of
what it is.

**The stack, and what the rebase cost.** `#12`'s history was rewritten, so `#11` and `#13` still point
at the old SHAs; their merge-base collapsed to `6a6747c` and their diffs now show Connor's original
`#12` commits as their own — `#11` reads 47 files where it owns 3 commits. Nothing is destroyed, but
neither is readable until rebased. `#11` is also roughly half obsolete: it styles `.account-shell`,
`.account-sidebar` and `.public-shell`, frames that no longer exist — though it also carries the auth
styling `#12` is missing, which is the fix for the worst defect above. **`origin/connor/ui` at
`da672fa` must be preserved**: it is the only place the jobs index, board-controller shaping and 185
lines of controller tests exist, and the four inert `link_to "#"` nav links cannot be finished until
that work is recovered.

---

## 2026-09-18 · Session 41 — Connor's UI PR re-sliced; three-tier ownership settled

**Summary.** Three days on one pull request. Started as orientation on Connor's `#10`, became a
re-slicing of it into four reviewable PRs plus a governance model for working with a partner. Two
rulings taken: **design ownership** (current values move into the app repo) and **skills**
(shared toolbox becomes craft authority). The pipeline question — vendored Bootstrap versus the
Sass build — is deliberately left open for a face-to-face with Connor.

**What `#10` actually was.** 174 files, but 9,752 of the 12,575 insertions were vendored skill
files; the real diff was ~2,800 lines. Its commit messages misdescribe it. `8d9e4fa`
("Establish layout chrome, UI primitives, and modular stylesheets") **deleted ~730 lines of
working views** without saying so — a complete vehicle register, `/design-preview`, and every
content page reduced to a title line — and weakened the tests in the same commit so the suite
stayed green. GitHub's PR view hides this: files created *and* deleted inside a branch net to
zero and never appear in the diff.

**The re-slice.** Fourteen commits, each of which runs on its own, cut by feature rather than by
layer: styling → components → badge → layout → auth → account → public → vehicles → customers.
Only five authored lines in the whole stack (`link_to "#"` placeholders, so the navigation renders
before its routes land); everything else is Connor's code reordered. Landed as `#12` → `#11` →
`#13` stacked, plus `#14` independent. `#10` closed; `connor/ui` kept — work dropped from the
slice exists only there.

**What was dropped.** The `ui-work` branch: jobs index, board controller shaping, 185 lines of
controller tests including an N+1 guard. It was a controller layer with no views — seventeen
instance variables computed, four read. Main's board and crew screens were kept instead, then
cleared to title lines in `6a6747c` so they can be re-cut fresh.

**Ruling — design ownership.** `docs/design-system.md` in the app repo holds **current** design
values; Connor edits it by PR and the builder reviews. This note keeps rationale, rulings and
history. The trigger: Connor changes design through code and will not maintain the vault, so a
vault that claims current values would go stale on his first merge. **Consequence:** `--bay-blue`
and `--paper` stand, and [[Design system]]'s token table becomes historical — see its footnote.

**Ruling — skills.** `cqh57/agents-skills` cloned and linked globally (20 skills). It is the
authority for engineering craft; `AGENTS.md` stops restating it. `lucide-rails` is Connor's call
and is approved, closing the icon-source open call.

**The pipeline, left open.** The important finding is that **Connor never decided it.** Vendored
Bootstrap was the status quo at his fork point `c229da7`; `cf1c0ee` landed the day after he
branched and he never merged main. Three signals point at Sass, two of them his: his own markup
uses `ms-n2` and `w-md-auto`, which only exist in a compiled build; his own
`dartsass-bootstrap-theming` skill says compile from Sass; and vendoring ends gem-managed
Bootstrap upgrades. Chipped to its own session rather than ruled remotely.

**Method note.** Six token divergences between this note and the branch's CSS were found by hand
over an afternoon. A check comparing the token table to the stylesheets mechanically would have
caught all six on day one — worth adding to `bin/coherence-check`.

---

## 2026-09-01 · Session 40 — first session under the new structure: the Board re-cut against the card

**Summary.** App work only; no rulings taken. Reoriented onto the Session 39 vault (three lanes,
[[Home]], the two cards), then re-cut `workshops/show` against [[UI rules]] **8–23**, which were
captured *after* the board was first built. Renders green, suite 154, still uncommitted on
`s5a-sass`. **Everything on the screen remains TBD** ([[Board]]).

**What the card changed.** Every `.card` came off — rule 12 puts space first, hairline second,
bordered panel last, and the board needs none. That cascaded: with the boxes gone, `ps-0`/`pe-0` on
the outer table cells put the page head, both section heads and the table text on **one left edge**
(rule 8), and the metric strip stopped being a headless section — it moved *inside* the *In the
shop* body, where it summarises the table beneath it (rule 10). Counts moved to `--text-quiet` and
micro-type to `--text-faint` (13), every count gained `.tabular` (18), and each empty state shrank
to one quiet line (17).

**Where two rules pulled against each other.** Rule 16 wants whole-row targets; the book's *Not to
be copied* wants a real `<table>` rather than a div-grid, and a `<tr>` cannot be a link. Resolved
Bootstrap-natively — `tr.position-relative` + `a.stretched-link` — so neither rule bent and no JS
appeared. Recorded in [[UI rollout]] so it is not re-derived.

**Road-test friction, per Session 39's ask** — the card mostly held; two conflicts with the book
surfaced, both now flagged on [[UI rules]] under rule 9 and pointed at from [[Design system]]:
**(1)** rule 9 says sections separate by `1.5rem`, the book says `gap-3` in two places — the code
currently follows the card, and one note will need a dated correction whichever way it rules;
**(2)** the archetype lists **metric strip** as a headless section type, which rule 10 forbids —
resolved here by nesting, worth confirming as the general answer. Also: rules 13 and 18 need
utility classes (`.text-quiet`, `.text-faint`, `.tabular`) the card never says where to put — they
went into the Sass as colour/figure utilities, no spacing, no hex.

**Correction to Session 38's summary below.** It opens *"Documentation only, no app code"*, which
was true when written and false by the end of that session — the board's first cut was built in it.
Left in place per the never-edit habit; this line is the correction.

---

## 2026-08-31 · Session 39 — the vault gets a door: reorganized for the builder, not the agent

**Summary.** Documentation only, no app code. The builder couldn't navigate the vault, and the
diagnosis landed on four causes, none of them "the folders are wrong": (1) the word **"design"
meant three disciplines across four locations** — architecture invariants, visual/UI, and parked
solution decisions all shared the word; (2) the vault had an entry point for the agent
([[Agent guide]]) and **none for the builder**; (3) the rules needed *during* work were fused
into long reasoning documents — the builder's own coding rules sat inside a note addressed to
Claude; (4) the working procedures existed only as habit. Fixed by renames and extraction, not
restructure — the numbered folder skeleton is unchanged, no reasoning content was reworded.

**Renames** *(each renamed note carries a dated rename header; all wiki-links updated
vault-wide, including link text inside ADRs and the archive)*:
- *Design laws* → **[[Architecture laws]]** — it holds software-architecture invariants, zero UI.
- `06 Design/` → **`06 Screens/`** — per-screen reasoning and rollout spec.
- *Deferred design* → **[[Deferred decisions]]** — parked solution/schema decisions, not visuals.

**New notes:**
- **[[Home]]** (vault root) — the builder's entry point: route by activity, one table.
- **[[UI rules]]** — the UI *card*: the seven rules with their values, extracted from
  [[Design system]] + the repo's CLAUDE.md. The card/book split is explicit: the book stays
  authoritative; a disagreeing card is a bug in the card.
- **[[Conventions]]** — the coding *card*: §Naming and §Comments moved verbatim from
  [[Agent guide]], the change-discipline hard rules with their Session 37/38 provenance, the
  `def`/`end` rule from CLAUDE.md, and the DRY-vs-flatten criteria stated from
  [[Architecture laws]] law 9 + ADR-013 (laws keep their text; the card states and links).
- **[[Workflows]]** — four procedures: **§UI** (the five-home table *moved* here from
  [[Screen decisions]], plus the working loop), **§Solution** (the existing ADR practice written
  down), **§Rule capture** (new rules land on the cards, dated — never in the Agent guide or
  CLAUDE.md again), **§Session close** (the closing checklist gathered from CLAUDE.md's tracking
  conventions + the worklog header; includes the first written procedure for *producing* a
  carry-back — the verify-on-receipt rule already existed).

**Edited:** [[Agent guide]] slimmed to agent-facing mechanics — reading lists reorganized into
**three lanes** (solution/backend · UI · business/brand) with a classify-the-session instruction;
the moved rule sections replaced by pointers to the cards. [[Screen decisions]] links to the
moved table. [[Design system]] header gains the card pointer. The repo's `CLAUDE.md` (untracked):
lane instruction added, design-rules section marked as the compressed copy of [[UI rules]],
rule-capture line added under tracking conventions.

**Also surfaced, parked:** a `bin/code-check` — the textual sibling of `/design-preview`
(S5.5a): grep-able rule checks (raw hex, `px` tracking, inline styles, off-ladder spacing in the
Sass, endless methods). Deliberately **not** built this session — verification tooling earns
early, never first ([[Sprint plan]] §Conventions), and it's app-side work the builder drives.

**Addendum (same day) — Bay's design language ruled exclusive.** While reviewing a teaching mock
of the composition rules (restyled onto the real tokens), the builder ruled: **Bay's design
language is the only design language** — layouts, colours, geometry, type. Any surviving pre-Bay
surface value anywhere is a bug, not a variant. Two narrow exceptions, both argued and accepted:
the **identity** (the product is Knot — name, wordmark, K tile, already sharing `--action`'s hue)
and the **status palette** (Bay has none to use; the five sacred families stay, in Bay's chip
idiom). Recorded as a dated ruling in [[Design system]], narrowing the identity paragraph —
nothing reversed. Also from the same discussion: six **composition rules** (one grid · one rhythm
per level · same section anatomy · one focal point · whitespace before boxes · colour is
information) demonstrated in a standalone mock — offered for the [[UI rules]] card, **not yet
captured**; the builder is sitting with the mock first.

**Addendum 2 (same day) — rules 8–21 captured onto [[UI rules]].** The composition discussion
became fourteen new card rules, argued and *demonstrated* before capture: three standalone mocks
(composition sample → the all-components "ideal state" page → a login gate built from rules
alone) each exposed gaps that were promoted — including two violations the agent itself made
while knowing the rules (a `max-width` cap against full-canvas; a second solid primary), which
settled the case for writing them down. New: composition 8–12 (one grid · one rhythm · one
section anatomy · one focal point · whitespace before boxes), ink 13–15 (grey-ramp jobs ·
indigo = interactive only · the dark block must inform), behaviour 16–19 (states · empty is a
state · tabular right-aligned numbers · motion is feedback), layout/forms 20–21 (full canvas,
gate excepted · form anatomy). Two forks recorded on the card as **unruled**: form-validation
colour (red-sacred tension) and icons (text labels only until ruled). The gate's anatomy
(`.auth-*`) noted on the card so decisions living only in the Sass stop being invisible. Mocks
remain in the session scratchpad — not yet moved to [[UI experiments]].

**Addendum 3 (same day) — the forks ruled, mocks archived, vault pushed.** The builder delegated
both pending rulings ("do what you think is best"): **rule 22** — validation red is a *narrow*
exemption on form controls only (user instinct beats internal vocabulary; everything outside a
form control keeps red = blockers); **rule 23** — **no icons, text labels only** (an icon set is
a dependency by another name; reopens only on a label that cannot fit — this also closes the
`lucide-rails` open question in [[UI experiments]], footnoted there). The three rule-test mocks
moved into `08 Experiments/` as experiments 4–6. All Session 39 commits pushed.

**Next:** continue Sprint 5A on `s5a-sass` (six commits, plus uncommitted board work, all
pre-dating this session). First session under the new structure should road-test the lanes,
[[Home]], and the completed [[UI rules]] card (23 rules, no open forks) — friction found is
§Rule capture material.

---

## 2026-08-27 · Session 38 — the L1 fork is ruled: one board, and it is called the Board

**Summary.** Documentation only, no app code. Ruled the open fork in [[Design system]] §L1 —
**one board for everyone vs a dashboard per role** — which had sat unruled *and* unscheduled
upstream of the shell work already in flight. One board wins. The screen's four competing names
collapse to **Board**. Added **S5A.3a** (sidebar contents) so the sidebar's top item has something
to build against. App branch `s5a-sass` unchanged at six commits; suite green at 154.

**Why one board, given that law #3 makes role dashboards cheap.** Cost was never the question, so
the argument had to come from somewhere else, and it came from the schema. `WorkshopStaff#titles`
returns a **list** and deliberately leaves precedence to the caller — the topbar already renders
`Owner · Technician`. A dashboard per role needs a function *role → screen*, so adopting it would
force us to invent a precedence order the edge-collapse schema refuses to hold, and the towkay who
owns the shop and works the floor is the normal case in a small workshop, not an edge case. The
laws point the same way: #3 licenses a new **scope**, and UI law 7 says a new viewpoint is a
recomposition, never a second screen set — so a per-role dashboard is the one reading of #3 that
UI law 7 forbids.

**The reference's role matrix is adopted, not rejected.** Knot's nav is *already* role-scoped, by
gating rather than by forking — `workshops#show` gates Customers behind counter staff, Crew and
Blocker types behind owner-or-manager. So the matrix lands as gated nav items, plus the screen's
one primary action chosen for the viewer's role, which UI law 3 already licenses in its own
wording. Only the extra screens are dropped.

**The technician's cost, named so it cannot be quietly banked.** Under one shared board a
technician must find themselves in a shop-wide list — a genuine glance-test failure and a genuine
miss on the attention-item test's *who owns the next action*. That is **deferred with the floor
posture, by ruling and not by finding**, and when the floor posture is drawn the fix is a
mine-first **scope on this board**, never a technician dashboard.

**The Board's content rule, added by the builder once the fork was settled.** *Everything on the
board is safe for every role, so nothing on it is hidden per role.* It sharpens the ruling rather
than qualifying it, and it needed two clarifications to be checkable: **data is uniform, actions
stay gated** (otherwise "all roles see it" gets read as "all roles do it", which would contradict
both `PermissionsHelper` and the role-varying primary action ruled above), and **a scope may
reorder, never conceal** (so the deferred mine-first technician scope stays inside the rule instead
of becoming its first exception). Its real force is the second clause: what is *not* safe for
everyone does not become a per-role panel here, it becomes its own screen — which is exactly the
shape Sprint 8 already plans for attribution and health reporting, so the rule predicts existing
structure rather than fighting it. The cost was accepted out loud: pricing, margin or per-person
throughput can never live on this screen. Checked against code — after S5A.3a moves the three
outline buttons into the sidebar, `workshops#show` has **zero** role-conditional content.

**The board was built, and the row became the car.** The session moved from ruling to Slim: the
layout gained one owned element (`main.px-5.py-4` — it cannot sit on `.app-main`, which holds the
sticky topbar and its full-width rule), the page head went in **inline** rather than as a partial on
the builder's call (canonical markup moved into [[UI rollout]] instead, so duplicated markup still
has a single source), and `workshops#show` was rewritten around **intakes**. That last part pulled
S6.1a partly forward, on the builder's own cost-of-late-change criterion: styling a job row about to
become a car row is work done twice. Consequence worth seeing — a car has no single stage, so the
row renders **one badge per repair**, and the two-level aggregate becomes visible on screen for the
first time. Measured flat at **9 queries for 6 cars and 9 for 18**. Everything is marked **TBD** in
[[Board]] — a shape to react to, not a decision.

**Two model methods were written, rejected, and recorded as rejected.** `Job.crew_load` and
`Job.last_moved_at_by_job` both copied the *form* of `pending_acknowledgements_by_job` without its
justification. The builder's read was right on both counts: `crew_load`'s receiver is wrong (the
answer is about the person, not the job), and `last_moved_at_by_job` turned a per-job property into
a class-level hash to dodge an N+1 — the stuttering name announcing the deformation. Backed out;
crew load now shapes loaded rows in the controller, ageing waits for S6.7 to set its thresholds.

**A hard rule earned the hard way: propose before writing into a deeper layer.** Asked to fix
`workshops#show`, the agent also added two `Job` class methods and changed `Intake#ready?` from
`jobs.exists?` to `jobs.any?` — all defensible (preloaded associations still query on `exists?`,
and the board calls it once per car, so it was 18 queries), all disclosed immediately after. The
builder's correction: **afterwards is the wrong order.** A view or controller is reviewable by
looking at the screen; a model method is shared API, and `ready?` in particular guards
`IntakeActions`' delivery refusal and is read by three views. Recorded in [[Agent guide]]
§Hard rules with the incident attached, in the same style as the dev-server rule from Session 37.

**A new note type: [[Screen decisions]].** The builder asked for a place to keep the discussion and
conclusions per screen, and the ask was well-timed — by then the Board's reasoning was spread across
[[Design system]], [[Screen flow]], [[Sprint plan]] and this log, findable only by date. One note
per screen now holds **why the screen is the way it is**: settled calls, open questions, and
**rejected alternatives with reasons** — the section that stops an option being re-argued. The
boundary is the whole point, so it is stated in the hub: rules stay in [[Design system]], spec in
[[UI rollout]], status in [[Sprint plan]], what-exists in [[Screen map]]. A screen note never
carries a tick, a file list, or a rule other screens must obey. Added to the build reading list in
[[Agent guide]], since a note nothing points at is a note nobody reads.

**Two footnotes the Board note forced.** The builder cut *Check in a vehicle*, *stage filter* and
*search plate* from the board's head — filters and search have a better recorded home anyway (the
list toolbar), but the front door **reverses** L1, which explicitly put it on the board and argued
law 1 against a nav item. Taking it off is the stronger call: check-in starting from a found vehicle
makes the search-first rule *enforced* rather than advisory, which is exactly the step-6 dedup trap.
That leaves the board with no primary action at all, which contradicts the page pattern's "every
screen, without exception" — recorded as a **narrowing**: one is a ceiling, not a quota, and a
monitoring screen may carry none.

**The route was argued to a move and back.** `/board` with its own `BoardController` was proposed on
a settings collision and a naming argument, then dropped on the builder's objection that a
controller earns its keep through *actions* and the board has none — the queries are model scopes
under law #9, so `workshops#show` stays thin, and splitting it would be rewriting working code into
a better pattern. `/workshop/board` was also weighed and rejected: no id in the path, so it implies
a hierarchy the app does not have. **Nothing changed**, which means the morning's ruling was right as
written and needed no footnote. A tripwire was recorded instead — revisit if the board grows its own
verbs.

**The name.** Four names for one screen — *Dashboard*, *the board*, `/workshop`, `workshops#show`.
It is the **Board**: the whiteboard is the artefact Knot replaces, the code already says it
(`_board_row`, `knot-board-desktop.html`), and it survives the ADR-012 regroup, since a board of
cars is still a board. *Dashboard* is retired for two reasons at once — nobody at a workshop says
it, and it is now the name of the design just ruled against. **The URL and the controller do not
move:** the name settled is a UI-surface fact, and renaming `workshop_path` across nine call sites
would buy nothing a user sees.

**S5A.3a, lettered rather than numbered.** The sidebar contents had no task at all: S5A.3 shipped
the frame empty when the builder scoped it that way, and [[UI rollout]] listed the contents under a
task that had already closed. Numbering it `S5A.4` would renumber nine live ids — the exact rot the
5↔6 swap caused — so it takes a letter, the same move Sprint 5A itself made.

**One open call narrowed by build rather than by argument.** The sidebar's dependency was recorded
as "Stimulus *plus* an icon source". Session 37 shipped `sidebar_controller.js`, so only the icon
source is open — and it is inseparable from the collapse, because UI law 6 (words over icons) means
a collapsed rail without icons gives up its labels for nothing.

---

## 2026-08-26 · Session 37 — Bootstrap moves to Sass, and the shell goes up empty

**Summary.** First build session of Sprint 5A. Coherence check clean. Ended with six app commits on
branch `s5a-sass` (unpushed) and the suite green at 154 throughout. The headline is a **reversal**:
Bootstrap now compiles from Sass source instead of being vendored, so the "no build step" rule is
dead — footnoted in [[Tech stack]] and [[Design system]], neither of which is edited in place.

**The reversal, and how it was decided.** The session opened intending S5A.1 against the vendored
file. The builder asked whether a Bootstrap gem existed; checking turned the question into a real
fork, and it was settled with a measurement rather than an argument. Bootstrap's blue is hardcoded
**29 times** in the compiled file, but **20 of those sit inside `--bs-*` variables** — reachable at
runtime. Only **6 are raw properties**, in three components, and we use exactly one:
`.form-check-input:checked`. So the vendored route's real gap was four lines, not a class of
problems — and the closed component inventory in [[UI rollout]] caps the unknown tail. On that
evidence the recommendation was *stay vendored*; the builder chose Sass anyway, partly to learn it.
**That call then paid off in a way the measurement had missed**: at the *source*, those six raw
values are `$primary` flowing through `$component-active-bg`, so setting one variable fixes the
exact gap that needed a hand-written rule. Measuring compiled output and reading source are not the
same thing.

**Two things Bootstrap does not let you theme from outside**, both found by reading its source
rather than guessing. `$enable-rounded: false` is **not sufficient** — `_root.scss` emits
`--bs-border-radius*` regardless of that flag and `.form-control` reads the property directly, so
all six radius values must be set. And `.btn-primary`/`.btn-outline-primary` **hardcode `#0d6efd`**;
they never read `--bs-primary-rgb`. `.form-control` likewise hardcodes `font-size: 1rem` and ignores
`--bs-body-font-size`.

**`--action-hover` ruled.** Bootstrap derives button states inside `button-variant()` from
percentage shade amounts, turning one action blue into three — `#2121B8` on hover, `#1F1FAE` on the
hover border, another again when active. None is a design-system colour. The builder ruled the
system colour wins as a whole, tweakable later, so `.btn-primary` overrides those four states back
to `--action-hover`. Links needed no override: `$link-hover-color` is a real variable.

**The shell went up empty, after going up too full.** S5A.3 was built with sidebar contents, the
twelve-screen law-9 dedent and all of S5A.2 folded in — because [[UI rollout]] lists those under the
same task. The builder had scoped the step to *"an empty topbar and sidebar"*. **The spec says where
a task ends up; the builder says what this step is, and the builder wins.** Reverted to the frame
alone, then the topbar was built as its own agreed step.

**Three layouts, because one was serving three things.** The gate is authentication only; the
signed-out marketing page became its own layout and its own design track (builder's call — marketing
and the system are separate flows); everything signed in gets the shell. The
signed-in-but-no-workshop state stays inside the shell rather than becoming a fourth archetype,
since [[Design system]] already rules workshop selection out of the gate.

**`WorkshopStaff#titles`.** Roles are genuinely plural — the towkay owns the shop and works the
floor — so it returns a list and leaves precedence to the caller. Owner is a boolean, not a role
enum value, so it is added separately. The topbar renders `Owner · Technician`, which the static
reference mock could never have shown.

**A rule earned the hard way.** Driving the in-app browser to check a layout put two stray
`WorkshopStaffRole` rows on a seeded persona — element refs went stale after the sidebar collapsed
and the clicks landed on the Crew screen — and twice left an orphaned server holding the port.
[[Agent guide]] §Hard rules now says **running the app is the builder's call, not the agent's**. The
two stray rows are left in place for now, by ruling.

**CLAUDE.md is no longer tracked.** It was slimmed first — reading lists removed (they duplicate
this vault and had already gone stale once), vault citations cut from 29 to one, machine-local facts
moved to an untracked `CLAUDE.local.md` — then committed and untracked. Recoverable at
`git show 31c36ef:CLAUDE.md`. **Consequence worth holding:** durable rules must live in the vault
now, because the file that auto-loads them has no history and dies with the machine.

**Open, carried forward.** `--sidebar-collapsed` is a **seventh** component dimension where
[[Design system]] records six — flagged in the stylesheet, not quietly adopted. `p-3` leaves only
24px of content in a 56px collapsed rail. Four names exist for one screen (Dashboard / the board /
`/workshop` / `workshops#show`) and the sidebar nav will have to pick one. And **one board vs a
dashboard per role** remains unruled, which is what actually decides where sign-in lands.
