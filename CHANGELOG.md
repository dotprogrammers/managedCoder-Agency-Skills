# Change log

## December 12, 2026: nine session-harvested workflows

Added nine workflows harvested from a deep search of all Cindy sessions (new and earlier), bringing the standalone catalog to 51 workflows: [Work-Pattern Report](09-agency-brain-systems/43-work-pattern-report.md), [Live Progress Dashboard](05-team-leadership/44-live-progress-dashboard.md), [Model Fleet Cost Ops](08-finance-profitability/45-model-fleet-cost-ops.md), [Gated Cron Runbooks](09-agency-brain-systems/46-gated-cron-runbooks.md), [Client Handover Package](02-client-success/47-client-handover-package.md), [Workspace Consolidation](09-agency-brain-systems/48-workspace-consolidation.md), [Shopify Dropship Catalog Ops](04-delivery-operations/49-shopify-dropship-catalog-ops.md), [Daily SEO Blog Publisher](06-marketing-content/50-daily-seo-blog-publisher.md), and [Research Paper & Journal Writing](07-research-intelligence/51-research-paper-writing.md).

These were distilled from skills created in prior working sessions and generalized for a public library: client names, server addresses, credential paths and vendor-specific rules were removed or abstracted into per-client inputs. They are standalone reference workflows adapted from exercised session methods; static format checks and the original session runs are not evidence of cross-model reliability. No new category folders were added.

## December 12, 2026: session lessons to the library

Added [Session Lessons to Library & Marketplace](09-agency-brain-systems/42-session-learn-publish.md), bringing the standalone catalog to 42 workflows. Adapts an approved Cindy Learn draft into the repo format, updates catalog/changelog/README together, pushes only after approval, and publishes Cindy plugins as free review-gated listings — including honest handling of "paid after a trial" requests on a marketplace with no built-in billing.

Adapted from a Learn draft approved on 2026-12-12 in the source session (Parameter Wheeler plugin build and marketplace submission). The repo and marketplace steps were exercised once in that session; static format checks and a single exercised run are not evidence of cross-model reliability.

## November 12, 2026: relationship tiers

Added [Relationship Network Keeper](03-sales-pipeline/41-relationship-network-keeper.md), bringing the standalone catalog to 41 workflows. Sorts contacts into Network of 90, List of 20, or Lead before anything is drafted, so partners and clients stop getting cold pitches. Drafts 3 short relationship touches a day and proposes record updates for approval. Inspired by the network of 90 and list of 20 ideas from Book Yourself Solid.

## October 28, 2026: decision routing and follow-through

Added [Should This Reach the Owner?](01-owner-command/40-should-this-reach-the-owner.md), bringing the standalone catalog to 40 workflows. Distinguishes decisions awaiting approval, recorded decisions, execution evidence, and supported completion. Adds short follow-up drafts, preserves original deadlines, and keeps consequential actions reviewable.

The revised workflow was checked in eight anonymized AI regression scenarios with expected behavior observed. These checks do not establish live operational reliability or cross-model effectiveness. This addition is a standalone reference workflow, not a new plugin entry or live system connection.

## October 18, 2026: Agency Brain Kit

Added the [Agency Brain Kit](09-agency-brain-systems/brain-kit/README.md) and three skills, bringing the standalone catalog from 36 to 39 workflows:

- [Build the Brain](09-agency-brain-systems/37-build-the-brain.md): turn rough notes or an Agency Brain page file into source-backed company files. Marks unknown facts, separates Confirmed from Proposed, and previews before saving.
- [Ask the Brain](09-agency-brain-systems/38-ask-the-brain.md): answer from your own files with the file, entry and date. Says "Not in the Brain" instead of guessing and flags conflicts and old entries.
- [Brain Health Check](09-agency-brain-systems/39-brain-health-check.md): report entries past review, with no source, in conflict, or never confirmed. Reports only.

The kit is plain Markdown: no signup, no connection and no ManagedCoder product needed. Test cases and a fictional sample agency are in `tests/brain-kit-evals.json` and `tests/brain-kit-fixtures/`. The cases are defined but not yet run in a supported host, so they are not evidence of results.

These skills are not added to the plugin package.

## October 18, 2026: voice decisions and evidence checks

- Added [Voice Task Review](01-owner-command/36-voice-task-review.md), bringing the standalone catalog to 36 workflows. Work through one owner decision at a time and verify approved tracker changes.
- Updated [Next Meeting Prep Brief](01-owner-command/26-next-meeting-prep-brief.md) with invitation reconciliation, packet checks and dated commitment evidence.
- Updated [Competitor / Prospect Scan](07-research-intelligence/04-competitor-prospect-scan.md) with pasted-input support, dated offer comparisons, provider-claim labels and conflicting-price handling.

These are adapted operating workflows with synthetic examples. Static checks do not establish real-world effectiveness. This batch does not add plugin entries, change internal systems or publish website listings.

## October 10, 2026: Event Command Center

Added [Event Command Center](10-events/35-event-command-center.md): plan, promote, track and close out webinars, in-person and co-hosted events. New Events category. Catalog grows from 34 to 35.

This skill was not added to the plugin package or the website listing.

## October 2, 2026: accountability, outreach and two new workflows

The public catalog grew from 32 to 34 skills.

### Added

- [Partner Pipeline & Follow-Up](03-sales-pipeline/33-partner-pipeline-follow-up.md): identity checks, shared commitments, priority scoring and audience separation.
- [Weekly Marketing & Sales Review](06-marketing-content/34-weekly-marketing-sales-review.md): prior commitment review, evidence-based scorecards, pipeline movement, decision agendas and meeting closeout.

### Improved

- Manager Accountability Scorecard: separates weekly completion from backlog clearance; uses dated outcome evidence; includes N/A and UNKNOWN handling.
- Daily Task Triage: preserves missed recurring commitments and original deadlines; verifies ownership and acceptance before changes.
- ICP List Build: checks contact history and relationship ownership; holds unverified candidates; enforces campaign size and region criteria.
- Warm Lead Outreach, LinkedIn DM Outreach and Unique Cold Outreach: distinguish drafts from actual sends, avoid unsupported personalization claims and strengthen contact-history checks.
- Repaired relative connector links in affected catalog files and two existing YAML frontmatter errors.

[Implementation commit](https://github.com/shahedsj/managedCoder-Agency-Skills/commit/8577c2106e54498ef82d989cc941a07b5794aacc).

### Validation and limits

Changed files passed frontmatter and relative-link checks. The rewritten scorecard and new workflows passed a private-identifier scan. The existing plugin build check passed. These checks establish file and packaging consistency; they are not evidence of production results or model behavior across every workflow.

The two new skills are available in the GitHub catalog. They were not added to the six-workflow plugin package. This update did not publish a plugin-directory listing or update the ManagedCoder website resource listing.

### Visitor guide refresh

Added a clear project introduction and creator context, a full 34-skill catalog, category indexes and this change log. Updated the getting-started count and links so visitors can see what is available and choose a first workflow.
