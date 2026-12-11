---
name: workspace-consolidation
description: Inventory and consolidate a large historical workspace into the active project — dedupe zips/extracts, archive media, preserve runbooks, manifest before any move. Use when cleaning up, migrating working files, or reclaiming disk after a platform migration. Not for session/skill migration or deleting credentials.
---

# Workspace Consolidation

Make consolidation of a large legacy workspace safe and reversible. The iron rule: **manifest before mutation** — every move/delete is recorded and shown to the owner before execution. No silent deletes, and credentials are never touched.

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ Inventory + classify every top-level entry                 │
│  ✓ Write a manifest (source, dest, size, sha256, reason)      │
│  ✓ Archive over delete; keep the old workspace readable       │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~git host: preserve history when moving repos             │
│  + ~~Cindy: get owner approval on the manifest before moving  │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

- The legacy workspace root and the active project root.
- Confirmation of which dirs are credential/vault dirs (to inventory-only, never touch).
- Approval of the manifest before any move/delete.

## Iron rules

1. **Manifest before mutation:** every move/delete is written to a manifest (source, destination, size, sha256 for files <50 MB, reason) and shown to the owner before execution.
2. **Never touch** credential/vault dirs or token files — inventory their existence only.
3. Prefer **archive** (zip/tar to cold storage) over delete for anything client-related.
4. Keep the old workspace readable until the owner confirms the new layout works.

## Steps

1. **Inventory:** `du -sh <root>/* | sort -rh | head -40` for biggest dirs; list snapshot zips. Classify every top-level entry:
   - **keep-active:** live client work, runbooks, training pipeline.
   - **archive:** dated extracts and their zips, finished media sprints, old doc PDFs.
   - **dedupe:** zip + its extracted dir (keep extracted, archive zip), `*_fresh`/`*_2` copies, duplicate reports.
   - **review:** ambiguous dirs — open, decide with owner.
2. **Write the manifest** (markdown + machine-readable JSON); get owner approval.
3. **Move keep-active** into the active project under `projects/<name>/`, preserving git history where repos exist.
4. **Archive the rest** to `archive/<category>/` (compressed); update the manifest with final paths.
5. **Report reclaimed space;** verify a sample of moved files opens (read-back). Leave a `MOVED-FROM-LEGACY.md` pointer in the old root.

## Pitfalls

- iCloud-evicted ("dataless") files can stall reads when the drive is full — check the dataless flag before relying on contents.
- Never delete client-related material; archive it.
- Don't move credential dirs — inventory only.

## Verification

- Manifest count == moved count; no entry missing a destination.
- Spot-check 5 archived files (`unzip -t` / open) and 3 moved projects (build or entry file runs).
- Report before/after sizes, files moved/archived, duplicates removed, items awaiting owner decision.
