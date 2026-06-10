# Decision Entry — Schema & Worked Example

## JSON schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AgentDecisionEntry",
  "type": "object",
  "required": ["id", "date", "decision", "context", "options_considered", "why_this", "reversibility", "revisit_trigger"],
  "additionalProperties": false,
  "properties": {
    "id": { "type": "string", "pattern": "^D-[0-9]{3,}$", "description": "Sequential, never reused or reordered." },
    "date": { "type": "string", "format": "date" },
    "category": { "type": "string", "description": "Short tag: spend | scope | architecture | mandate | ..." },
    "decision": { "type": "string", "description": "What was decided, 1-2 sentences." },
    "context": { "type": "string", "description": "What prompted it; the trigger a fresh context won't otherwise know." },
    "options_considered": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["option", "why_not"],
        "properties": {
          "option": { "type": "string" },
          "why_not": { "type": "string", "description": "One line on why this alternative lost. Empty only for the selected option." },
          "selected": { "type": "boolean" }
        }
      }
    },
    "why_this": { "type": "string", "description": "Why the selected option won over the others." },
    "reversibility": { "type": "string", "description": "How to undo it and what that costs." },
    "revisit_trigger": { "type": "string", "description": "Condition to reopen: a date, metric threshold, or event." },
    "supersedes": { "type": "string", "description": "Optional. The id this entry supersedes (append-only; never overwrite)." }
  }
}
```

## Worked entry

```json
{
  "id": "D-007",
  "date": "2026-06-10",
  "category": "architecture",
  "decision": "Route all autonomous social posting through one Make scenario per channel rather than per-post direct API calls.",
  "context": "Distribution loop needs to post without per-post human approval; direct API calls would scatter auth and retry logic across the agent's own code with no execution log.",
  "options_considered": [
    { "option": "One Make scenario per channel, agent supplies content + fire-time", "why_not": "", "selected": true },
    { "option": "Direct platform API calls from the agent", "why_not": "No central execution log; auth and rate-limit handling duplicated; harder to observe failures" },
    { "option": "A third-party scheduler (Buffer/Hootsuite)", "why_not": "Another paid surface; Make is already connected and free at our volume" }
  ],
  "why_this": "Make gives a single readable execution log per send (satisfies the observability-first gate), centralizes auth, and is already connected at $0.",
  "reversibility": "Medium. Swapping engines later means rebuilding the scenarios, ~1 cycle of work.",
  "revisit_trigger": "If Make's volume cost crosses the free tier, or a channel Make can't reach becomes priority.",
  "supersedes": null
}
```

## Why each field earns its place

- **options_considered** is the anti-loop field: a fresh context proposing "we should just call the API directly" sees it was weighed and why it lost.
- **reversibility** tells a future run whether this is cheap to revisit or load-bearing.
- **revisit_trigger** turns the entry from a tombstone into a live commitment with an expiry condition.
- **supersedes** keeps the log append-only: change of mind = a new entry pointing back, never an edit to the old reasoning.
