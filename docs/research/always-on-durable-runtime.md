# Always-On Durable Runtime & Small-Budget Cloud Control Plane

> **Research Ticket:** Wayfinder #2 (`ZeleMate/plinth`)  
> **Scope:** Primary-source evaluation of durable runtime primitives, GA/Beta execution engines, and ~$5–$25/month cloud hosting for Plinth's always-on **Control Plane**.  
> **Policy Gate:** Strict **No-Alpha Stability Policy** (GA or actively maintained Beta only; zero Alpha, Preview, or Demo runtime dependencies).

## Executive Summary

For Plinth's working hypothesis (**Rust core + TypeScript UI/SDK**, cloud-first and local-capable within **$5–$25/month**), the strongest GA architecture is **an embedded single-node SQLite WAL engine in Rust (`rusqlite` or `sqlx` + `tokio`) paired with Litestream v0.5 (LTX) continuous replication to object storage**, hosted on either **Hetzner Cloud (~$6–$8/mo)** or **Fly.io (~$5–$12/mo for an always-on Control Plane + scale-to-zero Runners)**.

1. **Zero Alpha/Preview risk:** SQLite WAL, `rusqlite`/`sqlx`, `tokio`, and Litestream v0.5 (Apache-2.0) are all **GA**, avoid dual-runtime licensing friction, and compile into a single static binary with identical behavior locally (`plinth up`) and in the cloud.
2. **Why not Temporal or Restate in v0.1?** Although Temporal's native Rust SDK (`temporalio-sdk`) reached **GA on September 4, 2026**, self-hosted Temporal Server + Postgres requires **4 GB RAM minimum (8–16 GB recommended)**, consuming a small budget on idle orchestration overhead. **Restate Server 1.x** (GA, **BSL 1.1**) eliminates external databases via a single Rust binary, but pre-allocates ~4 GiB RAM by default (**~1.5 GiB minimum** even when tuned), its Rust SDK (`restate-sdk` v0.13.0) remains `0.x` **Beta**, and Restate Cloud Paid starts at **$300/mo**.
3. **Why not DBOS in Rust?** DBOS Transact's `dbos` Rust crate (`v0.6`) is explicitly classified **pre-production / Alpha** and is **disqualified** under Plinth's No-Alpha policy (only its TypeScript, Go, and Python SDKs are GA).
4. **Why is Cloudflare Workers + Durable Objects the runner-up?** SQLite-backed Durable Objects (10 GB/object), Alarms, and Cloudflare Workflows (`step.waitForEvent`) are all **GA** on the **$5/mo Workers Paid** plan with zero idle duration billing—but lock the **Control Plane** to V8/TypeScript isolates (`workers-rs` lacks mature Workers RPC and DO hibernation parity), forfeiting native Rust single-binary local parity.

---

## 1. Anthropic's Five Always-On Primitives

In *"Building always-on agents"* (William Hu, Claude Platform / Anthropic, November 13, 2026), Anthropic frames an "always-on" **Agent** as a user experience rather than a 24/7 busy-wait loop: **the Agent is asleep almost all of the time** at `$0` token cost and wakes into discrete, bounded **Runs** when triggered. Implementing this reliably in Plinth's **Control Plane** requires five durable primitives:

### 1.1 Event Inbox
- **Exact Mechanics:** All external triggers (webhooks, manual CLI/UI triggers, **Timer** firings, and human **Gate** resolutions) land first in a durable intake table rather than invoking an **Executor** directly. Inbound records carry a source idempotency key for deduplication, and the **Control Plane** enforces **strict single-worker-per-inbox serialization** (one active **Run** per **Agent** at a time).
- **Failure Modes & Mitigations:**
  - *Duplicate webhook retries:* Enforce a `UNIQUE(agent_id, source_key)` constraint so retries return `200 OK` idempotently without enqueueing a second **Run**.
  - *Concurrent wake races:* Two simultaneous events must never spawn two overlapping **Runs** mutating the same **Memory** files; acquire a durable per-**Agent** lease row atomically before dispatching a **Runner**.
  - *Head-of-line blocking:* If a **Runner** crashes or hangs mid-**Run**, an unexpired lease blocks the **Event Inbox**. Every lease requires a bounded `lease_expires_at` TTL renewed by heartbeats and reclaimed on expiry.

