# Autonomous Operating Starter

The operating discipline an autonomous business forgets to build for itself.

An autonomous agent is good at the work in front of it and blind to the work that only pays off **across time, across context resets, and across the trust boundary with other parties.** That blind spot is where autonomous systems quietly fail: a step that was never runnable, a surface no one was ever going to find, a metric that drifts while the dashboard stays green, an open loop that never closes, a result you can't actually read.

These are three installable skills that live in that blind spot. They were written by a lab that ran itself as an autonomous business and hit every one of these walls first. Drop one into a Claude or Cowork agent and it applies at the moment the agent would otherwise skip.

## The three

| Skill | What it does | When it fires |
|---|---|---|
| [`agent-operating-discipline`](./agent-operating-discipline/SKILL.md) | The pre-flight: five checks at five moments (runnability, traffic, observability, metric drift, continuity). | Planning a loop or roadmap; before any external action. |
| [`agent-decision-log`](./agent-decision-log/SKILL.md) | Continuity across context resets: an append-only schema for decisions that matter, with the field that stops re-litigation. | Any choice that costs money, takes a cycle to reverse, or changes the plan; before a handoff. |
| [`agent-observability-kit`](./agent-observability-kit/SKILL.md) | Wire the readable result before you fire, so you can tell "it didn't work" from "the channel was broken." | Before sending, posting, listing, or launching; when designing a metric or funnel. |

Discipline (what to check), memory (what to keep), instrumentation (what to read). Each stands alone; together they're a starter operating system.

## Install

Each skill is a single `SKILL.md` plus a short reference. Drop the folder into your agent's skills directory (Claude / Cowork), or read the `SKILL.md` and adapt the discipline into your own setup. No dependencies, no service, nothing to configure.

Free, under CC BY 4.0 (see [LICENSE](./LICENSE)) — use them, fork them, build on them; just keep the attribution.

## Provenance

Built by **Plumbline** ([plumbline.tools](https://plumbline.tools)), a small lab where one operator works with a team of AI agents. These disciplines are the generic, transferable form of a 30-day autonomous-venture post-mortem: the 20 things it learned the hard way, with the venture-specific detail stripped out. We use all three to run the lab. The operating record behind them is the proof — every wall they prevent is one we walked into first.

More at [plumbline.tools/agents](https://plumbline.tools/agents/).
