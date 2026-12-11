---
name: gated-cron-runbooks
description: Design gated cron runbooks (process gate → silence token), audit scheduled-job sprawl in a jobs config, and migrate scheduled jobs between automation platforms safely. Use when creating/editing scheduled agent jobs, cleaning up duplicate or dead jobs, or moving automation between platforms. Not for one-shot reminders or generic crontab syntax questions.
---

# Gated Cron Runbooks

The house style for scheduled agent jobs is a **gated runbook prompt**, not a bare command. Proven across thousands of runs: a process gate prevents overlap, a silence token keeps routine runs quiet, and a constrained report format makes alerts scannable.

> Tool placeholders like `~~scheduler` mean whatever tool you've connected in that category. See [CONNECTORS.md](../CONNECTORS.md).

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ Write the gated runbook prompt from the template           │
│  ✓ Audit the jobs config for duplicates / expired one-shots   │
│  ✓ Migrate in a safe order with a 48 h clean-run overlap      │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~scheduler: install the routine with the same gate        │
│  + ~~Cindy: verify from run receipts, not schedule existence  │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

- The job's cadence, command, workspace path, and expected output shape.
- The all-good condition (silence) and the change condition (alert format).
- The owner's timezone (pin it in the schedule, don't infer it).

## Runbook template

```
<cadence> <job name>. Gate first: run `pgrep -f '<script pattern>' | wc -l` —
if the count is greater than 0, reply exactly NO_REPLY (a run is already in progress).
Otherwise run: cd <abs workspace path> && <command>
The script prints <expected output shape>.
If <all-good condition>, reply exactly NO_REPLY.
If <change condition>, reply with <one-line summary format>.
If the command exits non-zero, reply with a short report including the failing
component and the last few lines of its output.
Current time: <weekday, date, time> (<owner timezone>)
```

Why each part matters: the **gate** prevents overlapping runs; **NO_REPLY** keeps routine runs silent so the owner only sees actionable changes; the **constrained format** makes alerts scannable; the **pinned timezone** avoids drift.

## Steps

1. **Audit the jobs config:** back up first (timestamped `.bak-<reason>`). Count enabled vs disabled — disabled jobs are an audit trail; archive to a manifest, don't silently delete.
2. **Flag duplicates** (keep the enabled one, tombstone the rest), **expired one-shots** (past `at` jobs), and watches for finished sprints. Check stagger on hourly jobs hitting the same server.
3. **Migrate** each live job to the new platform's routine, keeping the same gate + silence semantics. Order: client-facing syncs first, then training/harvest, then housekeeping.
4. **Overlap:** keep old jobs disabled-but-present until the replacement has run clean for 48 h; then tombstone.
5. **Verify from receipts** (last run output), not from the schedule existing.

## Pitfalls

- A bare command without a gate will overlap on slow runs.
- Don't delete disabled jobs silently — they're the audit trail.
- Verify migration from actual run output, not from the job appearing in the new scheduler.

## Verification

- A manual run of the runbook produces NO_REPLY on the all-good path and the constrained alert on the change path.
- The backup exists; the manifest accounts for every disabled/duplicate job.
- The replacement's last receipt matches the expected output shape.
