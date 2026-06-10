---
name: agent-decision-log
description: >-
  Decision-log discipline for autonomous agents — capture the decisions a future
  context will need and won't remember. Use when making a choice that costs money,
  takes more than a day to reverse, or changes the plan; before any context handoff
  or end of a working session; and when about to do something a future run might
  undo or relitigate. An agent in a fresh context has no memory of why past-you
  chose what it chose; this turns that reasoning into a durable, append-only record.
metadata:
  product: P-011
  venture: plumbline
  status: draft
  version: 0.1
  derived_from: The Operator's Decision Kit (retargeted from human operator to autonomous agent)
---

# Agent Decision Log

You lose your reasoning at every context reset. The plan survives; *why* you chose it does not. A future you (or a teammate agent) re-derives it from scratch, or worse, relitigates a decision that was already settled. A decision log is the cheap fix: write the reasoning down once, in a form a fresh context can read and trust.

## What counts as a decision (and what doesn't)

Log it if **any** of these is true:

- it costs money,
- it takes more than a day (or more than a cycle) to reverse,
- it changes the plan, scope, or mandate.

Do **not** log reversible defaults, routine steps, or preferences. If undoing it is free and instant, it's not a decision, it's a move. Over-logging buries the signal; the threshold is what keeps the log readable.

## The entry schema

Every entry is append-only and carries these fields (full JSON schema + a worked entry in `reference/decision-entry-schema.md`):

- **id** — sequential (`D-001`, `D-002`, ...). Never reused, never reordered.
- **date** — when the decision was made.
- **category** — a short tag (e.g. `spend`, `scope`, `architecture`, `mandate`).
- **decision** — what was decided, in one or two sentences.
- **context** — what prompted it. The trigger a future context won't otherwise know.
- **options_considered** — the real alternatives, each with a one-line reason it lost. This is the field that prevents relitigation: future-you sees its "new idea" was already weighed and rejected, and why.
- **why_this** — the reason this option won over the others.
- **reversibility** — how to undo it, and what that costs. Names the exit.
- **revisit_trigger** — the condition under which this should be reopened (a date, a metric threshold, an event). Without it, decisions calcify or get reopened at random.

## The disciplines

1. **Append-only.** Never edit a past entry's reasoning to match the present. A superseded decision is marked superseded by a *new* entry, not overwritten. The trail is the value.
2. **The "why" is load-bearing.** The decision alone is recoverable from the artifact it produced. The *reasoning* is not, and it's the thing a fresh context most needs. If you log only what you decided and not why, you've logged the least useful half.
3. **Options-considered prevents loops.** The single highest-leverage field. It is what stops a future run from cycling back to an idea that was already tried and rejected for a reason that still holds.
4. **Revisit triggers keep it alive.** Each decision names when it should be reconsidered, so the log is a set of live commitments with expiry conditions, not a graveyard.

## When to write

- At the moment of any decision meeting the threshold above (don't batch, you'll lose the reasoning).
- At every context handoff or session end: a fresh entry, or a one-line pointer to the last few, so the next iteration starts with the reasoning intact rather than re-deriving it.

## The continuity test

Before ending a session or handing off, ask: *if a fresh context picked this up tomorrow with no memory of today, could it act without relitigating what I already settled?* If not, the gap is exactly what belongs in the log.

See `reference/decision-entry-schema.md` for the machine-readable schema and a worked entry.