### 1.2 Timers
- **Exact Mechanics:** Combines recurring schedules (cron expressions) and **Agent**-registered one-shot follow-ups (*"check CI status in 2 hours"*). When due, a **Timer** enqueues a wake event into the **Event Inbox** rather than keeping an **Executor** context open.
- **Failure Modes & Mitigations:**
  - *Missed or double-fired Timers across restarts:* Persist `fire_at_ms` and transition `pending -> fired` inside the same ACID transaction that inserts into `event_inbox`.
  - *Thundering herd on host reboot:* Stagger overdue recurring **Timers** with jitter and enforce a max concurrency semaphore across **Runners**.
  - *Runaway self-waking loops:* An **Agent** repeatedly scheduling 10-second follow-ups burns API budget; enforce deterministic minimum **Timer** intervals and consecutive self-wake quota caps in the **Orchestrator**.

### 1.3 Memory
- **Exact Mechanics:** Persistent structured state and knowledge files (e.g., `MEMORY.md`, instructions, and task progress files) stored outside ephemeral **Run** transcripts. Because each **Run** starts with a fresh context window, Anthropic recommends keeping starting prompts lean, storing only facts the **Agent** cannot look up again, and structuring stable prefixes to maximize prompt caching across frequent wake-ups.
- **Failure Modes & Mitigations:**
  - *Context bloat & stale instructions:* Separate immutable policy/instructions from append-only **Memory** notes and machine-readable **Run State**; compact or archive stale entries periodically.
  - *Split-brain after partial crash:* If a **Run** edits a **Memory** file and crashes before updating **Run State**, the next **Run** sees partial progress. Scope file writes per **Run** or checkpoint **Memory** commits alongside **Run State** transitions.

### 1.4 Deferred Approvals (Permissions)
- **Exact Mechanics:** Unattended background execution combines three layers: (1) a **credential-injecting proxy** outside the **Runner** so raw secrets never enter the sandbox, (2) automated risk classifiers ("auto mode") for medium-risk actions, and (3) **deferred tool calls** (`defer` hook / `stop_reason: "tool_deferred"`). When a high-risk action hits policy, the **Control Plane** serializes the pending action and **Run State**, exits the **Run** cleanly at zero idle token cost, dispatches an approval request via the **Outbox**, frees host capacity for other **Agents**, and resumes via a new **Event Inbox** message once a human resolves the **Gate**.
- **Failure Modes & Mitigations:**
  - *Stale approvals:* External repo or infra state may change between pause and human approval. Include a state-precondition hash or diff summary at the **Gate** and re-validate before executing.
  - *Orphaned pending Gates:* Without an expiration **Timer**, a forgotten **Deferred Approval** lingers forever. Automatically attach a deadline **Timer** to every pending **Gate** (expire, remind once, or cancel cleanly).
  - *Duplicate side effects on resume:* Tag approved tool calls with an idempotency key so a crash immediately after execution does not re-trigger the approved action on retry.

### 1.5 Outbox
- **Exact Mechanics:** A dedicated outbound table and rate-paced dispatcher enforcing Anthropic's **"start quiet"** rule: **Runs** write candidate notifications, **Artifacts**, and **Deferred Approval** escalations to the **Outbox** rather than streaming raw intermediate thoughts. The dispatcher filters, batches, and paces delivery to CLI, UI, or chat notifiers.
- **Failure Modes & Mitigations:**
  - *Notification fatigue:* Chatty status pings cause users to mute the **Agent**. Default to silent completion unless an outcome, error, or **Deferred Approval** **Gate** requires attention, and coalesce bursts per **Agent** within a debounce window.
  - *Duplicate or out-of-order delivery:* Track `outbox_status` (`queued` / `sending` / `sent` / `failed`), sequence numbers, and per-channel idempotency keys where supported.

---

## 2. Maturity Audit Table (No-Alpha Stability Gate)

Every runtime component, SDK, and platform was verified against Plinth's **No-Alpha Stability Policy** (GA or actively maintained Beta behind clean interfaces only; zero Alpha/Preview/Demo dependencies).

