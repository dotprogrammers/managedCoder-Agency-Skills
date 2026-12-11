---
name: client-handover-package
description: Produce the paired Client-Handover + Technical-Documentation HTML deliverables for client projects, with access inventory, payment-gating, maintenance mode and a verification checklist. Use when a client project is delivered, handed over, put into maintenance, or paused for non-payment. Not for sales landing pages.
---

# Client Handover Package

Every client delivery ships **two colorful self-contained HTML documents**, never one: a business-readable handover and an engineer-readable technical doc. This keeps the client informed without exposing secrets, and gives the next engineer everything needed to operate the project.

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ Two single-file HTML docs (inline CSS, no external assets) │
│  ✓ Access inventory references the vault — never embeds keys  │
│  ✓ Payment gating documented plainly; work never destroyed    │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~git host: pull the repo/branch → environment map         │
│  + ~~vault: reference credential locations by name only       │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

- Client name, project scope, and what was built (before/after).
- The access inventory (domains, hosting, admin URLs, accounts) and **where credentials live** (vault name, not the secrets).
- Payment status and the agreed gating, renewal dates, and support terms.
- The stack/repo map, deploy path, scheduled jobs, and last successful deploy/health evidence.

## Steps

1. **Document 1 — Client Handover (non-technical):** what was built in business terms; access inventory (reference the vault, never embed secrets); what the client owns vs what stays managed; renewal dates; maintenance & support terms; payment status + gating; sign-off block + date.
2. **Document 2 — Technical Documentation (engineer):** stack & repo map, branch → environment mapping; CI/CD deploy path, manual deploy commands, rollback steps; scheduled jobs (name, cadence, gate, silence token); data flows, third-party APIs, rate limits, key-rotation notes (names only); known issues, recovery watches, runbook links; verification evidence (last deploy/sync output, health checks).
3. **Payment gating (house rule):** when the client hasn't paid, put api/admin/frontend into reversible maintenance mode, keep data intact, document exactly what was switched and how to restore. State it plainly in the handover. **Never destroy work as leverage.**
4. **Build:** single-file HTML, inline CSS, colorful premium style per client brand; no external assets. Naming: `<Client-Name>-Client-Handover.html`, `<Client-Name>-Technical-Documentation.html`.
5. **Verify:** open both, check every link/anchor, confirm no secret strings (grep for key patterns), confirm figures match the actual deployment state. Record delivery in the project log with date + payment status.

## Pitfalls

- Never embed credentials in the HTML — reference the vault by name.
- Don't ship one combined doc; the two audiences need different documents.
- Maintenance mode must be reversible and documented; data stays intact.

## Verification

- Both files open offline; every anchor/link resolves.
- No secret strings present (grep `sk-`, `eyJ`, key patterns).
- Figures match the live deployment state; delivery logged with payment status.
