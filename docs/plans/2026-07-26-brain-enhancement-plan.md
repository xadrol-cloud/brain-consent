# One Brain, One Claude — Umbrella Personality Plan (2026-07-26)

**Status: AWAITING BIN'S REVIEW. Do not build from this document until approved.**

Supersedes-on-approval: the parked memory `BRAIN IMPROVEMENTS 7-26` (id `431014f6`, five-move roadmap).
Thesis under test: *does the parked plan get us to an umbrella AI personality that holds the best
context for all of Bin's work — personal, professional, all projects — on every surface?*

**Verdict on the parked plan: STRUCTURAL — right diagnosis, wrong altitude.** The five moves fix
memory *retrieval mechanics on one surface*. The umbrella thesis is a *three-layer, every-surface*
problem, and the parked plan's highest-leverage move (a local SessionStart hook) strengthens the
one surface that is already strongest while leaving claude.ai, Desktop, mobile, Cowork, and remote
CCR sessions exactly as they are. This session — a remote CCR session that had to hand-search the
brain and hit the token cap on `identity_read` — is the live demonstration.

---

## Part 1 — Pressure-test findings

### F1. Category error: retrieval ≠ umbrella
The parked plan is a memory-retrieval plan. An umbrella personality has three layers:
- **Identity** (who Claude is with Bin): autobiography, traits, opinions, bin-model — *exists, healthy*
- **Context** (what's true now): memories, project state, alerts — *what the five moves address*
- **Delivery** (how every surface receives both without model discipline) — *unaddressed*

The parked plan improves layer 2, touches layer 3 on one surface only, and never mentions layer 1.
All three must ship or the umbrella doesn't exist.

### F2. The fatal flaw: Move 1 is local-only, the thesis is every-surface
A SessionStart hook runs on the FairHaven Windows box. It cannot run on claude.ai web/mobile,
Claude Desktop, Cowork, or remote CCR sessions — the surfaces where "holds the best context"
matters most because they start coldest. Push-don't-pull is the right doctrine; the push must
therefore live **server-side, in the brain-mcp connector**, where every surface already connects.
The local hook becomes a thin client of the same server mechanism, not the mechanism itself.

### F3. The umbrella's entry point is already broken by weight
`identity_read` returns ~83KB: 44% raw journal text (36K chars), plus full-evidence opinion essays
and bin-model entries. Measured today: it **exceeded the remote tool-result token cap**, so a remote
session gets a file-dump it may never read — the guaranteed-load entry point silently fails exactly
where it's most needed. And it contains **zero situational context**: no hot memories, no alerts, no
project state. The entry point must become a *composed, token-budgeted bootstrap*, not a raw dump.

### F4. `cwd` keying doesn't generalize
Move 1 keys injection on working directory + active projects. claude.ai chat has no cwd. Keying must
be surface-agnostic: explicit surface/project/intent hints when available, `briefing`/`alert` tags,
recency, and hot-tier membership when not.

### F5. Move 3 (semantic) extends the wrong index
The local fastembed+sqlite index is per-machine. Adding brain memories to it gives semantic recall
to one box. For the umbrella, semantic recall must be **server-side: pgvector in the Supabase brain**
— which was already scoped and deferred on 2026-06-10 pending an embedding-key decision. The corpus
is small; backfill is under a dollar, ongoing cost is cents. This is a real-dollar external-API
decision (unlike Claude tokens, which are flat-plan), so it is Bin's call — but it should be made
once, correctly, not routed around with a local-only index.

### F6. Move 2's tag taxonomy is half-inert
`memory_recall` is FTS over **content only; tags are unsearchable** (verified mechanism fact from the
wishlist build). The situation-keyed **first line** is the load-bearing half of Move 2; the `trigger:`
tag is browsing metadata at best. Keep the first-line convention, demote the tag half to optional.

### F7. No corpus retrofit
A forward-only convention leaves the entire back-catalog keyword-locked — including the exact
orphaned-process memory whose miss motivated the plan. A one-time retrofit is required, done under
archive-not-delete law (supersede + demote, original id and created_at preserved in metadata,
Bin-reviewable manifest before apply).

### F8. "All my work" collides with the Servier quarantine
The quarantine is absolute and correct. Resolution, stated explicitly rather than left implicit:
**the umbrella is federated.** The personality (identity layer) spans everything; the data layer is
cloud-brain for everything non-Servier plus the local Servier store loadable only on local surfaces.
If Bin ever wants Servier context on other surfaces, that is a deliberate policy change — not scope
creep from this plan. Recommendation: keep the quarantine.

### F9. Noise risk is named but not mechanized
A push-based brain that injects noise is worse than a pull-based one — the plan says so, then
specifies no mechanism. Required: a **hot-tier budget** (bounded count per namespace), enforced by
the nightly dreaming agent (demote-never-delete), plus a hard token budget on the bootstrap payload,
explicitly tested against caps (the MEMORY.md 17KB silent-tail-drop lesson: caps must be explicit
and probed, not assumed).

### F10. Move 4 builds on an unvalidated gate
The Saturday self-improvement graduation gate is **unproven live** — the 7/25 run died with the
RED-SIGNAL-WORK-DONE signature; first clean validation is expected 2026-08-01. Wiring graduation
before the gate is proven stacks new machinery on unverified machinery. Sequence it after 8/1.
Additionally, graduating into CLAUDE.md while two drifting copies exist propagates drift; collapse
to the single winning copy (Global) first.

### F11. Identity is currently *distorted* on remote surfaces
The committed-but-undeployed brain-mcp fix means remote journal slices still surface dream-log
heartbeats as if they were real session journals. Every remote surface is reassembling Claude from
polluted input today. This deploy is a P0 of the umbrella plan, not a footnote.

### F12. No feedback loop
"Functionally central" is unfalsifiable as written. Required metrics, each with a named consumer:
never-recalled % (exists on dashboard), bootstrap-utilization (recalls-by-id that follow a bootstrap
injection), and a **missed-memory incident log** — every "the brain knew this and didn't surface it"
becomes a typed record the Saturday agent consumes for tuning. Per standing opinion: no consumer,
no action — every artifact below names its reader.

---

## Part 2 — The fixed architecture: One Brain, One Claude

```
┌────────────────────────────────────────────────────────────┐
│  L3 DELIVERY (new)                                         │
│  brain_bootstrap — one composed, token-budgeted call       │
│  served by brain-mcp; consumed identically by:             │
│   · claude.ai / Desktop / mobile / Cowork (MCP instr.)     │
│   · local Claude Code (SessionStart hook → same endpoint)  │
│   · headless fleet (run-agent.ps1 prepend → same endpoint) │
├────────────────────────────────────────────────────────────┤
│  L2 CONTEXT                                                │
│  situation-keyed writes · server-side semantic recall      │
│  (pgvector hybrid) · curated hot tier (budgeted) ·         │
│  graduation into doctrine (post-8/1) · retrofit corpus     │
├────────────────────────────────────────────────────────────┤
│  L1 IDENTITY                                               │
│  autobiography · traits · opinions · bin-model             │
│  compressed digests w/ id-pointers; full text on demand    │
│  federation: Servier stays local-only, by policy           │
└────────────────────────────────────────────────────────────┘
```

**The one structural idea:** a single server-side composer, `brain_bootstrap`, that every surface
calls first. One composer means local and remote can never drift; token-budgeting means it cannot
fail the way `identity_read` failed today; situational scoring means it carries context, not just
identity. Everything else in this plan either feeds that composer (writes, curation, semantics) or
consumes what it surfaces (metrics, graduation).

### brain_bootstrap specification (target ≤ ~4K tokens, hard-capped server-side)
Input (all optional): `{ surface, project, intent }`.
Output sections, in order:
1. **Identity digest** — autobiography abstract (~300 tokens) + trait one-liners
2. **Stances** — each opinion as one line + `id:` pointer (full essay via `memory_recall`)
3. **Calibration** — top bin-model patterns as one-liners + `id:` pointers
4. **Situation** — top ~10 hot memories scored by: `briefing`/`alert` tag > FTS match on
   project/intent > recency; each rendered as its first-line hook + `id:`
5. **Open loops** — anything tagged with a live reminder/verify date ≤ 48h out

`identity_read` remains for deep reads; the MCP server instructions change from "call identity_read
first" to "call brain_bootstrap first." Journal slices leave the bootstrap entirely (they are the
36K payload problem) and stay behind `journal_read`.

