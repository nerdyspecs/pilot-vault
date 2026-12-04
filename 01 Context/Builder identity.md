---
type: context
updated: 2026-12-04 (added Working together — what good looks like; prior: 2026-06-30)
---
# Builder Identity

## Who I am
- Solo builder — I do everything: design, code, and ship.
- Comfortable reading and debugging code.
- I care about building things that work and that I can maintain long-term.

## My stack (summary)
- Ruby on Rails, Hotwire / Turbo / Stimulus, PostgreSQL.
- Default to what Rails provides before reaching for a gem.
- Full detail: [[Tech stack]]

## What I value in code
- Readable — I should understand it 6 months later without comments.
- Reliable — boring, proven patterns over clever new ones.
- Modular — each piece does one thing; easy to delete or replace.
- Minimal surprise — code behaves exactly the way it looks like it should.

## What I avoid
- Over-engineering — no design patterns unless the problem clearly demands it.
- Unnecessary gems — if Rails can do it, use Rails.
- Abstraction for its own sake — no DSLs, no metaprogramming unless unavoidable.
- Premature optimisation — make it work and clear first.
- Code I can't understand — if I have to study it, it's too complex.

## Working together — what good looks like
*(2026-12-04 — distilled from the parts / activity-log build.)*
- **Explain the thinking first, then the code.** I ship only what I understand — if it can't be put plainly, it isn't ready.
- **No jargon walls.** When a shape or object is unclear, walk me through the real thing (console, actual data), in plain words.
- **Reason as a peer.** Argue the trade-off, push back with reasons, concede quickly when wrong. Don't over-warn, don't just defer.
- **Simplest thing that works.** Don't build for cases that don't exist yet; generalise at the *second real one*, not before. Right-size security the same way — never trust the client, but a simple first cut (e.g. hide the trigger) is fine when it's enough.
- **Put knowledge where it's known** — set a value in the branch that already knows the type, not a generic line guessing across fields.
- **Comments are scarce and load fast** — only what the code can't say; let structure carry the rest. No essays.
- **Isolated commits, one concern each** — and I review before anything is committed.

## Related
- [[Agent guide]] — how I want Claude to act on these values
- [[Product overview]] · [[User stories]] · [[Tech stack]]
