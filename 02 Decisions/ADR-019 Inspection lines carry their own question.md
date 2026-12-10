---
id: ADR-019
type: decision
status: accepted
date: 2026-12-11
supersedes: ADR-015 (storage shape + vocabulary; its reasoning stands)
superseded_by:
---
# ADR-019 — Inspection lines carry their own question

From building the fill screen (Session 52) and interrogating the model underneath it with the
builder. [[ADR-015 Jobsheet answers are rows against a frozen question set]] settled storage in
August and nothing was built on top of it for four months; the first screen to actually use it
found the shape harder to hold than it needed to be. This ADR records what changed and why the
earlier rejections no longer bind.

## Decision

**A jobsheet is the printed summary of a whole visit — the plate, the owner, the complaint, the
repairs and every inspection done.** It is a reader over records that already exist, not a record.
There is no `jobsheets` table. The word now names the paper a customer is handed.

**An inspection is one routine performed on one visit.** `Intake has_many :inspections`, unique per
`inspection_type`, so a car can carry its arrival routine and an ordered check side by side.
`job_id` is empty unless a repair ordered the inspection and will be billed for it — a PUSPAKOM
pre-check or a dealer's PDI. The arrival routine is a condition record nobody asked for.

```
CODE   CarRoutine / LorryRoutine — a title and a list of lines
       Inspection::TYPES — one frozen hash: the allowed names AND the lookup

DB     inspections        workshop_id · intake_id · job_id? · inspection_type
                          unique(intake_id, inspection_type)
       inspection_lines   workshop_id · inspection_id
                          position · section · label · required
                          value · note · inspected_by_id
                          unique(inspection_id, position)
```

**Every line is written when the inspection is created, and carries the question it asked.** All 39
exist from birth, unanswered, in one insert. Nothing reads a checklist again afterwards.

**One scale answers every question: `ok`, `attention`, `na`.** A reading off a gauge — tread depth,
pressure, voltage — goes in the note, which is why the units sit in the label. Not applicable is one
of the answers rather than a flag beside them.

**Position is a line's identity within its inspection.** Lines are never created or removed after
birth, so it never shifts.

## Why

**The copy removes the only unsafe join in the system.** Under ADR-015 a line stored `item_key` as
plain text pointing at a Ruby constant, with nothing in the database connecting them — which is why
that ADR had to make "catalog keys are permanent, retire but never rename" a standing obligation.
A line that carries its own label needs no such discipline: rename or drop whatever you like in the
checklist and no existing inspection notices.

**ADR-015's rejection of the snapshot was priced against sparse rows, and the rows are no longer
sparse.** It costed one snapshot column becoming five "duplicated across ~39 rows × every intake ×
every workshop, forever". That arithmetic assumed a row existed only once a question was answered.
With every line written at creation the row exists either way, so the marginal cost is columns on a
row already being written. The facts the rejection rested on changed; the rejection does not carry.

**Every extra way to answer is another way for two technicians to record the same car differently.**
The builder's call, and the reason the four answer types collapsed: `ok / attention / na` covers
what a workshop actually records in the overwhelming majority of checks, and a scale everyone uses
beats a measurement half of them skip. One control in the same place on all 39 rows is also what
makes the sheet fillable in a bay, which is the whole adoption argument from
[[ADR-003 Digitized jobsheet in V1]].

**`question_key` was used nowhere.** Grepped before removal: two lines in the migration, zero in the
application. Its only unique job was cross-visit identity — following one check across a car's
visits — and nothing is built against that. By the standard [[ADR-014 Jobsheet is a fixed product-defined inspection]]
set when it rejected configurability (do not carry complexity for a capability nobody has asked
for), it goes.

## Consequences

- **`inspection_lines` is 12 columns, down from the 18 the first build produced.** Gone:
  `answer_type`, `options`, `unit`, `choice`, `measurement`, `not_applicable`, `question_key`.
  A checklist entry is three keys, down from eight.
- **The retired flag is unnecessary.** Dropping a question from a checklist only affects
  inspections created afterwards; old lines already hold their own copy.
- **The database enforces the answer set** (`value IN ('ok','attention','na')`), which it could not
  do while the vocabulary lived in a Ruby file.
- **Printing-from-frozen-keys versus filling-from-the-template no longer exists as a distinction.**
  Both walk the lines. ADR-015 spent a section explaining that asymmetry; there is nothing left to
  explain.
- **An inspection never inherits a correction.** ADR-015 wanted a label typo fix to reach old
  sheets; under the copy it does not. Accepted deliberately: the paper the customer was handed said
  what it said.
- **Numeric trending is given up.** ADR-015 called the measurement requirement "the tell" that drove
  its whole storage choice. A reading now lives in free text and cannot be sorted, compared or
  charted. This is the one genuinely irreversible loss here — a reading nobody wrote down cannot be
  reconstructed — and it was taken knowingly by the builder after being priced. **Trigger to
  revisit:** a concrete ask to chart a vehicle's wear across visits. Re-adding a `measurement`
  column is cheap; the history before that day stays gone.
- **Multiple inspection types moved from mechanism to real**, and [[Deferred decisions]]' entry
  closes: a third routine is one file plus one hash entry, no migration.
- **Photos, deferred, now anchor to `inspection_lines`** rather than the answer rows ADR-015 named.

## Rejected alternatives

- **Keeping `answer_type` / `options` / `unit` / `choice` / `measurement`.** The shape the first
  build shipped. Rejected on the permutation argument above, with the measurement loss named and
  accepted rather than glossed.
- **A middle path — one scale plus an optional `measurement` column on the nine gauge questions.**
  Offered and declined: it reintroduces two row shapes in the UI for a capability nothing uses, and
  the builder judged the note sufficient.
- **Keeping `question_key` as insurance.** Weighed, and the one-way-door argument for it turned out
  weaker than it first looked: a line still carries its `label`, so a future key can be backfilled
  by matching label plus inspection type, failing only for questions reworded in between.
- **One shared checklist for car and lorry.** The two files are deliberate copies. They diverge as
  lorry-specific checks arrive, and one shared list would let a car edit change what a lorry is
  asked — the same argument ADR-015 made.
- **Section tabs held open by script.** Built first as a Stimulus controller, then replaced by
  links carrying the section in the address. A refresh keeps your place, only the lines being
  looked at are fetched, and the markup stops claiming to be a tab widget whose keyboard behaviour
  was never implemented.

## Related
- [[ADR-015 Jobsheet answers are rows against a frozen question set]] (superseded in shape and
  vocabulary; its no-door, derived-completion, freeze-on-terminal and `inspected_by` rulings all
  stand) · [[ADR-014 Jobsheet is a fixed product-defined inspection]] (fixed and product-defined,
  unchanged — the checklists are still code) · [[ADR-012 Intake-Job two-level aggregate]] (the
  per-visit anchor, now one-to-many) · [[Data model]] · [[Deferred decisions]] · [[Sprint plan]]
