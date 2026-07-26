# One Brain, One Claude — Umbrella Personality Plan (2026-07-26, rev 2)

**Status: AWAITING BIN'S REVIEW. Do not build from this document until approved.**

Supersedes-on-approval: the parked memory `BRAIN IMPROVEMENTS 7-26` (id `431014f6`, five-move roadmap).
Rev 2 integrates the fresh-context adversarial review (verdict on rev 1: STRUCTURAL, 2 blockers —
see companion `2026-07-26-brain-enhancement-plan-review.md` for the full findings and dispositions).

Thesis under test: *does the parked plan get us to an umbrella AI personality that holds the best
context for all of Bin's work — personal, professional, all projects — on every surface?*

**Verdict on the parked plan: STRUCTURAL — right diagnosis, wrong altitude.** The five moves fix
memory *retrieval mechanics on one surface*. The umbrella thesis is a *three-layer, every-surface*
problem, and the parked plan's highest-leverage move (a local SessionStart hook) strengthens the
one surface that is already strongest while leaving claude.ai, Desktop, mobile, Cowork, and remote
CCR sessions exactly as they are. This session — a remote CCR session that had to hand-search the
brain and hit the token cap on `identity_read` — is the live demonstration.

---

## Part 1 — Pressure-test findings (parked plan)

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
(Rev 2 honesty note: server-side delivery is *mechanical* only where a mechanism exists to carry
it — see the Delivery-honesty map in Part 2. The fix is to widen the mechanical channel, not to
relabel a nudge as a mechanism.)

### F3. The umbrella's entry point is already broken by weight
`identity_read` returns ~83KB: 44% raw journal text (36K chars), plus full-evidence opinion essays
and bin-model entries. Measured today: it **exceeded the remote tool-result token cap**, so a remote
session gets a file-dump it may never read — the guaranteed-load entry point silently fails exactly
where it's most needed. And it contains **zero situational context**: no hot memories, no alerts, no
project state. The entry point must become a *composed, token-budgeted bootstrap*, not a raw dump.

### F4. `cwd` keying doesn't generalize
Move 1 keys injection on working directory + active projects. claude.ai chat has no cwd. Keying must
be surface-agnostic: explicit surface/project/intent hints when available, `briefing`/`alert` tags,
recency, and hot-tier membership when not. (Rev 2: and the *mechanical* paths — hook, fleet — fire
before any user message exists, so they get a degraded generic digest by design; documented below.)

### F5. Move 3 (semantic) extends the wrong index
The local fastembed+sqlite index is per-machine. Adding brain memories to it gives semantic recall
to one box. For the umbrella, semantic recall must be **server-side: pgvector in the Supabase brain**
— already scoped and deferred on 2026-06-10 pending an embedding-key decision. The corpus is small;
backfill is under a dollar, ongoing cost is cents. Real-dollar external-API spend is Bin's call.

### F6. Move 2's tag taxonomy is half-inert — with one correction
`memory_recall` is FTS over **content only; tags are unsearchable** by the model. The situation-keyed
**first line** is the load-bearing half of Move 2 for model-initiated search. *Correction from
review:* the server-side composer is SQL and CAN filter on tags directly — so tags remain fully
functional as bootstrap-scoring inputs even though they are dead weight for model-side FTS.

### F7. No corpus retrofit
A forward-only convention leaves the entire back-catalog keyword-locked — including the exact
orphaned-process memory whose miss motivated the plan. A one-time retrofit is required, done under
archive-not-delete law (supersede + demote, original id and created_at preserved in metadata,
Bin-reviewable manifest before apply).

### F8. "All my work" collides with the Servier quarantine
The quarantine is absolute and correct. Resolution, stated explicitly and **mechanized** (review
finding 10): the umbrella is federated. The personality layer spans everything; the data layer is
cloud-brain for everything non-Servier plus a local Servier digest file that ONLY the local
SessionStart hook merges in (when cwd is a Servier context). Servier bytes never transit the edge
function. Recommendation: keep the quarantine.

### F9. Noise risk is named but not mechanized
Required: a **hot-tier budget** enforced **server-side at store/promote time** (review finding 6 —
a nightly Windows task as the only guard re-creates the single-box failure mode this plan exists to
kill; the dreaming agent keeps the *qualitative* pick-what-demotes role, server enforcement is the
backstop), plus a hard token budget on the bootstrap payload, explicitly probed against caps.

### F10. Move 4 builds on an unvalidated gate
The Saturday graduation gate is unproven live (RED-SIGNAL-WORK-DONE, 7/25); first clean validation
expected 2026-08-01. Sequence graduation after it. Collapse CLAUDE.md to the single winning copy
(Global) first — graduating into a drifting pair propagates drift.

