---
name: work-pattern-report
description: Produce a detailed, colorful work-pattern research report from a session archive and workspaces — corpus statistics, intent/theme mining, agent ecosystem map, project portfolio, skill audit, architecture synthesis. Use when asked to analyze sessions/agents/work patterns, research how the owner works, or build a full work-pattern report. Not for simple keyword lookups in history.
---

# Work-Pattern Report

Turn primary sources (session archive, automation config, workspaces, skill libraries) into a researched, visual report of how an agency actually works. The method is a five-stage scripted pipeline plus a leader synthesis pass, presented as a live dashboard.

> Tool placeholders like `~~session archive` and `~~Cindy` mean whatever tool you've connected in that category. See [CONNECTORS.md](../CONNECTORS.md).

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ Point the five stdlib scripts at your archive + workspaces │
│  ✓ Get five markdown sections + chart-ready JSON              │
│  ✓ Synthesize architecture + executive summary yourself       │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~session archive: refresh index/prompts before analysis   │
│  + ~~Cindy: present via the live-progress-dashboard workflow  │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

- The session archive location (an `index.jsonl` + `prompts.jsonl` pair) and whether to refresh it first.
- The automation config home (cron jobs, agent definitions) and the workspace root(s) to inventory.
- The skill roots to audit (project-level and user-level).
- Output directory for `analysis/*.md` + `data/*.json`.

## Steps

1. **Verify inputs exist** before running. Refresh the archive if newer sessions matter.
2. **Stage 1 — corpus stats:** timeline, cron families, tool usage, session counts.
3. **Stage 2 — themes:** an intent taxonomy (e.g. 16 themes) and per-chat classification.
4. **Stage 3 — ecosystem:** agents, providers, cron, server fleet. **Redact secrets here** before anything is published.
5. **Stage 4 — portfolio:** every workspace's size, file counts, titles, categories.
6. **Stage 5 — skills:** frontmatter inventory, domains, duplicates, gaps.
7. **Synthesis (leader work, not scripted):** read the five outputs, verify headline numbers against the JSON, write an `architecture.md` (layers: interaction → orchestration → model supply → execution → learning loop → knowledge) with a diagram, then an executive summary + roadmap grounded in computed figures.
8. **Present** via [live-progress-dashboard](../05-team-leadership/44-live-progress-dashboard.md); finish with a standalone HTML copy.

## Pitfalls

- **Redact secrets.** Historical prompts contain pasted API keys. Apply redaction before publishing; never quote keys. Rotate any key found in history.
- Distinguish cron runs from user chats (often 99%+ of sessions are cron). Never present cron volume as user activity.
- Timestamps are usually UTC; show local-hour histograms for the owner's timezone.
- Chart values must be real computed numbers — never invent series.

## Verification

- Every headline number in the summary matches a `data/*.json` value.
- No secret strings survive in any published markdown/HTML (grep for key patterns).
- The standalone HTML opens offline and every section has content.