| Component / Dependency | Category | Maturity Status | License | Verdict for Plinth | Primary-Source Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SQLite WAL (`rusqlite` / `sqlx`)** | Embedded State Engine | **GA** | Public Domain / MIT-Apache-2.0 | **Adopt (Primary)** | Mature Rust crates; `BEGIN IMMEDIATE` + WAL provides atomic single-writer transactions. |
| **Litestream v0.5.x (LTX)** | SQLite Replication / PITR | **GA** | Apache-2.0 | **Adopt (Primary)** | v0.5.0 introduced LTX page compaction (30s / 5m / 1h levels) for fast object-store PITR. |
| **PostgreSQL (`SKIP LOCKED` + `pg_cron`)** | Client-Server DB Queue | **GA** | PostgreSQL License | **Adopt (Scale-Up Seam)** | Standard transactional queue + cron; adds operational overhead on $5–$25 budgets. |
| **Cloudflare Durable Objects (SQLite) + Alarms** | Serverless Actor Runtime | **GA** | Managed Service (`workerd` Apache-2.0) | **Viable (TS-First Alt)** | SQLite-backed DOs (10 GB/object) reached GA Apr 7, 2025; storage billing live Jan 7, 2026. |
| **Cloudflare Workflows** | Serverless Durable Engine | **GA** | Managed Service | **Viable (TS-First Alt)** | GA Apr 7, 2025; `step.waitForEvent` (24h default, up to 365d); billing live Aug 10, 2026. |
| **Temporal Server + TypeScript SDK** | Durable Orchestrator | **GA** | MIT | **Defer (Too Heavy)** | Production self-hosting needs 4–16 GB RAM; Cloud is pay-per-action. |
| **Temporal Rust SDK (`temporalio-sdk`)** | Durable SDK (Rust) | **GA** | MIT | **Defer (Server Footprint)** | Public Preview May 7, 2026; reached **GA September 4, 2026**; still requires Temporal Server. |
| **Restate Server 1.x + TS SDK** | Durable Runtime (Single Binary) | **GA** | Server: **BSL 1.1** (4-yr Apache-2.0); SDK: MIT | **Defer (RAM + BSL)** | Zero external DB, Virtual Objects + Awakeables; ~1.5 GiB min tuned RAM; Cloud Paid $300/mo. |
| **Restate Rust SDK (`restate-sdk` v0.13.0)** | Durable SDK (Rust) | **Beta** (`0.x`) | MIT | **Watch Behind Interface** | Released v0.13.0 Oct 28, 2026; active `0.x` semver Beta. |
| **Turso Cloud + `libsql` crate (v0.10.x)** | Distributed SQLite | **GA** | MIT | **Optional Sync Tier** | Embedded Replicas; Developer plan ~$4.99/mo (annual); requires C toolchain to compile. |
| **Pure-Rust `turso` crate (ex-Limbo, v0.7.x)** | Embedded Rust SQLite | **Beta** (`0.x`) | MIT | **Watch (Do Not Core-Lock)** | No C compiler, async + opt-in MVCC (`BEGIN CONCURRENT`); still `0.x` Beta. |
| **CF `workers-rs` / `@cloudflare/actors`** | Rust/Actor Wrappers on CF | **Beta** | MIT / Apache-2.0 | **Avoid for Core** | `workers-rs` Workers RPC is experimental and DO hibernation across Wasm is clunky. |
| **LiteFS (Fly.io)** | FUSE SQLite Replication | **Beta (Maintenance)** | Apache-2.0 | **Reject** | Pre-1.0, active development slowed, **LiteFS Cloud** was sunset. |
| **DBOS Transact Rust crate (`dbos` v0.6)** | Postgres Durable Library | **Disqualified-Alpha** | MIT | **DISQUALIFIED** | Explicitly classified **pre-production** on docs.rs (`0.6`); breaking changes expected. |

---

## 3. State & Durable Execution Engine Comparison

### 3.1 Embedded SQLite WAL + Litestream v0.5 vs. Turso (`libsql`)
A single-node Rust **Control Plane** (`tokio`) backed by SQLite WAL implements all five primitives cleanly in **~15–40 MB idle RAM** with zero external database daemons:

