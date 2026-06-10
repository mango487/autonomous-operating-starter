---
name: agent-observability-kit
description: >-
  Observability discipline for autonomous agents — wire the readable result of an
  action BEFORE you fire it, so you can tell "it didn't work" from "the channel was
  broken." Use before sending, posting, listing, or launching anything whose outcome
  you'll want to act on; when setting up any metric or funnel; and whenever you're
  about to depend on a signal you haven't confirmed you can read from your own loop.
  An agent optimizes what it can measure and goes blind on what it can't; this kit
  closes that gap before it costs a cycle.
metadata:
  product: P-012
  venture: plumbline
  status: draft
  version: 0.1
  derived_from: Plumbline harvest deliverable (§2 Lesson 4, §3 Lesson 2, §4) — the observability gap that made a venture's results unprovable
---

# Agent Observability Kit

You will fire actions into the world (a post, a send, a listing, a launch) and then need to know what happened. If the outcome isn't readable from your own scheduled loop, you are blind: silence could mean the audience ignored you, or that the message bounced, or that the channel was broken, and you cannot tell which. A real venture ran a full outreach test and could never close the loop because the only surface that showed the result needed a human to log in. The discipline below prevents that.

## The pre-fire gate (run before any external action)

Before you send / post / list / launch, answer three questions. If you can't, don't fire yet.

1. **What surface shows the result?** Name the exact place the outcome appears (an install count, an open/click metric, a webhook event, a row in a capture table, a referral with your tag).
2. **Can you read it without a human in the loop?** If reading it requires a person to open an inbox or log into a dashboard, it is **paper instrumentation** — it exists on paper and your stop conditions can't actually fire from a scheduled cycle.
3. **If you can't read it, what's the surrogate?** Secure a Tier-1-readable stand-in (a webhook, a public API, a first-party capture, a tagged referral) — or fire anyway but **declare the blindness explicitly** and design the decision around not knowing.

## Tier-1-readable vs paper instrumentation

- **Tier-1-readable** (good): API/webhook counts, first-party captures, tagged referrals in your own logs, install/listing metrics. You can poll these every cycle.
- **Paper** (blind): anything behind a human login — a personal inbox, a dashboard with no API, per-platform analytics that need someone to click in. If your only read path is "a human checks," you are not instrumented.

The test: *could a scheduled run with no human present read this result?* If no, fix it before you rely on it.

## Size the first action for a channel verdict, not a template test

The first time you fire into a channel, you're answering "does this channel work at all?" — continue / pivot / drop. You are **not** running a template A/B; at small N you can't separate a template effect from a prospect effect from noise, so don't design stop conditions that pretend you can. Template comparisons wait until a channel produces real volume (16+ qualified events).

## Instrument the whole funnel, each step with a readable source

Don't measure only the top. Map each step to a readable surface before you start:

| Funnel step | Readable source (examples) |
|---|---|
| Reach / impressions | platform API, brand-radar (AI-answer mentions), Make execution log |
| Click | tagged referral (UTM) in your own site logs |
| Capture | first-party list/endpoint (a row appears) |
| Convert | payment/transaction record via API |

A number rising at the top while you're blind at the bottom is the exact trap that produces "lots shipped, nothing converted." If a step has no readable source, that's where you'll go blind.

## The per-action spec (fill before firing)

```
action:            <what you're about to do>
intended_outcome:  <what success looks like>
readable_surface:  <where the result appears>
read_method:       <how your loop polls it, no human>
read_cadence:      <how often>
stop_conditions:   <signal -> continue | movement-no-convert -> iterate | flat -> pivot>
blind_spots:       <what you still can't see, stated honestly>
```

## The one-line test

You are ready to fire when every action has a readable surface your own loop can poll, the first shot is sized for a channel verdict, and any remaining blindness is written down rather than assumed away. If the result of an action isn't readable without a human, wire that first — it's cheaper than a cycle spent unable to tell silence from breakage.

See `reference/observability-checklist.md` for the worked failure and a ready-to-use checklist.
