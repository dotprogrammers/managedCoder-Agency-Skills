---
name: session-learn-publish
description: Turn what a working AI session produced into shared library assets — adapt an approved learned skill into this repo's numbered workflow format, update the indexes, push after approval, and publish a Cindy plugin to the marketplace with honest billing handling. Use when the user says "push the learned skill to my repo", "add the new skills from this session", "save what we learned", "share this workflow", "upload the plugin to the Cindy marketplace", "publish free on the marketplace", or asks for "paid after a trial" / "paid after 1 hour" on a marketplace that has no built-in billing.
---

# Session Lessons to Library & Marketplace

Every working session ends with knowledge that dies in the chat: a production pipeline, a build recipe, a plugin. This workflow ships that knowledge twice — into this shared skill library as a numbered workflow, and (when a plugin was built) into the Cindy marketplace as a free, review-gated listing. It never invents steps that were not actually run, and it never promises billing the marketplace does not have.

> Tool placeholders like `~~git host` and `~~Cindy` mean whatever tool you've connected in that category. See [CONNECTORS.md](../CONNECTORS.md).

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ Paste the approved learned draft + the repo conventions    │
│  ✓ Get the adapted NN-slug.md and the exact index edits       │
│  ✓ Review everything before anything is committed             │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~Cindy: user-invoked /learn drafts the skill in a         │
│    separate review task; Forge packs/installs the plugin;     │
│    contribution tools submit the free marketplace listing     │
│  + ~~git host: clone, commit and push the approved workflow   │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

**Option A — Connected.** Say "push what we learned." I read the approved draft from your Skills directory, recompute the next workflow number from `CATALOG.md`, and prepare the commit for your approval.

**Option B — Paste it.** Give me the approved skill text (or the session summary) plus the target repo. I produce the adapted workflow file and the three index edits as reviewable diffs.

**Option C — Plugin only.** Say "publish the plugin." I skip workstream A and run workstream B below.

**Give me this once:** the destination repo and whether new category folders are allowed. A new category is a structural change to a shared library — it needs explicit approval, never a silent assumption.

## Step 1 — Verify the destination before touching it

Confirm the clone is clean, in sync with its remote, and pushable (`status`, `fetch`, `log -1 origin/main`). A fork of someone else's library is still a public library: check what its README and CONTRIBUTING say about additions before extending it.

## Step 2 — Recompute the number and choose the category

Read `CATALOG.md`; the next workflow number is the highest existing number + 1, global across categories. Never hardcode it. Choose the category folder whose existing workflows match the subject; if none fits, propose a new `NN-category` folder and get approval **before** pushing.

## Step 3 — Get an approved draft, not a raw session

In Cindy, `/learn` must be invoked by the **user**; the agent cannot self-invoke it. The draft is created in a separate review task and installed only after the user approves. Push only what was approved. If the session's real subject (e.g. a production pipeline) was not distilled, say so and offer a focused `/learn` with a description — do not fabricate the missing commands here.

## Step 4 — Adapt the draft to the repo format

One file: `NN-category/NN-slug.md`. Frontmatter is `name` (slug without number) + a trigger-rich `description` only — **no `version` field**. Body: `# Human Title`, a 2–3 sentence problem intro, the standalone/supercharged "How it works" box, "What I need from you", numbered steps with consequential actions kept reviewable, pitfalls, and a verification section. Use `~~connector` placeholders for connected tools.

## Step 5 — Update the three indexes together

- `CATALOG.md`: add the row under the right category heading; bump the title count and the intro count.
- `CHANGELOG.md`: dated entry at the top naming the addition, the catalog growth ("bringing the standalone catalog to NN workflows"), and a limits note (static checks and one exercised run are not cross-model reliability evidence).
- `README.md`: new "Latest update: <date>" section (demote the previous one to a dated subsection) and the workflow count in the "What is available today" table.

## Step 6 — Commit and push only after approval

`add` the workflow + the three indexes, commit with `Add NN-<slug>: <one-line summary>`, push to the default branch. Verify with `log --oneline -1 origin/main` showing the new commit. Report the commit and the public file link.

## Workstream B — Cindy plugin to the marketplace

1. **Pin the host.** Read the installed Cindy version and confirm the matching `vX.Y.Z` tag in `github.com/makecindy/cindy`; build against that exact API surface, not against `main`.
2. **Confirm the concept** with the user before scaffolding (source session: *Parameter Wheeler* — parameter wheels for video/audio/speech plus media player and code editor).
3. **Check billing reality before promising it.** As of the source session the Cindy marketplace accepts **free plugins only, after human review; no built-in payments or trial billing**. Re-check each run.
4. **Handle "paid after N hours" honestly.** Offer (a) a free listing, or (b) an in-plugin time-limited trial plus license keys sold outside Cindy. Never fabricate marketplace billing. Let the user choose; the source session chose **free**.
5. **Build through the authoring flow:** scaffold → implement → pack → install (user-requested) → verify through a real entry point → contribution pre-check → submit. Submission consumes the version number permanently; submit the final package (icon included), not a placeholder.
6. **Report the receipt, not a hope:** submission id, version, uploaded SHA, `reviewStatus`. Human review is not polled; the outcome appears in Cindy's plugin management page.

## Pitfalls

- `/learn` cannot be self-invoked; the draft lives in a separate review task and the push waits for approval.
- Answering one async question card can close its siblings — re-ask still-open decisions instead of assuming them.
- Repo workflows are single Markdown files, not Cindy `SKILL.md` directories; adapt, don't copy.
- The repo's `docs/plugin/PUBLISHING.md` targets the **OpenAI/ChatGPT** plugin directory — a different product and submission flow from the Cindy marketplace. Do not mix their steps.
- A marketplace listing under review can be cancelled and resubmitted as a new version if a defect is found; a decided version number cannot be reused.

## Verification

- Repo: `git log --oneline -1 origin/main` shows the `NN-slug.md` commit; catalog title count incremented; changelog carries the dated entry; README count matches.
- Plugin: the marketplace receipt shows `submitted_for_review` with the exact uploaded SHA; the listing, once approved, is free with no paid/trial claim.