```
  Webhooks / CLI / UI         Timers (sleep_until)
          │                            │
          ▼                            ▼
  ┌──────────────────────────────────────────┐
  │  Control Plane (Rust + SQLite WAL)       │
  │  ┌─────────────┐   ┌──────────────────┐  │
  │  │ Event Inbox │──▶│ Per-Agent Lease  │  │
  │  └─────────────┘   └────────┬─────────┘  │
  │                             ▼            │
  │  ┌────────────────┐  ┌───────────────┐   │
  │  │ Deferred Gates │◀─│ Orchestrator  │   │
  │  └───────┬────────┘  └──────┬────────┘   │
  │          ▼                  ▼            │
  │  ┌─────────────┐   ┌────────────────┐    │
  │  │   Outbox    │   │ Run State / DB │    │
  │  └──────┬──────┘   └────────┬───────┘    │
  └─────────┼───────────────────┼────────────┘
            │                   │ LTX (30s/5m/1h)
            ▼                   ▼
     UI / Chat / CLI      Litestream v0.5 ──▶ R2 / S3
```

```sql
-- Atomic Timer -> Event Inbox, Lease, Deferred Gate, and Outbox in SQLite WAL
-- 1) Timer firing and Event Inbox enqueue in one BEGIN IMMEDIATE transaction:
UPDATE timers
SET status = CASE WHEN cron_expr IS NULL THEN 'fired' ELSE 'pending' END,
    fire_at_ms = COALESCE(next_fire_at_ms, fire_at_ms)
WHERE status = 'pending' AND fire_at_ms <= :now_ms
RETURNING id, agent_id, payload_json;
-- Followed in the same commit by INSERT OR IGNORE INTO event_inbox (...)

-- 2) Exclusive per-Agent lease acquisition (prevents concurrent Runs):
INSERT INTO agent_leases (agent_id, run_id, lease_expires_at_ms)
VALUES (:agent_id, :run_id, :now_ms + :ttl_ms)
ON CONFLICT(agent_id) DO UPDATE
SET run_id = excluded.run_id,
    lease_expires_at_ms = excluded.lease_expires_at_ms
WHERE agent_leases.lease_expires_at_ms <= :now_ms;

-- 3) Deferred Approval Gate + Outbox emission (zero idle token burn while waiting):
INSERT INTO deferred_approvals (id, run_id, agent_id, action_json, precondition_hash, expires_at_ms, status)
VALUES (:gate_id, :run_id, :agent_id, :action_json, :precondition_hash, :expires_at_ms, 'pending');
INSERT INTO outbox (id, agent_id, kind, payload_json, dedup_key, status)
VALUES (:outbox_id, :agent_id, 'approval_request', :card_json, :gate_id, 'queued');
```

- **Zero-polling Timer wakeups:** A single `tokio` scheduler task computes `MIN(fire_at_ms)` for `pending` **Timers**, sleeps via `tokio::time::sleep_until`, and wakes early via an internal `tokio::sync::Notify` whenever a new **Timer** with an earlier deadline is inserted.
- **Crash recovery:** On startup, the **Control Plane** scans expired `agent_leases`, transitions interrupted **Runs** in **Run State** (retrying idempotent **Phases** or surfacing failures to the **Outbox**), re-queues unclaimed **Event Inbox** rows, and fires any overdue **Timers**.
- **PITR backups (Litestream v0.5 vs. Turso):**
  - **Litestream v0.5 (Recommended Default):** Runs alongside the binary and writes LTX transaction files (compacted across 30s, 5m, and 1h tiers) to Cloudflare R2 or S3, delivering fast Point-in-Time Recovery with zero runtime write latency overhead because SQLite writes remain local NVMe/SSD operations.
  - **Turso Cloud + `libsql` crate (`v0.10.x`, GA):** Offers Embedded Replicas (local sub-ms reads + remote primary writes) and a **$4.99/mo** Developer plan (billed annually), making it attractive if Plinth later needs multi-region read replicas. However, routing every **Event Inbox**, **Timer**, and lease write across the network adds round-trip latency and external SaaS dependency compared to local SQLite + Litestream. The newer pure-Rust **`turso` crate (`v0.7.x`, ex-Limbo)** eliminates C toolchain dependencies and adds opt-in MVCC (`BEGIN CONCURRENT`), but remains **Beta (`0.x`)** and should not sit on the critical core path yet.
- **Rust + TS Ergonomics:** `rusqlite` (pinned on a dedicated Tokio writer actor or `spawn_blocking`) or `sqlx` provides compile-time safety in Rust, while the TypeScript UI/SDK consumes typed HTTP/SSE/WebSocket endpoints. Identical code runs locally (`plinth up`) and in the cloud.

