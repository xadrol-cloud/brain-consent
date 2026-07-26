# Adversarial Review — Brain Enhancement Plan rev 1 (2026-07-26)

Fresh-context reviewer, superpowers pipeline. Reviewer independently verified: (a) the live
connector schemas (`memory_recall` = query/namespace/tier/max_results only; **no by-id read path
exists**), (b) MCP server-instructions injection is real on Code/CCR surfaces (observed live) but
unverified on claude.ai/Desktop/mobile, (c) the companion review file rev 1 cited did not yet exist.

## VERDICT on rev 1: STRUCTURAL
Two load-bearing elements broken as designed. Both fixed in rev 2 without teardown of the
composer spine. All 15 findings dispositioned below; rev 2 is the integrated result.

| # | Sev | Finding (compressed) | Disposition in rev 2 |
|---|-----|----------------------|----------------------|
| 1 | BLOCKER | Remote delivery via MCP instructions is model discipline rebranded — no server push exists in MCP; the plan rested the thesis on the one non-mechanical path | Delivery-honesty map added (mechanical vs nudge, per path); NEW mechanism 2.4 first-tool-result piggyback (any brain touch delivers the digest); per-surface bootstrap-call rate is a 2.5/2.9 release gate; instructions-render on claude.ai/Desktop must be verified before flip |
| 2 | BLOCKER | `id:` pointers are inert — no tool can fetch a memory by id; metric 6.1 counts calls that cannot be made | NEW tool `memory_get(id)` (2.3) + server-side by-id fetch log as the metric substrate |
| 3 | IMPORTANT | No callable endpoint for PowerShell clients (hook/fleet can't speak MCP handshake) | Plain HTTPS `GET /bootstrap` + bearer key alongside the MCP tool (2.1); key location named (FairHaven credential store) |
| 4 | IMPORTANT | Situational scoring has no inputs on mechanical paths (hook fires pre-message); §5 open-loops assumed a date field that doesn't exist | Degraded mode documented explicitly; `metadata.verify_by`/`remind_at` structured fields defined (2.2) with prose-reminder migration in retrofit (4.1) |
| 5 | IMPORTANT | Sequencing self-contradiction: "P0" connector deploy sat mid-Phase-2; "local" Phase 1 contained edge-function tasks | Deploy moved to Phase 0 gate clearance, same day; lint → 2.6, budget enforcement → 2.7; Phase 1 is now genuinely local |
| 6 | IMPORTANT | Cloud noise control hung on one Windows box's nightly task — recreates the single-point-of-failure the plan indicts | Hot budget enforced server-side at store/promote (2.7); dreaming keeps the qualitative role only |
| 7 | IMPORTANT | Thesis gap: no cross-surface write path, external ingestion absent and unnamed | Write nudge in server instructions (2.5); writes-per-surface metric (6.3); external ingestion made an explicit gate decision (item 6) + named Non-goal |
| 8 | IMPORTANT | Metric 6.2 (missed-memory) had a consumer but no producer | Producers named: Bin-invoked one-word command + nightly dreaming transcript scan (6.4) |
| 9 | IMPORTANT | Metric 6.1 denominator unmeasurable — server can't see sessions that never call it | Split denominators by surface; remote explicitly labeled brain-touching-only; coverage gap measured, not hidden (6.1) |
| 10 | IMPORTANT | Federation declared, not mechanized — nothing loaded the Servier store | Hook merges local Servier digest file when cwd is Servier context (1.2 + 1.4); Servier bytes never transit the edge function |
| 11 | MINOR | Identity digests had no maintainer → personality-freshness drift behind a fresh-looking bootstrap | Dreaming agent regenerates digests on change (2.8) |
| 12 | MINOR | Double injection on fleet runs (hook + prepend) | `BRAIN_DIGEST_INJECTED` env var; hook is the single injector (1.3) |
| 13 | MINOR | Embed-at-store couples writes to an external vendor outage | Writes never blocked; failed embeds queue for nightly backfill (3.1/3.3) |
| 14 | MINOR | "Local and remote can never drift" overclaimed vs its own cache fallback | Reworded to bounded drift, cache age capped ≤24h (1.2) |
| 15 | MINOR | Rev 1 footer cited this review file as already integrated before the review ran | This file now exists; rev 2 footer states verdict + integration honestly |

## What the reviewer confirmed sound (kept unchanged)
Composer-as-single-source; token-budgeted bootstrap replacing the 83KB dump; server-side pgvector
over local index; `WHEN` first-line convention with the tag half demoted for model-side FTS (and
the reviewer's correction that tags DO work SQL-side for the composer — folded into F6); manifest-
gated retrofit under archive-not-delete; post-8/1 gating of graduation; Phase 0 decision gate.
No doctrine violations found: quarantine untouched, fleet local, no deletion paths, the one
real-dollar decision routed to Bin.

*Consumer: Bin (review context for rev 2) + the building session (finding-level acceptance
criteria). Producer: fresh-context reviewer agent, this session, 2026-07-26.*