### F11. Identity is currently *distorted* on remote surfaces
The committed-but-undeployed brain-mcp fix means remote journal slices still surface dream-log
heartbeats. Every remote surface reassembles Claude from polluted input today. **Deploys at Phase 0
gate clearance** (review finding 5 — it is zero new code; holding it to mid-Phase-2 contradicted
this plan's own P0 claim).

### F12. No feedback loop — and the loop must have producers, not just consumers
Metrics with named consumers AND named producers (review findings 8–9): per-surface bootstrap
coverage, by-id fetch utilization (measurable only once `memory_get` exists), writes-per-surface,
and a missed-memory incident log whose producers are (a) a one-word Bin-invoked command and (b) a
nightly dreaming-agent transcript scan — never "hope the session notices its own miss."

### F13. The thesis also needs a WRITE path (review finding 7)
Delivery-only fixes make the umbrella hold the best context only for work done where write
discipline is enforced (the local fleet). Remote sessions must be nudged to write durable learnings
back (server instructions), and writes-per-surface must be measured. **External ingestion (email/
calendar/drive) is explicitly a named decision, not an omission** — gate item 6.

---

## Part 2 — The fixed architecture: One Brain, One Claude

```
┌─────────────────────────────────────────────────────────────┐
│  L3 DELIVERY                                                │
│  brain_bootstrap — one composed, token-budgeted digest      │
│  from ONE server-side composer (brain-mcp), delivered via:  │
│   · MECHANICAL: local SessionStart hook (GET /bootstrap)    │
│   · MECHANICAL: fleet prepend (same endpoint, env-var       │
│     dedupe so hook+prepend never double-inject)             │
│   · MECHANICAL: first-tool-result piggyback — ANY brain     │
│     tool call in a fresh MCP session carries the digest     │
│   · NUDGE: server instructions "bootstrap first / store     │
│     learnings before ending" (claude.ai/Desktop/mobile)     │
├─────────────────────────────────────────────────────────────┤
│  L2 CONTEXT                                                 │
│  situation-keyed writes · memory_get(id) read path ·        │
│  server-side semantic recall (pgvector hybrid, FTS          │
│  fallback) · hot tier budgeted server-side · graduation     │
│  into doctrine (post-8/1) · corpus retrofit                 │
├─────────────────────────────────────────────────────────────┤
│  L1 IDENTITY                                                │
│  autobiography · traits · opinions · bin-model as           │
│  regenerated digests (dreaming agent maintains) w/          │
│  id-pointers; full text via memory_get                      │
│  federation: Servier merged locally by the hook only        │
└─────────────────────────────────────────────────────────────┘
```

**The one structural idea** stands: a single server-side composer every path consumes, so local and
remote drift is bounded (hook cache ≤ 24h, labeled *bounded* drift — not "never," per review). What
rev 2 changes is honesty and mechanics of delivery:

### Delivery-honesty map (which paths are mechanical vs. hope)
| Path | Class | Notes |
|------|-------|-------|
| Local Claude Code + `claude -p` fleet | **Mechanical** | SessionStart hook stdout injection; fleet sets env var so the hook is the single injector (no double-inject) |
| Any session that touches ANY brain tool | **Mechanical** | first-tool-result piggyback: brain-mcp detects a fresh MCP session and appends the compact digest to the first tool result, whatever the tool | 
| claude.ai / Desktop / mobile / Cowork, zero brain calls | **Nudge only** | server instructions; injection of instructions is VERIFIED on Code/CCR, **unverified on claude.ai/Desktop/mobile — 2.5 must verify before 2.3 is called done** |
Residual honesty: a remote session that never touches the brain at all gets nothing. That gap is
measured (coverage metric), not hidden — and it is why the write-nudge and piggyback exist: one
brain touch, ever, is enough to deliver the umbrella.

### brain_bootstrap specification (target ≤ ~4K tokens, hard-capped server-side, cap probed by test)
Interfaces: MCP tool `brain_bootstrap` **and** plain HTTPS `GET /bootstrap` (bearer key, stored in
the FairHaven credential store) so PowerShell clients don't need an MCP handshake (review finding 3).
Input (all optional): `{ surface, project, intent }` — hook supplies cwd-derived project only; fleet
supplies agent name; chat surfaces may supply nothing. **Degraded mode is explicit:** with no hints,
sections 4–5 rank by tags (`briefing`/`alert`) + tier + recency only.
Output sections, in order:
1. **Identity digest** — autobiography abstract (~300 tokens) + trait one-liners
2. **Stances** — each opinion as one line + `id:` pointer
3. **Calibration** — top bin-model patterns as one-liners + `id:` pointers
4. **Situation** — top ~10 hot memories: tag-scored (SQL-side; tags work here even though model-side
   FTS can't see them) > FTS on project/intent > recency; rendered as first-line hook + `id:`
5. **Open loops** — items whose `metadata.verify_by` / `metadata.remind_at` (NEW structured fields —
   defined in 2.2, existing prose reminders migrated in the Phase 4 retrofit) fall ≤ 48h out
All `id:` pointers dereference via **`memory_get(id)`** — a NEW tool (review blocker 2: no by-id
read path exists today; without it every pointer in this spec is decorative). Server logs by-id
fetches; that log is the utilization metric's substrate.
Digest freshness: the dreaming agent regenerates the §1–3 digests whenever opinions/bin-model/
autobiography change (review finding 11 — static digests would reintroduce personality drift behind
a fresh-looking bootstrap).
`identity_read` remains for deep reads, recomposed (journals out — behind `journal_read`; essays
behind pointers).

---

## Part 3 — Execution plan (superpowers format)

### Phase 0 — Decisions + unblocking (Bin, ~10 min) — GATE, see Part 4
**On gate clearance, same day, before any Phase 1 work:** deploy the already-committed brain-mcp
journal/dream-log fix (zero new code; unblocks identity integrity on every remote surface).

### Phase 1 — Local wins (one sitting, FairHaven box; flag-gated until Phase 2 deploys)
| # | Task | Consumer |
|---|------|----------|
| 1.1 | Write convention live: every new memory's first line = `WHEN <situation> → <hook>` | future FTS searchers; bootstrap scorer |
| 1.2 | SessionStart hook: `GET /bootstrap` (bearer from credential store), cache-last-digest fallback (≤24h, bounded drift), **merges local Servier digest file when cwd is a Servier context** — Servier bytes never leave the box | every local interactive session |
| 1.3 | `run-agent.ps1`: set `BRAIN_DIGEST_INJECTED=1` env var; hook is the single injector for fleet runs too (no double-inject) | headless fleet runs |
| 1.4 | Local Servier digest file generator (small, local-only, quarantine-preserving) | 1.2 merge step |
*Moved out of Phase 1 (they are edge-function work, not local work — review finding 5): store-time
lint → 2.6; hot-budget enforcement → 2.7.*

### Phase 2 — The composer (one evening, brain-mcp edge function)
| # | Task | Consumer |
|---|------|----------|
| 2.1 | `brain_bootstrap` per spec: MCP tool + plain `GET /bootstrap`; hard token cap probed by test | all surfaces |
| 2.2 | `metadata.verify_by` / `remind_at` structured fields + §5 query | bootstrap §5 |
| 2.3 | **`memory_get(id)`** + server-side by-id fetch log | pointer dereference; metric 6.1 |
| 2.4 | First-tool-result piggyback: fresh MCP session ⇒ compact digest appended to first tool result, any tool | remote surfaces, mechanically |
| 2.5 | Server instructions: "bootstrap first; store durable learnings before ending a substantive session" — **verify instructions actually render on claude.ai + Desktop before flipping**; measure per-surface bootstrap-call rate as the release gate | remote clients |
| 2.6 | Advisory store-time lint on the `WHEN` convention (warn + ledger; never reject) | Saturday agent |
| 2.7 | Hot-tier budget enforced server-side at store/promote time (hard count per namespace); dreaming agent keeps the qualitative demote-selection role | bootstrap §4 quality |
| 2.8 | Recompose `identity_read` (journals out; essays behind pointers); digest regeneration wired to dreaming agent | deep-read callers; digest freshness |
| 2.9 | Verification: live calls from ≥3 surfaces (claude.ai, Desktop, one CCR session); latency + payload + instructions-render check | release gate |

### Phase 3 — Server-side semantic (one evening)
| # | Task | Consumer |
|---|------|----------|
| 3.1 | pgvector column + embed-at-store — **writes never blocked**: embed failure queues the row for the nightly backfill path (3.3) | recall quality |
| 3.2 | Hybrid `memory_recall` (FTS + vector), FTS-only fallback retained | every recall caller |
| 3.3 | Backfill embeddings for full corpus (est. < $1); doubles as the retry queue drainer | back-catalog reachability |
| 3.4 | Acceptance test = the original failing case: "podcast pipeline stuck process" must surface the orphaned-process memory | release gate |

### Phase 4 — Corpus retrofit (batch, overnight, Task-Scheduler job)
| # | Task | Consumer |
|---|------|----------|
| 4.1 | Batch agent drafts `WHEN` first-lines for non-conforming hot+warm memories **and** extracts prose reminder/verify dates into the new metadata fields → **manifest for Bin's review** (no writes) | Bin, then 4.2 |
| 4.2 | On approval: supersede-and-demote (new record carries original id + created_at in metadata; old demoted to cold, never deleted) | FTS + semantic searchers; bootstrap §5 |

### Phase 5 — Graduation loop (after 2026-08-01 gate validation)
| # | Task | Consumer |
|---|------|----------|
| 5.1 | Confirm the Saturday gate's first clean live run (8/1) | sequencing precondition |
| 5.2 | Wire recurrence-detected learnings → proposals as amendments to **existing** CLAUDE.md blocks (never auto-applied) | Bin's weekly review |

### Phase 6 — Metrics (with Phases 2–3, dashboard) — every metric has a producer AND a consumer
| # | Metric | Producer | Consumer |
|---|--------|----------|----------|
| 6.1 | Bootstrap coverage, split by surface: local = % of hook firings served fresh; remote = % of brain-touching sessions that received digest (piggyback or call) — **labeled as brain-touching only; sessions that never touch the brain are invisible and the label says so** | hook log + server log | dashboard |
| 6.2 | By-id fetch utilization (pointers followed per digest served) | memory_get server log | Saturday agent |
| 6.3 | Writes-per-surface (is the umbrella learning from remote work?) | memory_store server log | Saturday agent |
| 6.4 | Missed-memory incidents | (a) Bin-invoked one-word command files the record; (b) nightly dreaming transcript scan for facts Bin re-supplied that FTS finds in the brain | Saturday agent tuning |
| 6.5 | Never-recalled % vs 41.1% baseline | dashboard job (exists) | dashboard trend |

**Sequencing:** 0 (incl. same-day connector deploy) → 1 → 2 → 3 → 4 → 5, with 6 riding on 2/3.
Phases 1+2 are the spine; 3 makes it smart; 4 makes the past reachable; 5 makes it compound;
6 makes it falsifiable.

### Non-goals (each a decision, not an omission)
- Servier quarantine unchanged; federation via local-only hook merge is the design
- Fleet stays local (`claude -p` + Task Scheduler) — no cloud Managed Agents
- No new memory tiers, no deletion pathways (archive-not-delete stays law)
- **External-source ingestion (email/calendar/drive) is OUT of umbrella v1** — gate item 6 makes
  this Bin's explicit call; if wanted later it is a named Phase 7, not scope creep
- No upload/publish automation side-quests

### Risks & rollback
| Risk | Mitigation |
|------|-----------|
| Bootstrap injects noise every session | server-side hot budget (2.7) + hard cap (2.1) + per-surface kill switch; rollback = instructions revert + hook flag off |
| Remote surfaces never call anything | piggyback (2.4) converts any single brain touch into delivery; residual gap measured (6.1), not hidden |
| Edge-function latency at session start | measured in 2.9; hook cache fallback (≤24h, bounded drift) |
| Embedding vendor outage | writes never blocked (3.1); FTS fallback (3.2) |
| Retrofit corrupts provenance | manifest review before write (4.1); metadata carries original id/date (4.2) |
| Connector deploy regression | Phase 0 deploy is the already-reviewed committed fix only; new code lands in 2.x behind 2.9 verification |
| Composer forks / digests go stale | one composer server-side; digests regenerated by dreaming agent (2.8) |
| Windows box down ⇒ noise control dies | budget enforcement is server-side (2.7); dreaming's role is qualitative only |

---

## Part 4 — Decision gate for Bin (numbered, with recommendations)

1. **Deploy the committed brain-mcp journal fix?** — *Recommend: yes, same day as gate clearance.*
   Zero new code; remote identity is polluted until it ships.
2. **Embedding key for server-side pgvector?** — *Recommend: yes; Voyage or OpenAI small-tier.*
   Backfill < $1, ongoing cents; real-dollar external spend, so your call. A "no" degrades Phase 3
   to FTS-only — the umbrella still ships, dumber.
3. **Confirm federation: Servier stays local-only, merged by the hook, never transiting the edge
   function.** — *Recommend: confirm.*
4. **Collapse CLAUDE.md to the single Global copy?** — *Recommend: yes.* Precondition for Phase 5;
   ten-minute cleanup that ends a standing drift hazard.
5. **Approve the overall plan and the Phase 1–2 build?** — Phases 3–6 each get a one-line go/no-go
   later; approving 1–2 builds the spine.
6. **External ingestion (email/calendar/drive) in umbrella v1?** — *Recommend: OUT for v1.* The
   read/write/delivery spine must prove itself first; ingestion is a clean Phase 7 if wanted.

---

*Adversarial review: rev 1 verdict STRUCTURAL (2 blockers, 8 important, 5 minor) — full findings
and per-finding dispositions in `2026-07-26-brain-enhancement-plan-review.md`. All 15 findings are
integrated in this rev 2. Plan doc consumer: Bin (review), then the building session. Provenance:
live measurements this session — identity_read 83KB/cap-exceeded, connector schema verification
(no by-id read path), brain-consent repo inspection, mechanism-facts memories from the 7/25–7/26
wishlist record.*