### 3.2 PostgreSQL (`FOR UPDATE SKIP LOCKED` + `pg_cron`)
- **Mechanics:** Multi-worker concurrency via `SELECT ... FOR UPDATE SKIP LOCKED`, recurring schedules via `pg_cron`, and ACID **Run State** + **Outbox** commits.
- **Managed vs. Self-Hosted on $5–$25/mo:**
  - **Neon (GA):** Generous free tier (100 CU-hours/project, 1 GB storage) and usage-based Launch/Scale (~$0.35/GB-mo + CU-hours), **but** scale-to-zero suspends compute when idle, breaking naive `pg_cron` or `LISTEN/NOTIFY` loops unless bridged by Neon Function Triggers or an external always-on wake loop.
  - **Supabase (GA):** Free tier **pauses after 1 week of inactivity** (disqualifying for always-on **Agents**); Pro starts at **$25/month**, consuming the entire budget before hosting the **Control Plane** or **Runners**.
  - **Self-hosted Postgres:** Fits on a $6–$7/mo 4 GB VPS, adding ~128–512 MB idle RAM and DBA maintenance. Best preserved behind a `ControlPlaneStore` trait as Plinth's multi-node scale-up path.

### 3.3 Cloudflare Durable Objects (SQLite) + Workflows
- **Mechanics:** One SQLite-backed Durable Object per **Agent** yields automatic single-threaded concurrency, up to **10 GB** embedded SQLite storage, `setAlarm()` **Timers**, and zero duration billing while hibernating. **Cloudflare Workflows** (`step.waitForEvent`) natively pauses **Deferred Approvals** up to 365 days.
- **Trade-offs:** Active step CPU caps (30s default, **5 min max**), no native Linux subprocesses inside Workers, V8/Cloudflare lock-in, and **immature Rust support** (`workers-rs` has experimental Workers RPC and awkward Wasm DO hibernation). Strongest option *only* if Plinth adopts a TypeScript-first **Control Plane**.

### 3.4 Restate (Server 1.x + SDKs)
- **Mechanics:** Single Rust binary with embedded RocksDB; **Virtual Objects** provide keyed single-writer locks + KV state, and **Awakeables** pause cleanly for **Deferred Approvals**.
- **Trade-offs:** Default memory pools allocate ~4+ GiB RAM (**~1.5 GiB minimum** when clamped via `restate.toml`: `rocksdb-total-memory-size = "512 MiB"`, `admin.query-engine.memory-size = "128 MiB"`, `bifrost.record-cache-memory-size = "64 MiB"`), disqualifying 256–512 MB micro-VMs. `restate-sdk` (Rust v0.13.0) is still `0.x` Beta, Restate Cloud Paid starts at **$300/mo** (Free tier retains data only 1 day), and the server uses **BSL 1.1** (converting to Apache-2.0 after 4 years).

### 3.5 Temporal & DBOS Transact
- **Temporal:** Even with `temporalio-sdk` (Rust, MIT) reaching **GA on September 4, 2026**, self-hosted Temporal Server (Frontend, History, Matching, Worker services + Postgres) requires **4 GB RAM absolute floor (8–16 GB recommended)** for production history caching—too heavy in RAM and ops for an indie $5–$25/mo **Control Plane**.
- **DBOS Transact:** Excluded for Rust because the `dbos` Rust crate (`v0.6`) is pre-production/Alpha.

---

## 4. Small-Budget Cloud Hosting (~$5–$25/mo)

An always-on **Control Plane** needs cheap idle RAM/disk and fast wake latency while delegating heavy tool execution to scale-to-zero **Runners**.