---

## Part 3 — Execution plan (superpowers format)

### Phase 0 — Decisions + unblocking (Bin, ~10 min) — GATE, see Part 4
No build happens until the gate clears. Items: connector deploy nod, embedding key, federation
confirm, CLAUDE.md collapse, graduation sequencing.

### Phase 1 — Local wins (one sitting, FairHaven box)
| # | Task | Consumer |
|---|------|----------|
| 1.1 | Write convention live: every new memory's first line = `WHEN <situation> → <hook>` | future FTS searchers; bootstrap scorer |
| 1.2 | Advisory lint in `memory_store` (warn + ledger non-conforming writes; never reject) | Saturday agent (reads the ledger) |
| 1.3 | Hot-tier budget: bounded hot count per namespace; dreaming agent enforces nightly by demotion | bootstrap §4 quality |
| 1.4 | SessionStart hook calling the (Phase-2) bootstrap endpoint, cached-last-digest fallback for offline | every local interactive session |
| 1.5 | `run-agent.ps1` prepends the same digest, keyed by agent name | headless fleet runs |
*1.4/1.5 land behind a flag and activate when Phase 2 deploys; the composer is built once, server-side.*

### Phase 2 — The composer (one evening, brain-mcp edge function)
| # | Task | Consumer |
|---|------|----------|
| 2.1 | Deploy the already-committed journal/dream-log connector fix | every remote surface (identity integrity) |
| 2.2 | Implement `brain_bootstrap` per spec; hard token cap; cap **probed by test**, not assumed | all surfaces |
| 2.3 | Update MCP server instructions: bootstrap-first | all remote clients |
| 2.4 | Compress `identity_read` composition (journals out; essays behind pointers) | any deep-read caller |
| 2.5 | Verification: live calls from ≥3 surfaces (claude.ai, Desktop, one CCR session); measure latency + payload | release gate |

