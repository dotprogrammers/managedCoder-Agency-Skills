---
name: shopify-dropship-catalog-ops
description: Operate a Shopify dropshipping store — import/retrofit vendor catalogs, apply a fixed set of client catalog rules (price markup, variant options, image spec, stock buffer, SKU prefix), run syncs and email automation, verify and report. Use when the owner mentions a dropship store, a vendor catalog import, or a supplier feed retrofit. Generalized from a real client store; adapt the rules to each client.
---

# Shopify Dropship Catalog Ops

A repeatable, resumable pipeline for importing and retrofitting vendor catalogs into a Shopify dropshipping store under a fixed set of client rules. Generalized from a real client engagement — the *method* is reusable; the specific markup, prefixes and vendors are per-client and live in the project's own workflow doc, not here.

> Tool placeholders like `~~Shopify` and `~~supplier feed` mean whatever tool you've connected in that category. See [CONNECTORS.md](../CONNECTORS.md).

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ backup → fetch → transform → images → import → verify      │
│  ✓ Apply the client's six catalog rules on EVERY catalog      │
│  ✓ Colorful HTML+PDF report + live spot-checks                │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~Shopify: Admin API import/retrofit with backoff          │
│  + ~~supplier feed: fetch wholesale LIST PRICE + stock        │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

- The client's catalog rules: price markup factor, variant option order, image spec, stock buffer rule, and per-vendor SKU prefixes.
- The vendor feed(s) and the store's Admin API access (token in the vault, never in chat).
- The working directory and report destination.

## The six catalog rules (apply + verify on EVERY catalog)

1. **Price** = wholesale LIST PRICE × the client's markup factor (confirm any legacy line's different factor before changing).
2. **Size** as variant options (never separate listings).
3. **Color** as variant options; honor the client's option order (e.g. Color → Size).
4. **Images** to the client's spec (e.g. 500×500 pad-to-square white, resize, re-host to the Shopify CDN).
5. **Stock** = supplier − buffer; in practice a fixed in-stock/out rule (e.g. in-stock→7, out→0). True-up if a real feed arrives.
6. **SKU prefix** per vendor, format `PREFIX_{style}_{colorcode}_{size}`.

## Steps

1. **Backup before any destructive change** (delete/purge/reprice). Keep full backups.
2. **Pipeline (resumable):** backup → fetch → transform (six rules) → images → import (state file) → retrofit if needed → smart collection (`vendor contains <Vendor>`) → verify.
3. **Verify:** image dims, markup math, prefix coverage, stock rule, duplicate handles/SKUs, no conflicts.
4. **Report:** colorful HTML+PDF (premium style: serif display + sans body, gradient masthead, colored cards) to the report destination. Spot-check 5 live product links for the client.

## Pitfalls

- The Admin API token can flap 401 for ~10–15 min → retry with exponential backoff; handle 429/500; ~2 req/s; ≤8 images per PUT.
- iCloud-evicted working files can stall reads when the drive is full — check the dataless flag first.
- Never embed the API token in reports or chat; reference the vault.
- Confirm a legacy line's markup factor before "correcting" it.

## Verification

- A sample of imported products matches all six rules (dims, math, prefix, stock, options).
- No duplicate handles/SKUs; smart collections resolve.
- 5 live product links spot-checked; report delivered with no secret strings.