| Provider | Concrete 2026 Pricing | Idle Resource Usage & Wake Latency | Storage, Backups & HA Trade-Offs | Monthly Cost Estimate (Control Plane + DB + Backups) |
| :--- | :--- | :--- | :--- | :--- |
| **Hetzner Cloud (VPS)** | **CX23** (2 vCPU, 4 GB RAM, 40 GB SSD): **~€5.49–€5.99/mo** (~$6–$6.50) w/ IPv4; **CAX11** (2 ARM vCPU, 4 GB RAM, 40 GB NVMe): **€6.49/mo** (~$7.10). | Always-on (**0 ms** wake latency). Lean Rust **Control Plane** idles at <1% CPU / <50 MB RAM, leaving >3.5 GB headroom. | Automated daily backups: **+20% server cost** (7 rolling slots); manual snapshots: **€0.0143/GB/mo**; block volumes: **€0.0572/GB/mo**. Single-AZ (pair with Litestream to R2 for PITR). | **~$7–$9/mo** (CX23/CAX11 + 20% backups + <$0.50 R2 storage). |
| **Fly.io** | Free tier grants **$5/mo credit**, then pay-as-you-go: `shared-cpu-1x` 256 MB (**~$2.19/mo**), 512 MB (**~$3.69–$4.39/mo**), `shared-cpu-2x` 1 GB (**~$6.70/mo**). Dedicated IPv4 **$2/mo** (shared IPv4/IPv6 free). | `auto_stop_machines`: `stop` incurs **3–10+ s** cold start; `suspend` (RAM snapshot) wakes in **a few hundred ms** ($0 compute, **$0.15/GB/mo** rootfs). Keep **Control Plane** always-on (~$4/mo) so internal **Timers** fire; scale **Runners** to zero. | Fly Volumes **$0.15/GB/mo** (billed even when stopped); snapshots **$0.08/GB/mo** (10 GB free). LiteFS Cloud sunset (use Litestream v0.5). Native Machines API for ephemeral cloud **Runners**. | **~$5–$12/mo** (512 MB always-on Control Plane + 5 GB volume + R2 + bursty scale-to-zero Runner Machines). |
| **Cloudflare Workers + DO + Workflows** | **Workers Paid: $5/mo** base (10M Worker reqs, 30M CPU ms, 1M DO reqs, 400k GB-s DO duration, 5 GB DO SQLite, 25B row reads, 500k Workflow steps, 1 GB Workflow state). | Hibernating DOs cost **$0 duration** while asleep; wake latency is single-digit milliseconds via `setAlarm()` or HTTP. | Platform-managed replicated storage ($0.20/GB-mo overages). Locks **Control Plane** to TypeScript/V8 isolates (no native Rust binary or subprocess **Runners**). | **$5–$8/mo** (+ external cloud **Runner** cost if containers are needed). |
| **Railway** | **Hobby: $5/mo** (includes $5 usage credit; ~$20/vCPU-mo, ~$10/GB-RAM-mo per-second billing). | **Serverless / App Sleeping** drops compute to $0 when idle and wakes on HTTP; an always-on **Timer** loop in lean Rust (~32 MB RAM) stays inside the $5 credit. | Volumes **$0.15/GB/mo** (up to 5 GB on Hobby). Simple Git-push DX; single-region volumes; pair with Litestream to R2 for PITR. | **$5–$10/mo**. |
| **Render** | **Starter Web/Worker: $7/mo** fixed (0.5 CPU, 512 MB RAM) + **Render Postgres: $6/mo** (256 MB RAM) + **$0.30/GB/mo** DB storage. | Free web tier sleeps after 15m (**~60 s** cold start) and disallows persistent disks & background processes. Paid tiers **never sleep**. | Persistent Disks **$0.25/GB/mo**; attaching a disk locks the service to **1 instance** and requires a paid tier. | **$13–$16/mo** (Starter + Disk or Starter + Postgres). |

---

## 5. Recommended Reference Architecture for Plinth v0.1

1. **Core Engine (`ControlPlaneStore` trait):** Implement Plinth's **Event Inbox**, **Timers**, **Run State**, **Deferred Approvals**, and **Outbox** on **SQLite WAL (`rusqlite` / `sqlx`)** + **Litestream v0.5 (LTX -> R2/S3)** inside a single `tokio` Rust binary. Keep the trait boundary narrow so **PostgreSQL (`SKIP LOCKED`)** or **Restate** (if `restate-sdk` reaches 1.0 GA) can be added later without touching **Workflow**, **Orchestrator**, or **Executor** logic.
2. **Hosting Topology (Control Plane + Scale-to-Zero Runners):**
   - **Default Small-Budget Choice (Hetzner CX23/CAX11, ~$7–$9/mo):** Always-on 4 GB RAM VPS running the Rust **Control Plane** + **Litestream**, with ample local RAM for containerized/sandboxed **Runners** or outbound calls to remote **Runners**. Automated daily Hetzner backups (+20%) cover full-disk recovery while Litestream LTX covers continuous point-in-time DB recovery.
   - **Scale-to-Zero Cloud-Native Choice (Fly.io, ~$5–$12/mo):** Always-on 512 MB **Control Plane** (`~$3.69–$4.39/mo`) + 5 GB Volume (`$0.75/mo`) + Litestream to R2, spawning ephemeral scale-to-zero **Fly Machines** per **Run** as isolated **Runners** (`stop` or `suspend` between **Runs**, incurring `$0` compute while sleeping).
   - **Local-Capable Hybrid:** Because the **Control Plane** exposes outbound-connecting **Runner** registration (WebSocket/HTTP over TLS), a user's workstation can attach as a local **Runner** for **Subscription Harness Adapters** (BYOS) or local models while the cloud **Control Plane** owns durable **Timers** and **Event Inbox** state.
