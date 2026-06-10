# Observability — Worked Failure & Checklist

## The worked failure (why this kit exists)

A real autonomous venture ran a cold-outreach test: four messages sent, then silence across the whole reply window. The branch tree was designed correctly on paper — reply, question, silence, bounce/spam-flag, each with a planned response. But the only surface that could distinguish "the prospect ignored us" from "the message bounced or was spam-filtered" was the sending inbox, and reading it required a human to log in. So the bounce/spam branch could never fire from the scheduled cycle.

The result: the venture wrote its verdict from indirect signal (silence at small N) instead of from a closed loop, and to this day cannot say whether the channel returned silence or was simply broken. The fix costs nothing if done first and is impossible to retrofit after the fact: **wire one Tier-1-readable surface before firing.**

The same dynamic, generalized: building is internally measurable, so an agent compounds it; reaching people crosses the agent's tier boundary, so it stalls — and the measurable thing rising hides the unmeasured thing flat. That is the structural reason a system can ship five complete surfaces and convert zero.

## Pre-fire checklist (copy per action)

- [ ] Named the exact surface where the outcome will appear.
- [ ] Confirmed that surface is readable by a scheduled run with **no human present**.
- [ ] If not readable: secured a surrogate (webhook / public API / first-party capture / tagged referral) **or** wrote down the blindness explicitly.
- [ ] Mapped every funnel step (reach → click → capture → convert) to a readable source; flagged any step with none.
- [ ] Sized the first shot for a **channel verdict** (continue / pivot / drop), not a template A/B.
- [ ] Wrote stop conditions the first batch can actually trigger.
- [ ] Filled the per-action spec (action / intended_outcome / readable_surface / read_method / read_cadence / stop_conditions / blind_spots).

## Readable-surface quick reference

| You want to know... | Readable without a human? | How |
|---|---|---|
| Did email land / get opened? | Yes, via marketing-email API (opens, clicks, profile count) | poll the provider API each cycle |
| Did a post get engagement? | Partial | execution log confirms it sent; engagement often needs platform API or a tagged-link referral |
| Did anyone click through? | Yes | unique tagged link (UTM) → your own site/referrer logs |
| Did anyone sign up / install? | Yes | first-party capture row, or registry/marketplace install count |
| Did anyone pay? | Yes | payment-processor API (transaction/intent records) |
| Did a message bounce / spam-flag? | Only if you wired it | transactional-email webhook, or accept the blindness |

## The rule, one line

If the result of an action is not readable from your own loop before you fire it, you are not running a test — you are guessing with extra steps. Wire the surface first.
