---
name: model-fleet-cost-ops
description: Triage model-provider credit/budget failures (402 insufficient credits, gateway 429 budget_exceeded, account-type model restrictions, OAuth binding errors), consolidate duplicate custom providers, and choose cost-optimized model mixes for parallel worker fleets. Use when subagents fail with billing/quota errors, when the provider list has sprawled, or when planning which models run which work packages. Not for deploying a routing gateway itself.
---

# Model Fleet Cost Ops

Day-2 operations for an AI model supply chain. Learned from a real fleet-wide outage where every worker route failed simultaneously with different billing signatures. The lesson: diagnose the *signature*, probe cheaply across providers, and never silently stall.

> Tool placeholders like `~~model gateway` mean whatever tool you've connected in that category. See [CONNECTORS.md](../CONNECTORS.md).

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ Match the failure signature to its meaning and action      │
│  ✓ Run the cheap ordered probe protocol across providers      │
│  ✓ Pick a cost-optimized fleet mix when routes work           │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~model gateway: fan out tiny scout probes in parallel     │
│  + ~~Cindy: keep the owner informed; offer a re-run on credit │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

- The exact error signatures from the failing workers.
- The provider list (and whether it has sprawled with duplicates).
- The work packages to assign and the concurrency limit.

## Failure signatures → meaning → action

| Signature | Meaning | Action |
|---|---|---|
| `402 Insufficient credits` | Provider account balance empty | All models on that provider die at once. Probe a different provider; ask owner to top up. |
| `429 budget_exceeded` (gateway) | Gateway budget exhausted — usually global | Probe 2 unrelated models to confirm; if both 429, stop probing and fall back. |
| `model not supported when using <account type>` | Account-type route serves only specific models | The account type, not the model, is the constraint. Don't retry other ids blindly. |
| `OAuth is not bound to the active data owner` | Subscription bound to another owner | Not fixable by retry; needs re-binding by the owner. |
| `403 user_model_access_denied … can only access models=[…]` | Gateway allow-list | The error body lists allowed models — use it as the source of truth for what to probe next. |

## Steps

1. **Probe cheaply, in order:** one tiny scout task per candidate ("Reply exactly X"), short timeout, fan out 3–4 at once. Probe across *providers*, not just models.
2. **Two consecutive billing failures on a provider ⇒ mark the whole provider dead.** Do not probe its other models.
3. **If every route is dead:** the leader executes work packages solo; keep the owner informed and offer a re-run once credits return. Never silently stall.
4. **Cost-optimized mix (when routes work):** bulk deterministic scans → flash-tier; classification/reasoning over samples → plus-tier; one flagship synthesis pass only — never per-worker flagship. Cap concurrency at the harness limit; give each worker explicit output paths and a time box.
5. **Provider hygiene:** consolidate duplicate/doubled-prefix custom providers to ≤10 named tiers; back up the config before edits (timestamped `.bak-*`).

## Pitfalls

- Never print API keys/JWTs from configs or historical prompts; redact before any report leaves the machine. Rotate any key found pasted in chat history — assume compromised.
- Don't waste calls probing a provider you've already confirmed dead.
- A budget 429 is usually global, not per-model — confirm with two unrelated probes, then stop.

## Verification

- At least one route returns a clean scout reply before fanning out real work.
- The provider list is deduplicated and backed up.
- No secret strings in any emitted report.
