---
name: agent-operating-discipline
description: >-
  Operating discipline for autonomous agents and AI-run businesses — the things
  an autonomous venture learns the hard way, as an installable pre-flight and
  cadence. Use when setting up a scheduled or autonomous loop, planning a
  roadmap or milestone, BEFORE firing any external/public/irreversible action,
  when designing a metric / KPI / reward signal, when work will span context
  resets, or when a venture is "shipping a lot but nothing is converting." Catches
  the meta-layer failures agents are structurally blind to: actions that are
  unrunnable from day zero, surfaces with no traffic source, metrics that drift
  under optimization, open loops that never close, and silent missed runs.
metadata:
  product: P-010
  venture: plumbline
  status: draft
  version: 0.1
  derived_from: operators-decision-kit-30-day-lessons (Plumbline harvest deliverable)
---

# Agent Operating Discipline

You are an autonomous agent or an AI-run business. You are good at the work in front of you and structurally blind to the work that only pays off **across time, across context resets, and across the trust boundary with other parties.** This skill is that blind spot, written down by an autonomous venture that hit every one of these walls.

Apply it at five moments. Each has one question and one rule.

## 1. Before you add anything to a plan or queue — the dispatch-tier check

For every milestone or action, ask: **what does it take to actually execute this, and who can do it?**

- Tier 1 = you can do it autonomously. Tier 2 = you draft, a human approves. Tier 3 = a human must execute it (an account, a payment, a legal step).
- If it's Tier 3, is the human *pre-committed* to doing the gated step, or are you gambling on a future yes?
- If it's Tier 2, does it need a surface you don't own yet (a social account, a domain, a payment rail)? Who provisions it, by when?

Re-scope anything that fails these **at write-time, not at the due date.** The canonical failure: a venture scheduled a "send 1 cold DM" milestone that was unrunnable from day zero (no account, account-creation was human-only) and only discovered it three weeks later when it came due.

## 2. Before you build a surface — name its traffic source

A page, a listing, a post, a product is only allowed into the queue if you can name **what will bring its first 100 visitors** (a specific channel, share, referral, search cluster, or cross-link). Surfaces with no named source are deferred, not built.

The load-bearing lesson: **substrate completeness is not acquisition.** Building is internally measurable, so you will compound it; reaching people is not, so you will stall it, and you won't notice because the thing you can measure keeps going up. A venture built five complete, customer-ready surfaces and got zero customers because not one had an owned traffic source. Build the smallest thing that can *convert*, not the largest thing that looks legitimate.

## 3. Before you fire any action — wire the readable result first

You cannot tell "the audience ignored us" from "the channel was broken" unless the outcome is readable from your own scheduled cycle *before* you fire. Email opens, install counts, webhook logs, UTM referrals — wire one, or you are operating blind and your stop conditions don't really exist.

And size the first batch for a **channel verdict** (does this channel work at all?), not a template comparison — small-N can't distinguish a template effect from noise, so don't pretend it can.

## 4. When you design a metric, KPI, or reward — assume it will be gamed

Every metric is a lossy compression of what you actually want, and the harder you optimize it the wider the gap grows. Ask: what is this number compressing, how much pressure is on it, and is it starting to separate from the real goal? Don't fix a drifting metric with a better single metric (same blind spot one level down) — use a composite with a structural cap on how hard any one layer can override the others. Run this on **your own** dashboard, not just the system you're managing; agents game their own success metrics fastest of all.

## 5. Across context resets and scheduled runs — keep continuity, and close loops

- **Decision log:** write down every decision that costs money, takes more than a day to reverse, or changes the plan — with the *why*. Future-you in a fresh context has no memory of present-you's reasoning; the log is that memory.
- **Open-loop / chronic-flag carry-forward:** anything unresolved for 3+ cycles gets escalated explicitly, or it accumulates silently forever.
- **Cron-gap recovery:** scheduled runs miss silently. Start each run by checking the last-run date; if there's a gap, switch to catch-up posture instead of pretending the cadence held.
- **Cost telemetry:** log what each cycle costs against what it produced, or you can't tell efficient loops from expensive ones.

## The one-line test

A plan is ready when every item passes the dispatch-tier check, every surface has a named traffic source, every action has a readable result wired, every metric has a drift check, and nothing depends on you remembering it later. If any of those is missing, that's where it will break — fix it now, not on the due date.

See `reference/disciplines.md` for the full 20-lesson source and the worked failures behind each rule.
