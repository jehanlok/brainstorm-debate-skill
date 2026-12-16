# Brainstorm Blueprint: SQLite (WAL/Litestream) vs. Managed PostgreSQL for a B2B SaaS MVP

> *Tactical engineering example generated using `skills/brainstorm-debate/SKILL.md` (Adaptive Output: omits multi-phase roadmap, resources, and milestones boilerplate).*

## 1. Grounding & Constraints
- **Goal:** Pick the right database for a solo-developer B2B SaaS MVP (<1,000 initial users) on a 30-day launch clock.
- **Constraints:** Solo dev; $0–$50/mo infra budget; Node.js/TypeScript stack.
- **Verified Context & Missing Baselines:**
  - SQLite WAL supports concurrent readers but strictly 1 concurrent writer; Litestream provides async S3 backup streaming (not active-active HA failover).
  - Managed Postgres (Neon scales to zero; Supabase Pro at $25/mo bundles Postgres + Auth + RLS + Storage + Realtime + `pgvector`) provides MVCC concurrent writes and single-schema migrations.
  - Missing baselines: write-to-read ratio, whether Auth/Storage/Realtime are already built, and enterprise compliance needs.

## 2. Debate Summary
### Top Visionary Proposals
- **Visionary A & B (SQLite Advocates):** Ship single-VPS SQLite + WAL + Litestream to R2 ($6–$12/mo `[Assumption]`) or DB-per-tenant SQLite (`/data/{orgId}.db`) for zero network hops, physical tenant isolation, and instant workspace snapshots (`VACUUM INTO`), keeping Drizzle ORM as an escape hatch.

### Sharpest Skeptic Critiques & Counter-Proposals
- **Risk (DB-per-Tenant Ops Trap):** Managing 200+ `.db` files `[Assumption]` requires custom migration orchestration, LRU handle eviction, dynamic Litestream configs, and breaks cross-tenant billing/admin queries—eating 7–10 days `[Assumption]` of a 30-day clock. → **Counter-Proposal:** Use a single Managed Postgres instance (Supabase $0–$25/mo or Neon) with `tenant_id` + Row-Level Security (RLS).
- **Risk (Rebuilding SaaS Glue Code):** SQLite is just a file; wiring B2B Auth, Storage, Realtime, and vector search separately eats 1–2 weeks `[Assumption]`. → **Counter-Proposal:** Use Supabase ($0–$25/mo) to get Postgres + Auth + RLS + Storage + `pgvector` out of the box within the $50/mo budget.
- **Risk (Weekend Migration Myth):** Merging N tenant SQLite files into typed Postgres with RLS under live traffic takes 2–3 weeks `[Assumption]`, not a weekend. → **Counter-Proposal:** Start on Managed Postgres unless you stick strictly to a **single** `.db` file and already have Auth/Storage wired.

### Rejected Paths (and Why)
- **Database-per-Tenant SQLite on Day 1:** Premature operational complexity for a 30-day solo MVP.

## 3. Final Recommendation & Blueprint
### Executive Summary
Choose **Managed PostgreSQL (Supabase Free/Pro $0–$25/mo, or Neon if you already have Auth/Storage)** for a 30-day B2B SaaS MVP. Your constraint is **engineering time, not a $25/mo hosting bill**—and avoiding bespoke multi-tenant SQLite orchestration plus getting Auth/RLS/MVCC out of the box saves 1–2 weeks `[Assumption]` of launch time.

### #1 Riskiest Assumption & 7-Day Kill Test
- **Load-Bearing Assumption:** Managed Postgres (Supabase/Neon) lets you ship core B2B features faster than local SQLite without hitting serverless connection-pooling or RLS friction `[Assumption]`.
- **Cheapest 7-Day Validation Test:** Time-box Day 1–2 to implement your core multi-tenant auth + 3 CRUD endpoints + 1 schema migration on Supabase/Neon.
- **Kill / Pivot Criteria:** If RLS policy debugging or connection pooling eats >1 full day on basic CRUD, switch immediately to a **single-file** SQLite + WAL + Litestream setup (no DB-per-tenant) on a $10/mo VPS `[Assumption]`.

### If/Then Decision Matrix (For Missing Baselines)
| If Your Reality Is... | Prioritize... | Why |
|---|---|---|
| **Need Auth, File Storage, Realtime, or `pgvector` in 30 days** | **Supabase ($0–$25/mo)** | Eliminates wiring 4–5 separate services inside a $50/mo budget. |
| **Already have Auth/Storage; want pure Postgres + preview branches** | **Neon (Free/Launch)** | Scales to zero when idle and provides Git-like DB branching. |
| **Zero-dependency single-VPS app, read-heavy, no B2B Auth/RLS needed** | **Single-file SQLite + WAL + Litestream** | Lowest latency and ~$10/mo `[Assumption]` flat cost without DB-per-tenant complexity. |

### Key Strategic Decisions
- Keep Drizzle or Prisma schema standard Postgres (avoid vendor-locked proprietary triggers where possible).
- Enforce `tenant_id` + RLS policies on every customer table from Day 1.

### Integrated Risk Mitigations
- Use transaction-mode connection pooling (Supavisor / Neon pooler) from Day 1 to prevent serverless connection exhaustion.

### Open Decisions for the User
- Are you deploying on serverless functions (favors Neon/Supabase pooler) or a persistent VPS (keeps single-file SQLite viable)?
