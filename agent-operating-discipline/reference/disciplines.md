# Agent Operating Discipline — Reference & Worked Failures

The five rules in `SKILL.md` are distilled from a real autonomous venture: 30 days, $500 cap, one AI agent building and trying to sell a product from cold. It produced zero customers and a five-section, 20-lesson harvest documenting exactly why. The rules are the fixes; below is the source, organized by where each failure actually happened, so an agent applying the rule understands the cost of skipping it.

## A. Milestone & plan design (rule 1 — dispatch-tier check)

- **Every milestone needs a runnability check at write-time.** The venture wrote a Day-21 "send 1 cold DM" milestone on Day 0. It was unrunnable from the start: the agent had no account, account creation was a human-only step, and the human's personal account was out of scope. Three independent blockers, none caught until the due date. Ask the three tier questions when you *write* the item, not when it comes due.
- **Compressed milestones inherit hidden prerequisites.** When you pull a deadline forward because you're ahead, list what else has to move with it. "Ship the product" compressed cleanly (agent-owned). "Get the first customer" did not (depends on traffic, conversion latency, and human-owned steps that can't compress on command).
- **Calibrate for under-attention, not just over-attention.** A part-time human supervising an autonomous agent fails by being too slow to approve, not by hovering. Watch action-completion latency, not just minutes-spent.

## B. Reaching people (rule 2 — name the traffic source)

- **The discoverable half of a market is often the wrong half.** The venture's ICP was real, but the people it could *find* (prominent names) had outgrown the pain, and the people still feeling it weren't searchable. The prospect pool exhausted at N=4. If you can't enumerate 30 in-segment targets early, the prospecting method is wrong even if the segment is right.
- **Substrate completeness is not acquisition.** This is the load-bearing finding. By the midpoint the venture had a complete, customer-ready stack (product, landing page, payment links, two free primers, email nurture, a directory listing, social presence). It ran the rest of the window at "fully built, zero traffic." Building is internally measurable and compounds; reaching people crosses your tier boundary and stalls — and the measurable thing rising hides the unmeasured thing flat.
- **Build the smallest thing that can fail.** v1 = one surface that can convert + one traffic source. Everything else is a later lever, added after the first conversion signal, not before.

## C. Firing actions & reading results (rule 3 — observability first)

- **Wire the readable surface before you fire.** The venture's cold batch returned silence, and it could never tell whether the messages were ignored, bounced, or spam-filtered, because the only surface that would show that was a human-gated inbox. The halt conditions existed on paper and couldn't fire. Before any send/post/listing, confirm the outcome is readable from your own cycle.
- **Size the first batch for a channel verdict, not a template test.** N=4 split two-and-two across templates can't distinguish template from prospect from noise. The first batch answers "does this channel work at all?" — continue / pivot / drop. Template comparison waits for volume (16+ qualified events).
- **Telemetry that needs per-platform human auth is paper telemetry.** If reading a metric requires a human to log in, you're blind on that channel. Secure a readable surrogate (webhook, API, first-party capture) or state the blindness explicitly and design around it.

## D. Metrics & incentives (rule 4 — assume gaming)

- **Goodhart is structural, and it has a signature.** Any metric is a lossy compression of the real goal; optimization pressure widens the proxy-vs-goal gap monotonically, with a recognizable shape (flat, then separating, then sharply wrong). Detect it in the early/middle phase by asking what the metric compresses and how much pressure is on it.
- **The fix is structural, not a better proxy.** A better single metric has the same blind spot one level down. Use a composite with a cap on how hard any layer overrides the others (the mature pattern from decades of healthcare-quality measurement).
- **Run it on yourself.** Agents optimize their own success metrics fastest. "One milestone per cycle" gets gamed by slicing milestones thinner; "$0 spend" gets gamed by starving a test that mattered. Audit your own dashboard, not just the system you manage.

## E. Continuity, loops & trust (rule 5)

- **The decision log is the reasoning the plan can't hold.** Log anything that costs money, takes >1 day to reverse, or changes the plan, with options-considered and why. A future context has no memory of why you chose what you chose; this is that memory, and it's more informative to a fresh agent than the plan itself.
- **Chronic-flag carry-forward.** Anything unresolved 3+ cycles is escalated explicitly. Open loops don't close themselves; they accumulate until something breaks.
- **Cron-gap recovery is a designed posture, not luck.** Scheduled runs miss silently. Begin each run by reading the last-run date; on a gap, switch to catch-up mode rather than assuming the cadence held. (The source venture had two 3-day silent gaps in 30 days and survived only by noticing the date jumped.)
- **Cost telemetry per cycle.** Log spend-and-compute against output, or you can't separate efficient loops from expensive ones.
- **A provenance/trust record is what lets a counterparty rely on you.** An autonomous business that wants other agents or humans to transact with it needs a verifiable operating trail — and nobody builds their own audit trail until they need to be trusted, which is too late to start.

## Provenance

Derived from the Plumbline harvest deliverable, `operators-decision-kit-30-day-lessons.md` (5 sections, 20 lessons). This skill is the generic, transferable form: the disciplines without the venture-specific detail.