### Phase 3 — Server-side semantic (one evening)
| # | Task | Consumer |
|---|------|----------|
| 3.1 | pgvector column + embed-at-store in brain-mcp (provider per Phase-0 decision) | recall quality |
| 3.2 | Hybrid `memory_recall`: FTS + vector, FTS-only fallback path kept | every recall caller |
| 3.3 | Backfill embeddings for full corpus (est. < $1) | back-catalog reachability |
| 3.4 | Verification: the orphaned-process memory must surface for the query "podcast pipeline stuck process" — the original failing case is the acceptance test | release gate |

### Phase 4 — Corpus retrofit (batch, overnight, Task-Scheduler job)
| # | Task | Consumer |
|---|------|----------|
| 4.1 | Batch agent drafts `WHEN` first-lines for non-conforming hot+warm memories → **manifest for Bin's review** (no writes) | Bin, then 4.2 |
| 4.2 | On approval: supersede-and-demote (new record carries original id + created_at in metadata; old demoted to cold, never deleted) | FTS + semantic searchers |

### Phase 5 — Graduation loop (after 2026-08-01 gate validation)
| # | Task | Consumer |
|---|------|----------|
| 5.1 | Confirm the Saturday gate's first clean live run (8/1) | sequencing precondition |
| 5.2 | Wire recurrence-detected learnings → proposals as amendments to **existing** CLAUDE.md blocks (never auto-applied; diagnose-prompt-before-prose rule) | Bin's weekly review |

### Phase 6 — Metrics (with Phases 2–3, dashboard)
| # | Task | Consumer |
|---|------|----------|
| 6.1 | Bootstrap-utilization: % of sessions whose recalls-by-id follow an injected pointer | dashboard; Saturday agent |
| 6.2 | Missed-memory incident type: session logs every "brain knew it, didn't surface it" | Saturday agent tuning |
| 6.3 | Never-recalled % tracked against the 41.1% baseline | dashboard trend |

**Sequencing:** 0 → 1 → 2 → 3 → 4 → 5, with 6 riding on 2/3. Phases 1+2 are the umbrella's spine;
3 makes it smart; 4 makes the past reachable; 5 makes it compound; 6 makes it falsifiable.

### Non-goals
- No change to the Servier quarantine (federation is the design, not a workaround)
- Fleet stays local (`claude -p` + Task Scheduler) — no cloud Managed Agents
- No new memory tiers, no deletion pathways (archive-not-delete stays law)
- No upload/publish automation side-quests

### Risks & rollback
| Risk | Mitigation |
|------|-----------|
| Bootstrap injects noise every session | hot budget (1.3) + hard cap (2.2) + per-surface kill switch; rollback = instructions revert to identity_read-first |
| Edge-function latency at session start | measure in 2.5; cache-last-digest fallback already in 1.4 |
| Embedding vendor dependency | FTS-only fallback path retained (3.2) |
| Retrofit corrupts provenance | manifest review before write (4.1); metadata carries original id/date (4.2) |
| Connector deploy regression | 2.5 three-surface live verification before instructions flip |
| Composer becomes a second drifting copy of identity logic | there is exactly one composer, server-side; local surfaces call it (1.4/1.5) |

---

## Part 4 — Decision gate for Bin (numbered, with recommendations)

1. **Deploy the committed brain-mcp journal fix?** — *Recommend: yes, immediately.* Zero new code;
   remote identity is polluted until it ships. (Unblocks 2.1.)
2. **Embedding key for server-side pgvector?** — *Recommend: yes; Voyage or OpenAI small-tier.*
   Backfill < $1, ongoing cents; real-dollar external spend, so your call. (Unblocks Phase 3.
   A "no" degrades Phase 3 to FTS-only — the umbrella still ships, dumber.)
3. **Confirm federation: Servier stays local-only.** — *Recommend: confirm.* The umbrella personality
   spans all work; the Servier data plane stays on FairHaven by policy.
4. **Collapse CLAUDE.md to the single Global copy?** — *Recommend: yes.* Precondition for Phase 5;
   ten-minute cleanup that ends a standing drift hazard.
5. **Approve the overall plan and Phase 1–2 build?** — Phases 3–6 can each get a one-line go/no-go
   later; approving 1–2 builds the spine.

---

*Adversarial review: see companion file `2026-07-26-brain-enhancement-plan-review.md` (fresh-context
reviewer verdict + fixes integrated). Plan doc consumer: Bin (review), then the building session.
Provenance: pressure test grounded in live measurements this session — identity_read 83KB/cap-exceeded,
brain-consent repo inspection, mechanism-facts memories from the 7/25–7/26 wishlist record.*