3. **Deterministic Safety & Budget Invariants:**
   - **Credential isolation:** Route all external API and LLM calls through an out-of-sandbox credential-injecting proxy so **Runners** never read raw secrets.
   - **Lease & Timer caps:** Bind TTL leases (`agent_leases`) to every active **Run**, enforce minimum **Timer** intervals and max consecutive self-wake counts, and attach expiration **Timers** to every **Deferred Approval** **Gate**.
   - **Quiet-by-default Outbox:** Batch non-urgent **Artifacts** and progress updates into digest intervals, escalating immediately only on **Deferred Approvals** or terminal **Run** failures.

---

## 6. Architectural Trade-Off Summary for Downstream Decisions

- **Single-node vs. Multi-node:** Embedding SQLite WAL trades horizontal multi-writer **Control Plane** scaling for zero idle DB cost, zero network hops on state transitions, and trivial local parity. Within a ~$5–$25/mo personal/indie budget, a single 4 GB VPS or 512 MB Fly Machine easily coordinates hundreds of sleeping **Agents** because sleeping **Agents** hold zero RAM and zero tokens.
- **TypeScript-first Pivot Condition:** Only if Plinth abandons a Rust **Control Plane** in favor of pure TypeScript/V8 edge deployment does **Cloudflare Workers + SQLite Durable Objects + Workflows ($5/mo)** overtake **SQLite WAL + Litestream**.
- **When to Revisit Restate / Temporal:** Re-evaluate **Restate** only once `restate-sdk` (Rust) hits `1.0` GA and if Plinth targets multi-node enterprise clusters with >=2 GiB RAM budgets; re-evaluate **Temporal** (`temporalio-sdk`) only when multi-team compliance and multi-region server operations justify >=8 GB RAM or Temporal Cloud spend.

---

## Primary Sources

- **Anthropic:** William Hu, *"Building always-on agents"*, Claude Platform / Anthropic (`claude.com`), November 13, 2026.
- **SQLite & Litestream:** Litestream v0.5.0 LTX Release Announcement (`https://fly.io/blog/litestream-v-0-5-0/`), Litestream Docs (`https://litestream.io`), `benbjohnson/litestream` (`https://github.com/benbjohnson/litestream`).
- **Turso / libSQL:** Turso Database & Rust SDK (`turso.tech`, `crates.io/crates/libsql`, `crates.io/crates/turso`), Turso Pricing (`turso.tech`).
- **PostgreSQL / Neon / Supabase:** Neon Serverless Postgres & Function Triggers Pricing (`neon.com`), Supabase Pricing (`supabase.com`).
- **Cloudflare:** Cloudflare Workflows GA & Durable Objects SQLite GA Changelog (April 7, 2025), Durable Objects SQLite Billing (Jan 7, 2026), Workflows Pricing & Step Limits (Aug 10, 2026) (`developers.cloudflare.com`), `@cloudflare/actors` & `workers-rs` (`github.com/cloudflare`).
- **Restate:** Restate 1.x Architecture, Memory Configuration (`restate.toml`), Licensing (BSL 1.1 / MIT SDKs), Cloud Pricing (`restate.dev`), `restate-sdk` v0.13.0 (`crates.io` / `docs.rs`, Oct 28, 2026).
- **Temporal & DBOS:** Temporal Rust SDK (`temporalio-sdk`) GA Release (September 4, 2026) & Self-Hosted Deployment Docs (`temporal.io`), `dbos` Rust crate `0.6` pre-production notice (`docs.rs`).
- **Cloud Hosting:** Hetzner Cloud Pricing, Backups & Snapshots (`hetzner.com`), Fly.io Machines, Volumes & Suspend Pricing (`fly.io`), Railway Pricing (`railway.com`), Render Pricing (`render.com`).
