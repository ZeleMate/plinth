# Budget, Quota, and Cost Control Architectures for Hybrid BYOS and API Agents

> **Imported Research Baseline:** prior ticket #6 (`ZeleMate/plinth (imported research baseline)`)
> **Status:** Primary-source synthesis (imported research baseline)
> **Scope:** Metered API accounting & hard caps, Bring-Your-Own-Subscription (BYOS) quota & spillover governance, cross-provider prompt caching, context lifecycle economics, and deterministic runaway-loop circuit breakers.

## Executive Summary

A hybrid **Orchestrator** that dispatches **Phases** across both metered direct-API **Executors** (via our **Built-in Harness**) and flat-fee **Subscription Harness Adapters** (Claude Code, Codex CLI, Antigravity CLI) cannot rely on LLM self-restraint or a single undifferentiated "dollar budget" counter. Primary-source API specifications and production agent harnesses converge on a **two-layer deterministic control architecture**:

1. **Outer-Loop Policy & Ledger (Orchestrator + Run State):** Owns persistent per-**Phase**, per-**Run**, and daily workspace budgets, tracks metered spend (`actual_billed_usd`) strictly separately from subscription shadow estimates (`shadow_equivalent_usd`) and rolling quota snapshots (`used_percent`, `resets_at`), enforces wall-clock and diff-size guards inside the **Runner**, and routes rate-limit exhaustion to an explicit **Gate** by default so flat-fee subscriptions never silently spill over onto metered API billing.
2. **Inner-Loop Accounting, Caching & Circuit Breakers (Built-in Harness + Adapter Watchdogs):** Performs pre-flight token estimation and worst-case cost reservation before every API turn (eliminating post-flight overshoot), normalizes provider-specific token semantics (where Anthropic's `input_tokens` *excludes* cached tokens while OpenAI's and Gemini's *include* them), preserves deterministic `tools -> system -> messages` prefixes for 75%–95% prompt cache read discounts, favors fresh **Phase** contexts with structured **Artifacts** over indefinite compaction, and halts doom loops deterministically via action-observation repeat, failing-command, ping-pong, and blast-radius circuit breakers.

---

## 1. Metered API Accounting & Deterministic Hard Caps

### 1.1 Real-Time Streaming Usage & Cost Telemetry Across API Backends

Every major direct-API backend now exposes token-level usage inside streaming responses, but their field names, delivery timing, and **whether input totals include cached tokens** differ in ways that silently corrupt cost accounting if normalized naively.

| API Backend | Streaming Usage Delivery | Exact Input / Cache / Output Fields | Authoritative Cost Source | Rate-Limit & Spend Headers / Endpoints |
| :--- | :--- | :--- | :--- | :--- |
| **OpenRouter** (`POST /api/v1/chat/completions`, `POST /api/v1/responses`) | Final SSE chunk includes `usage` automatically (or via `usage: {include: true}` on legacy Chat Completions) | `input_tokens`, `input_tokens_details.cached_tokens`, `input_tokens_details.cache_write_tokens`, `output_tokens`, `output_tokens_details.reasoning_tokens`, `total_tokens`, `cost`, `is_byok`, `cost_details.upstream_inference_cost`, `cost_details.serverToolCost`, `cache_discount` | `usage.cost` real-time; reconcile asynchronously via `GET /api/v1/generation?id={id}` (`total_cost`, `native_tokens_prompt`, `native_tokens_completion`, `provider_name`) | `GET /api/v1/key` (`limit_remaining`); `POST/PATCH /api/v1/keys` (`limit`, `limit_reset`); HTTP `402` (credit cap), `403` (budget guardrail), `429` (`X-RateLimit-*`) |
| **Anthropic Messages API** (`POST /v1/messages`, `stream: true`) | `message_start` SSE event carries initial input/cache usage; `message_delta` carries cumulative `output_tokens` (and cumulative totals on newer specs) | `input_tokens` (**uncached suffix only**), `cache_creation_input_tokens`, `cache_read_input_tokens`, `cache_creation.ephemeral_5m_input_tokens`, `cache_creation.ephemeral_1h_input_tokens`, `output_tokens` | Client-side calculation from local versioned price table using exact token buckets; Claude Console Usage API/UI for org billing | `anthropic-ratelimit-*` headers (RPM, ITPM, OTPM, `retry-after`); **cache-aware ITPM** excludes `cache_read_input_tokens` from input rate limits |
| **OpenAI Responses & Chat Completions API** (`POST /v1/responses`, `POST /v1/chat/completions`) | Responses API emits `usage` in terminal `response.completed` event; Chat Completions requires `stream_options: {include_usage: true}` | `input_tokens` (**includes cached**), `input_tokens_details.cached_tokens`, `output_tokens` (**includes reasoning**), `output_tokens_details.reasoning_tokens`, `total_tokens` | Client-side calculation from local versioned price table (separate uncached input, cached input, output including reasoning) | `x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests`, `x-ratelimit-limit-tokens`, `x-ratelimit-remaining-tokens`, `x-ratelimit-reset-*`, `Retry-After` |
| **Google Gemini API** (`streamGenerateContent`) | Populated in `usageMetadata` on streaming response chunks (final chunk holds authoritative totals) | `promptTokenCount` (**includes cached**), `cachedContentTokenCount`, `candidatesTokenCount`, `toolUsePromptTokenCount`, `thoughtsTokenCount`, `totalTokenCount` | Client-side calculation from local price table + separate tracking for explicit `CachedContent` TTL storage fees if used | Standard HTTP `429` / `RESOURCE_EXHAUSTED` with retry metadata; per-project RPM/TPM/RPD quotas |

#### Critical Normalization Pitfalls for the Built-in Harness

1. **Additive vs. Inclusive Cached Input Counts (10x Accounting Bug Risk):**
   - **Anthropic:** `input_tokens` counts *only* uncached tokens after the last cache breakpoint. True total input tokens are:
     `total_input = input_tokens + cache_creation_input_tokens + cache_read_input_tokens`.
     Billing must also distinguish 5-minute cache writes (`1.25x` base input) from 1-hour cache writes (`2.0x` base input) via `usage.cache_creation` (`ephemeral_5m_input_tokens` vs. `ephemeral_1h_input_tokens`), while `cache_read_input_tokens` are billed at `0.1x` ([Anthropic Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)).
   - **OpenAI:** `input_tokens` already *includes* `input_tokens_details.cached_tokens`. Uncached billable input tokens are `input_tokens - cached_tokens` ([OpenAI Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching)).
   - **Gemini:** `promptTokenCount` already *includes* `cachedContentTokenCount`. Furthermore, `totalTokenCount = promptTokenCount + candidatesTokenCount + toolUsePromptTokenCount + thoughtsTokenCount`; `thoughtsTokenCount` (internal reasoning tokens) are billed as output tokens and must be included in cost and budget checks ([Gemini API GenerateContent](https://ai.google.dev/api/generate-content)).
2. **OpenRouter Native Tokenizers & Fallback Reconciliation:**
   - OpenRouter normalizes token counts in streaming responses and returns real-time `usage.cost` plus `cost_details.upstream_inference_cost` (and `serverToolCost` when metered server tools run). Because OpenRouter can route across fallback upstream backends or BYOK credentials (`is_byok: true`), the **Built-in Harness** should record the returned `id` (generation ID) in **Run State** so an optional post-**Phase** reconciliation step can audit exact billed `total_cost`, `native_tokens_prompt`, `native_tokens_completion`, and `provider_name` via `GET /api/v1/generation?id={id}` ([OpenRouter Usage Accounting](https://openrouter.ai/docs/use-cases/usage-accounting), [OpenRouter Generations API](https://openrouter.ai/docs/api-reference/generations)).
3. **Mid-Stream Aborts & Partial Billing:**
   - If the **Built-in Harness** cancels an HTTP stream mid-generation (e.g., wall-clock timeout or live output-token cap breach), upstream APIs still bill for the full prompt ingestion plus generated output tokens up to socket termination, yet the terminal SSE usage event may never arrive. The harness must fall back to its pre-flight prompt estimate plus a local token estimate of received chunks and flag the **Run State** usage entry as `reconciliation_status: "estimated_aborted"`.

---

### 1.2 Pre-Flight Token Estimation & Eliminating Post-Flight Overshoot

A well-documented failure mode of post-flight-only budget checks—explicitly noted in Claude Code's `--max-budget-usd` behavior—is **single-turn overshoot**: because spend is evaluated *after* the model call completes, a single call with a large uncached context and high `max_tokens` can overshoot a remaining cap substantially ([Claude Code Costs](https://code.claude.com/docs/en/costs)).

To enforce deterministic caps in the **Built-in Harness**, combine two-tier pre-flight estimation with worst-case budget reservation:

1. **Fast Local Pre-Check (Every Turn, 0 ms Network Latency):**
   - Estimate prompt tokens locally (`bytes / 3.5` conservative upper bound, or local tokenizer where available) before every API request.
2. **Exact Provider Token Counting (High-Water or Large-Payload Pre-Flight):**
   - Call the vendor's zero-inference token-counting endpoint whenever the local estimate exceeds 60% of the remaining **Phase** budget or context window, or before sending multi-modal/PDF **Artifacts**:
     - Anthropic: `POST /v1/messages/count_tokens` (accepts identical `system`, `tools`, `messages`, images, and PDFs as `/v1/messages`; free to call under separate rate limits) ([Anthropic Token Counting](https://platform.claude.com/docs/en/build-with-claude/token-counting)).
     - OpenAI: `POST /v1/responses/input_tokens` ([OpenAI Responses API](https://platform.openai.com/docs/api-reference/responses)).
     - Gemini: `countTokens()` ([Gemini API Tokens](https://ai.google.dev/gemini-api/docs/tokens)).
3. **Worst-Case Reservation & Dynamic `max_tokens` Clamping:**
   - Before issuing turn `t`, compute `min_turn_cost = estimated_input_cost` and `max_turn_cost = estimated_input_cost + (max_output_tokens * output_token_price)`.
   - If `min_turn_cost > remaining_budget`: **block pre-flight** and transition cleanly to a budget-exhausted **Gate**.
   - If `min_turn_cost <= remaining_budget < max_turn_cost`: either clamp `max_output_tokens` dynamically to `floor((remaining_budget - min_turn_cost) / output_token_price)` (if above a viable minimum like 512 tokens) or abort cleanly if the clamped ceiling would truncate tool JSON mid-call.
   - Upon stream completion, release the reservation and commit actual usage to **Run State** atomically.

---

### 1.3 Defense-in-Depth Hard Caps (Gateway + Orchestrator + Harness)

No single enforcement layer is sufficient against software bugs, concurrent **Runs**, or runaway loops. Enforcing caps at three independent boundaries guarantees bounded blast radius:

| Layer | Mechanism | What It Enforces | Primary Source / Reference |
| :--- | :--- | :--- | :--- |
| **Upstream Gateway (OpenRouter)** | Programmatic scoped API keys (`POST /api/v1/keys`, `PATCH /api/v1/keys/{hash}`) with `limit` and `limit_reset` (`daily`, `weekly`, `monthly` at midnight UTC); per-request `provider.max_price` (USD/M tokens ceiling); pre-flight `GET /api/v1/key` (`limit_remaining`) | Hard billing backstop outside our local process; returns HTTP `402` (credit limit) or `403` (guardrail budget) even if the local **Orchestrator** crashes or bugs out | [OpenRouter Limits](https://openrouter.ai/docs/api-reference/limits), [OpenRouter Provider Routing](https://openrouter.ai/docs/features/provider-routing) |
| **Outer-Loop Orchestrator (Run State + Local Ledger)** | Append-only local SQLite/JSONL ledger tracking per-**Phase**, per-**Run**, and rolling daily/monthly workspace spend (`USD`, tokens, wall-clock seconds, LLM call counts) across all concurrent **Runs** | Prevents N parallel **Phases** or retried **Runs** from multiplying spend; enforces wall-clock timeouts by sending `SIGTERM`/`SIGKILL` to **Runner** process groups | Standing repo constraint (`AGENTS.md`); SWE-agent `total_cost_limit` ([SWE-agent Config](https://swe-agent.com/latest/config/)) |
| **Inner-Loop Built-in Harness** | Pre-flight reservation, dynamic `max_tokens` clamping, streaming token watchdog, rate-limit header pacing (`anthropic-ratelimit-*`, `x-ratelimit-*`), and per-turn call ceilings | Eliminates single-turn overshoot and HTTP `429` retry storms; handles local zero-dollar models via `max_turns` / `max_calls` + wall-clock caps (matching SWE-agent's `per_instance_call_limit`) | [Anthropic Rate Limits](https://platform.claude.com/docs/en/api/rate-limits), [OpenAI Rate Limits](https://platform.openai.com/docs/guides/rate-limits), [SWE-agent Config](https://swe-agent.com/latest/config/) |

---

## 2. Subscription (BYOS) Quota & Rate-Limit Awareness

### 2.1 Official Telemetry & Exhaustion Signals Across BYOS Harnesses

Per our standing constraints, **Subscription Harness Adapters** must only invoke officially authenticated CLIs/SDKs (never token extraction or unofficial API scraping). Each official BYOS harness exposes meaningfully different cost, token, and quota-window signals:

| BYOS Harness | Official Headless Invocation | Structured Telemetry Fields | Native Budget / Turn Flags | Rate-Limit & Quota Exhaustion Signals |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Code** | `claude -p --output-format json` or `--output-format stream-json` (or Claude Agent SDK) | Final `result` event: `total_cost_usd` (**local API-list-price estimate even on Pro/Max/Ultra**), `usage`, `modelUsage` (per-model token breakdown), `num_turns`, `duration_ms`, `duration_api_ms`, `subtype` (`success`, `error_max_turns`, `error_max_budget_usd`) | `--max-budget-usd <float>`, `--max-turns <int>` | Streaming emits `rate_limit_event` frames; HTTP `429` / rolling 5-hour & weekly subscription window throttling; optional OTel (`CLAUDE_CODE_ENABLE_TELEMETRY=1`, must stay disabled or local-only per privacy constraint) |
| **OpenAI Codex CLI** | `codex exec --json` (plus `--ephemeral` if no rollout file desired) | JSONL `turn.completed` event: `usage.input_tokens`, `usage.cached_input_tokens`, `usage.output_tokens`, `usage.reasoning_output_tokens`; `event_msg` (`payload.type == "token_count"`) exposes `payload.rate_limits` | Sandbox/approval flags; turn & wall-clock caps enforced externally by **Orchestrator** | `payload.rate_limits` snapshots include primary/secondary rolling windows with `used_percent`, `window_minutes` (e.g., `300` for 5h), and `resets_at` (Unix timestamp); `turn.failed` / `RateLimitError` on exhaustion. *Caveat:* failed/interrupted turns may omit final usage in stdout (fallback: inspect `.codex/sessions/`) |
| **Google Antigravity CLI (`agy`)** | `agy -p "<prompt>" --output-format json` or `stream-json` (diagnostics on `stderr`, structured payload on `stdout`) | Single JSON summary or NDJSON `stream-json` events with response metadata, tool calls, and token telemetry; interactive `/usage` and `/context` inspect quota buckets | External wall-clock and process-group caps enforced by **Orchestrator** (and Antigravity Python SDK tool/hook interception) | Free Preview (weekly refresh) vs. Google AI Pro/Ultra (5-hour rolling window); HTTP `429` / `"Rate Limit Exceeded"` cooldown errors on `stderr`/stream |

*Primary sources:* [Claude Code Headless](https://code.claude.com/docs/en/headless), [Claude Code Costs](https://code.claude.com/docs/en/costs), [Claude Agent SDK Cost Tracking](https://platform.claude.com/docs/en/agent-sdk/cost-tracking), [Codex Non-Interactive Mode](https://developers.openai.com/codex/noninteractive), [Antigravity CLI Reference](https://antigravity.google/docs/cli/reference.md), [Antigravity Python SDK](https://github.com/google-antigravity/antigravity-sdk-python).

#### Crucial Architectural Rule: Separate Shadow Cost from Billed Spend

Claude Code reports `total_cost_usd` using bundled API list prices even when authenticated under a flat-fee Pro/Max/Ultra subscription ([Claude Code Costs](https://code.claude.com/docs/en/costs)). Conversely, Codex CLI exposes rolling subscription `used_percent` and `resets_at` (`window_minutes: 300`) when using ChatGPT auth (`~/.codex/auth.json`), but behaves like standard API billing when given `CODEX_API_KEY`.

Therefore, **Run State** MUST track **three distinct accounting axes** per **Phase** and per **Run**:
1. `actual_billed_usd` — real metered API expenditure (OpenRouter, Anthropic/OpenAI/Gemini direct keys). Counts against financial spend caps.
2. `shadow_equivalent_usd` — list-price equivalent value consumed on flat-fee BYOS **Subscription Harness Adapters** (for efficiency benchmarking, cache-hit monitoring, and estimating what a **Workflow** *would* cost on metered APIs). Never triggers financial billing alerts, though a **Workflow** may optionally set a `max_shadow_usd` proxy cap to stop a runaway **Phase** from draining a 5-hour subscription bucket.
3. `quota_snapshot` — latest rolling window telemetry (`used_percent`, `window_minutes`, `resets_at`, `cooldown_until`) extracted from `rate_limit_event` (Claude Code), `token_count.rate_limits` (Codex), or `429` cooldown metadata (Antigravity).

---

### 2.2 Safe Spillover & Fallback Policies (Zero Surprise Spend)

When a **Subscription Harness Adapter** approaches or hits its rolling 5-hour/weekly quota ceiling, silent fallback to a metered API (e.g., OpenRouter) is a severe user-trust violation: an overnight or unattended **Run** could quietly incur tens of dollars in API charges when the user expected flat-fee execution.

The **Orchestrator** should enforce a strict, declarative spillover state machine:

| Policy Mode | Behavior When BYOS Adapter Hits Quota / High-Water Mark | Requires Explicit Opt-In? | Recommended Use |
| :--- | :--- | :--- | :--- |
| **`pause_at_gate`** *(Default)* | Checkpoint **Run State** and partial **Artifacts**, record `resets_at`, and pause the **Run** at a **Gate**. Surface three one-click choices to the human: (a) wait/schedule resume at `resets_at`, (b) continue on local model, or (c) approve one-time metered spillover with an explicit USD cap. | No (safe default) | All interactive and unattended **Workflows** unless overridden |
| **`wait_if_short`** | If `resets_at - now <= max_auto_wait_seconds` (e.g., `<= 120s` for burst RPM/TPM throttle), sleep with jittered backoff and resume; if longer (e.g., 5-hour subscription exhaustion), automatically downgrade to `pause_at_gate`. | Optional per **Phase** | Burst-prone implementation **Phases** |
| **`spillover_local`** | Automatically switch the **Phase** to a configured local model (`ollama` / `vllm` / `llama.cpp`) via the **Built-in Harness** (`$0` marginal spend), annotating the **Artifact** header with the fallback **Executor**. | Yes (`fallback_executor` declared) | Triage, formatting, test-output summarization, simple lint fixes |
| **`spillover_metered_with_cap`** | Switch to a metered **Built-in Harness** target (e.g., OpenRouter) *only* if `allow_metered_spillover: true` AND an explicit `spillover_max_usd` ceiling (plus optional OpenRouter `provider.max_price`) is configured in the **Workflow**. Halts at a **Gate** as soon as `spillover_max_usd` is reached. | **Strict explicit opt-in** (never inherited implicitly) | Deadline-critical CI or approved overnight **Runs** with a hard financial ceiling |

**Proactive Quota Reservation ("Soft Ceiling"):** When an adapter exposes rolling percentage telemetry (such as Codex's `used_percent`), the **Orchestrator** can enforce a configurable `stop_before_quota_percent` (e.g., `85%`) so background automated **Runs** never exhaust 100% of the developer's interactive subscription window.

---

### 2.3 Cost-Tier Routing Per Phase

Because a **Workflow** decomposes work into isolated **Phases** with explicit **Artifacts** and **Gates**, the **Orchestrator** can route each **Phase** to the lowest-cost **Executor** capable of meeting its quality bar—rather than paying frontier reasoning prices for every shell check or summary:

| Cost Tier | Typical **Phases** | Recommended **Executor** Strategy | Primary Budget Control |
| :--- | :--- | :--- | :--- |
| **Tier 0: Zero-Token Deterministic** | Formatting, linting, typecheck, unit/integration tests, git diff verification | Direct **Runner** verification hook at a **Gate** (no LLM invoked) | Wall-clock timeout |
| **Tier 1: Cheap / Fast / Local** | Clarifying-question formatting, **Artifact** compression, PR body drafting, schema validation, log triage | **Built-in Harness** -> local model or fast/cheap API (e.g., Haiku / Flash / Mini via OpenRouter with `provider.sort: "price"`) | Strict low token cap + `max_turns: 3` |
| **Tier 2: Workhorse Coding** | Scoped feature slice implementation, refactoring, unit test authoring, bug fixes with clear repro | **Subscription Harness Adapter** (BYOS Claude Code / Codex / Antigravity) or cached mid-tier API via **Built-in Harness** | `max_turns` + shadow USD cap + quota soft ceiling (`85%`) |
| **Tier 3: Frontier Reasoning** | Architecture design, trade-off grilling, multi-file root-cause debugging, security/spec review | Frontier BYOS subscription model or direct frontier API via **Built-in Harness** (prompt-cached) | Strict pre-flight USD reservation + human **Gate** before/after |

---

## 3. Token Efficiency & Runaway-Loop Circuit Breakers

### 3.1 Cross-Provider Prompt Caching Mechanics

In multi-turn agentic coding loops, prompt tokens grow cumulatively with every tool call; without prompt caching, a 25-turn coding **Phase** re-bills the system prompt, tool schemas, and early **Artifacts** 25 times. All four major API layers now support caching, but with distinct activation, TTL, and routing contracts:

| API Layer | Activation & Breakpoints | Minimum Prefix Threshold | Cache TTL | Write vs. Read Economics | Routing & Keying Controls |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Anthropic Messages API** | **Automatic** (top-level `cache_control: {"type": "ephemeral"}`) or **Explicit** (up to **4 breakpoints** in strict order: `tools -> system -> messages`) | Model-dependent: **512** (newest 5.5-gen), **1,024** (Sonnet 4/4.6/5, Opus 4/4.1/4.8), or **2,048** tokens (select preview/4.7 models) | `5m` (default, refreshes on hit) or `1h` (`ttl: "1h"`, refreshes on hit) | Write: **1.25x** (`5m`) or **2.0x** (`1h`) base input; Read: **0.1x** (**90% off**); reads excluded from ITPM rate limit | Exact prefix match; any edit in `tools` invalidates `system` and `messages` |
| **OpenAI Responses / Chat API** | **Automatic** prefix matching (128-token increments after threshold) | **1,024 tokens** | `in_memory` default (5–10 min idle, up to 1h max); `prompt_cache_retention: "24h"` on supported models; newer models use `prompt_cache_options.ttl` (e.g. `"30m"`, `"12h"`) | Write: **1.0x** (no surcharge); Read: **50%–95% off** (model-dependent) + up to 80% TTFT reduction | `prompt_cache_key` steers related turns to the same warm machine; `prompt_cache_options.comparison_response_id` diagnoses misses |
| **Google Gemini API** | **Implicit** (automatic on Gemini 2.5/3/4) or **Explicit** (`CachedContent` resource on Gemini 2.5/3; Gemini 4 & Interactions API are implicit-only) | Implicit: **2,048** (Gemini 2.5) to **4,096** (Gemini 3/4) tokens. *Agent quirk:* recent Gemini models need sufficient new turn tokens (~2,050+) to extend implicit cache across turns | Implicit: managed automatically; Explicit: user-defined TTL (billed for storage duration; early deletion may still bill initial TTL unless updated) | Implicit: **1.0x** write, **75%–95% off** read, no storage fee; Explicit: standard write + hourly storage fee + deep read discount | Static prefix first, variable query last; dynamic timestamps at top of prompt cause `0` cached tokens |
| **OpenRouter** | Pass-through upstream prompt caching (auto for OpenAI/Gemini; `cache_control` for Anthropic) **plus** optional OpenRouter-layer **Response Caching** (`X-OpenRouter-Cache: true`) | Follows upstream provider threshold (Prompt Caching); any byte-identical `200 OK` request (Response Caching) | Follows upstream provider | Pass-through `cache_discount`; Response Cache hits bill **0 tokens / `$0.00`** | **Sticky routing** per account/model/conversation via `x-session-id` / `session_id` keeps turns on the same warm upstream provider |

*Primary sources:* [Anthropic Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [OpenAI Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching), [Gemini Context Caching](https://ai.google.dev/gemini-api/docs/caching), [OpenRouter Prompt Caching](https://openrouter.ai/docs/guides/best-practices/prompt-caching).

#### Cache-Preserving Prompt Layout Rules for the Built-in Harness

To maximize cache hits across *all* backends simultaneously, the **Built-in Harness** should enforce four deterministic serialization invariants:
1. **Universal Prefix Order (`tools -> system -> static_artifacts -> dynamic_messages`):** Mirrors Anthropic's strict evaluation hierarchy while also guaranteeing longest-common-prefix alignment for OpenAI and Gemini.
2. **Zero Volatile Headers:** Never place timestamps, turn counters, current git HEAD hashes, or dynamic remaining-budget strings in the system prompt. Inject volatile runtime state only inside the newest user/tool-result message at the tail of `messages`.
3. **Byte-Stable Tool Schemas:** Sort tool definitions and JSON schema property keys deterministically at **Phase** start and freeze them for the duration of the **Phase**; adding or reordering a single tool mid-**Phase** invalidates 100% of cached input tokens.
4. **TTL & Affinity Selection:** Use `5m` TTL for tight autonomous coding loops (turns seconds apart), upgrade to `1h` / `24h` retention *only* when a **Phase** pauses at a human **Gate** and expects resumption in the same session, and always pass a stable per-**Phase** `prompt_cache_key` (OpenAI) or `session_id` (OpenRouter) to preserve sticky routing.

---

### 3.2 Fresh-Session Phase Isolation vs. Context Compaction Trade-Offs

Anthropic's engineering research on long-running agents (*"Effective Context Engineering for AI Agents"* and *"Effective Harnesses for Long-Running Agents"*) establishes that **context rot**—attention dilution and recall degradation—sets in well before hard context window limits are hit, and that mid-session compaction alone is insufficient for multi-hour coding workflows ([Effective Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).

At the same time, both Anthropic ([Compaction API](https://platform.claude.com/docs/en/build-with-claude/compaction)) and OpenAI (`responses/compact` in the [Responses API](https://platform.openai.com/docs/api-reference/responses)) now offer first-class server-side compaction for long continuous turns. The **Orchestrator** and **Built-in Harness** should combine three distinct context-control levers rather than treating them as mutually exclusive:

| Strategy | Scope | Token & Cache Economics | Quality / Failure Mode | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **1. Tool-Output Truncation & Observation Masking** | Per tool call (inner loop) | **Best cache preservation** when truncating *before* appending to history (e.g., cap test logs to last 120 lines + save full log to an **Artifact** file); avoids cache busting entirely | Minimal risk if full raw output remains accessible via a targeted file-read tool | Always enabled by default in the **Built-in Harness** for shell/test/search outputs |
| **2. Intra-Phase Compaction** (API `compact` or structured summary) | Mid-**Phase** when active context exceeds high-water threshold (e.g., 65–75% of target budget) | **One-time cache write penalty** (rewriting earlier messages invalidates prior KV prefix), followed by sharply lower per-turn input tokens | Risk of dropping subtle error lines or file offsets if compacted repeatedly | Long single-**Phase** debugging/implementation loops (>15 turns); cap at **max 2 compactions per Phase** before tripping a circuit breaker |
| **3. Fresh Session + Structured Artifact Handoff** | Across **Phase** boundaries (outer loop) | **Resets quadratic token growth** ($O(T^2)$ cumulative input) to a small, high-signal baseline; pays a small one-time prefix warmup for the new **Phase** | Zero context rot; requires deterministic **Artifacts** (JSON task checklists, git diffs, specs—Anthropic notes JSON resists accidental model corruption better than Markdown) | **Default between every Workflow Phase** and whenever switching **Executors** or cost tiers |

---

### 3.3 Deterministic Runaway-Loop Circuit Breakers

Autonomous coding agents fail expensively in recognizable behavioral patterns ("doom loops"). Production harnesses—notably OpenHands' `StuckDetector` ([OpenHands Stuck Detector](https://docs.openhands.dev/sdk/guides/stuck-detector)) and SWE-agent's hard call/cost ceilings ([SWE-agent Config](https://swe-agent.com/latest/config/))—demonstrate that loop detection must be **deterministic, stateful, and enforced outside the LLM**.

Seven orthogonal circuit breakers cover the full failure surface:

1. **Hard Budget, Turn & Wall-Clock Breakers:** Enforce `max_usd` (metered), `max_shadow_usd` (optional BYOS proxy), `max_input_tokens` / `max_output_tokens`, `max_turns` (note Claude Code's gotcha: allocate `tool_turns + 1` so the final summary turn can finish), `max_wall_clock_seconds`, and `max_stream_idle_seconds` (detects hung SSE streams or deadlocked subprocesses).
2. **Exact Action-Observation Repeat Breaker** *(OpenHands pattern)*: Hash `(tool_name, canonical_json(args), normalized_output_hash)` over a sliding window of the last 20 events. Trip after **3–4 identical repeats** (e.g., repeatedly reading a missing file or running `ls`).
3. **Consecutive Failing Command / Test Breaker:** Normalize stderr/stdout (strip timestamps, PIDs, temp paths) and pair with exit code + command family. Trip when the same command/test fails with the same error fingerprint **3 consecutive times**—or **5 total times** without a passing intermediate check or meaningful code edit.
4. **Alternating ("Ping-Pong") Cycle Breaker** *(OpenHands pattern)*: Detect 2-cycles (`A -> B -> A -> B`) or 3-cycles across tool invocations or git file hashes (e.g., oscillating between two conflicting fixes or reverting the same patch twice).
5. **Agent Monologue & Zero-Progress Breaker:** Trip if the model emits **3 consecutive assistant turns without any tool call** (in an action **Phase**) or executes **N consecutive tool calls** (e.g., 10) with zero workspace diff and zero **Artifact** writes.
6. **Diff-Size & Blast-Radius Anomaly Guard (Runner-Enforced):** After file-mutating tool calls (in the **Built-in Harness**) and periodically/post-**Phase** (for **Subscription Harness Adapters**), run `git diff --numstat` inside the **Runner** outside the LLM. Trip immediately if modified files, lines added/deleted, or deleted-file counts exceed **Phase** limits (e.g., `> 25 files` or `> 1,500 lines deleted` in a scoped bug-fix **Phase**)—catching runaway codemods or accidental deletions before more tokens are burned.
7. **Repeated Compaction / Context-Thrash Breaker:** Trip if intra-**Phase** compaction fires more than **2 times** in a single **Phase**, indicating the **Phase** scope is too coarse and should pause at a **Gate** for human decomposition rather than looping in degraded summary space.

---

## 4. Practical Policy & Circuit-Breaker Design Matrix

### 4.1 Normalized Telemetry Schema for Run State

Every **Executor** (**Built-in Harness** or **Subscription Harness Adapter**) should emit a normalized `PhaseUsageRecord` persisted atomically into **Run State** after each turn (where streaming allows) and at **Phase** termination:

```json
{
  "run_id": "run_20261128_01",
  "phase_id": "implement-slice-2",
  "executor": "builtin:openrouter",
  "model": "anthropic/claude-sonnet-4-6",
  "billing_mode": "metered",
  "reconciliation_status": "authoritative",
  "tokens": {
    "input_uncached": 1420,
    "input_cache_read": 18400,
    "input_cache_write_5m": 2100,
    "input_cache_write_1h": 0,
    "output_text": 890,
    "output_reasoning": 410,
    "tool_prompt": 0
  },
  "cache_hit_ratio": 0.84,
  "cost": {
    "actual_billed_usd": 0.0412,
    "shadow_equivalent_usd": 0.0412,
    "upstream_generation_id": "gen-1732820123-abc"
  },
  "quota_snapshot": {
    "window_minutes": null,
    "used_percent": null,
    "resets_at": null
  },
  "counters": {
    "turns": 6,
    "compactions": 0,
    "wall_clock_ms": 48210
  }
}
```

### 4.2 Declarative Workflow Budget & Spillover Policy Shape

```yaml
budget:
  run_max_billed_usd: 5.00
  daily_workspace_max_billed_usd: 25.00
  byos_quota_soft_ceiling_percent: 85

spillover:
  default_on_quota_exhausted: pause_at_gate   # pause_at_gate | wait_if_short | spillover_local | spillover_metered_with_cap
  max_auto_wait_seconds: 120
  allow_metered_spillover: false              # explicit opt-in required

phases:
  - id: design
    executor: claude-code                     # Subscription Harness Adapter (Tier 3)
    limits:
      max_turns: 12
      max_wall_clock_seconds: 600
      max_shadow_usd: 3.00
    context:
      session_mode: fresh
      max_compactions: 1

  - id: implement-slice
    executor: builtin:openrouter              # Built-in Harness (Tier 2)
    model: anthropic/claude-sonnet-4-6
    provider_routing:
      max_price_per_m_input_usd: 5.00
      max_price_per_m_output_usd: 20.00
      sticky_session: true
    limits:
      max_billed_usd: 1.50
      max_turns: 20
      max_wall_clock_seconds: 900
    circuit_breakers:
      max_identical_action_obs: 3
      max_consecutive_same_error: 3
      max_ping_pong_cycles: 2
      max_monologue_turns: 3
      max_diff_files: 20
      max_diff_lines_deleted: 800
```

### 4.3 Circuit-Breaker & Policy Enforcement Matrix

| Failure Mode | Deterministic Detection Signal | Enforcing Layer | Default Threshold | Action on Trip | Recovery / **Run State** Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Metered Budget Exceeded** | Pre-flight worst-case reservation > `remaining_billed_usd`, or OpenRouter HTTP `402`/`403` | **Built-in Harness** + **Orchestrator** + OpenRouter Key Limit | Per-**Phase** / Per-**Run** / Daily cap | Block request pre-flight (or abort stream); halt **Phase** | Persist partial **Artifacts** + `status: budget_exceeded`; pause at **Gate** for cap top-up or abort |
| **BYOS Quota / Rate Limit Exhausted** | Claude `rate_limit_event` / `429`; Codex `rate_limits.used_percent >= 85%` or `RateLimitError`; Antigravity `429` | **Subscription Harness Adapter** + **Orchestrator** | `used_percent >= 85%` (soft) or `429` (hard) | Apply `spillover` policy (default: `pause_at_gate`; wait only if `resets_at <= 120s`) | Save session ref + `resets_at` in **Run State**; never spill to metered API without explicit policy + cap |
| **Turn Ceiling Reached** | `turns >= max_turns` (or Claude Code `subtype: error_max_turns`) | **Built-in Harness** / Adapter CLI flag (`--max-turns`) | 10–25 turns (tier-dependent) | Stop tool loop; optionally allow 1 final no-tool summary turn | Checkpoint partial work; pause at **Gate** with summary **Artifact** |
| **Wall-Clock / Hung Stream** | `elapsed > max_wall_clock_seconds` or no SSE bytes/tool output for `max_stream_idle_seconds` | **Orchestrator** (outer watchdog) + **Built-in Harness** | 10–15 min wall-clock; 90–120s stream idle | Cancel HTTP stream / `SIGTERM` -> `SIGKILL` **Runner** process group | Record `estimated_aborted` usage; mark **Phase** resumable or retryable at **Gate** |
| **Exact Action-Observation Loop** | Identical hash `(tool, canonical_args, obs_hash)` in last 20 events | **Built-in Harness** (and stream parser for adapters) | `>= 3` repeats (soft warning at 2, hard trip at 3–4) | Inject 1 deterministic loop-break warning at `N-1`; hard halt at `N` | Emit diagnostic trace to **Artifact**; escalate to **Gate** |
| **Repeated Failing Command / Test** | Same command + non-zero exit code + normalized stderr fingerprint without intervening edit | **Built-in Harness** / **Runner** hook | `>= 3` consecutive identical failures | Hard halt **Phase** (avoid burning tokens retrying flaky/broken env) | Surface failing command + normalized stderr at **Gate** |
| **Ping-Pong / Edit Thrashing** | Alternating cycle `A -> B -> A -> B` in tool calls or oscillating file SHA-256 hashes | **Built-in Harness** / **Runner** | `>= 2` full cycles | Hard halt **Phase** | Preserve git working tree in **Runner**; escalate to **Gate** |
| **Monologue / Zero-Progress Loop** | Consecutive no-tool turns or tool calls with zero diff/artifact change | **Built-in Harness** | `3` monologue turns or `10` zero-diff calls | Hard halt **Phase** | Escalate to **Gate** for prompt/scope clarification |
| **Diff-Size / Blast-Radius Anomaly** | `git diff --numstat` outside LLM inside **Runner** | **Built-in Harness** post-edit hook & **Orchestrator** post-**Phase** check | e.g., `> 20` files or `> 800` deleted lines (configurable per **Phase**) | Immediately halt **Phase** before next turn (or block **Gate** promotion) | Keep isolated git worktree/branch intact for human inspection or `git reset` |
| **Context / Compaction Thrash** | Intra-**Phase** compaction count exceeds cap | **Built-in Harness** | `> 2` compactions in one **Phase** | Hard halt **Phase** | Escalate to **Gate**; recommend splitting **Phase** into smaller slices |

---

## 5. Open Architectural Questions & Trade-Offs (For Grilling Ticket #11)

1. **Authoritative Local Pricing Table vs. Live Catalog Sync:** OpenRouter provides real-time `usage.cost`, whereas direct Anthropic, OpenAI, and Gemini APIs return only token counts. Should the **Built-in Harness** bundle a versioned static pricing table (offline-first, deterministic, but can drift on new model launches), optionally sync pricing from OpenRouter/LiteLLM JSON on explicit user command, or require explicit per-model rates in config when offline?
2. **Pre-Flight Worst-Case Reservation Strictness:** Reserving `max_output_tokens * output_rate` guarantees zero overshoot, but with high reasoning-token ceilings (e.g., 16k–64k `max_tokens`), a **Phase** with `$0.40` remaining could be blocked prematurely even when typical turns cost `$0.05`. Should we clamp `max_output_tokens` dynamically, use a configurable headroom multiplier (e.g., `2x` trailing average output), or accept small bounded single-turn overshoot for soft caps while enforcing strict reservation only on hard caps?
3. **Intervening Once vs. Hard-Stopping on Loop Detection:** When a circuit breaker detects 2 repeated failing tool calls or a ping-pong cycle, is it better to inject one deterministic system nudge ("You repeated X with the same error; change strategy or stop") before tripping at repeat 3, or fail-fast immediately to a **Gate**?
4. **Mid-Phase Enforcement for Opaque Subscription Harness Adapters:** While the **Built-in Harness** can run `git diff --numstat` and stuck detection on *every* tool turn, **Subscription Harness Adapters** (Claude Code, Codex, Antigravity) own their inner tool loops. Should the **Orchestrator** monitor adapter NDJSON streams (`stream-json` / `codex exec --json`) in real time to kill runaway adapters mid-**Phase** (e.g., on repeated failing tool events or diff-size spikes via periodic Runner polling), or rely purely on native CLI flags (`--max-turns`, `--max-budget-usd`) + outer wall-clock timeouts?
5. **Quota Sharing Across Parallel Runs:** If a **Workflow** fans out 4 parallel **Phases** on a single BYOS subscription (5-hour rolling window) or a single metered daily cap, should the **Orchestrator** serialize BYOS **Phases** via a concurrency semaphore / shared token-bucket lease in **Run State**, and how should daily workspace spend leases be atomically allocated across concurrent processes?
6. **Explicit vs. Implicit Caching on Gemini & 1h Cache Writes on Anthropic:** Anthropic's `1h` cache write costs `2.0x` base input (requiring >= 2 cache hits after a >5m pause to break even), and Gemini's explicit `CachedContent` incurs continuous TTL storage charges even if deleted early. Should the **Built-in Harness** default strictly to `5m` TTL (Anthropic) and implicit caching (OpenAI/Gemini), exposing `1h`/`24h` retention only as an explicit **Phase** opt-in for human-in-the-loop **Gate** resumes?

---

## 6. Primary Sources

### Metered API Accounting, Limits & Caching
- OpenRouter Usage Accounting: https://openrouter.ai/docs/use-cases/usage-accounting
- OpenRouter Generations API Reference: https://openrouter.ai/docs/api-reference/generations
- OpenRouter Limits & Key Management: https://openrouter.ai/docs/api-reference/limits
- OpenRouter Provider Routing (`max_price`, fallbacks): https://openrouter.ai/docs/features/provider-routing
- OpenRouter Prompt Caching & Response Caching: https://openrouter.ai/docs/guides/best-practices/prompt-caching
- Anthropic Prompt Caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Anthropic Streaming Messages: https://platform.claude.com/docs/en/build-with-claude/streaming-messages
- Anthropic Token Counting (`/v1/messages/count_tokens`): https://platform.claude.com/docs/en/build-with-claude/token-counting
- Anthropic Rate Limits (cache-aware ITPM & headers): https://platform.claude.com/docs/en/api/rate-limits
- Anthropic Context Compaction: https://platform.claude.com/docs/en/build-with-claude/compaction
- OpenAI Prompt Caching (`prompt_cache_key`, retention, diagnostics): https://developers.openai.com/api/docs/guides/prompt-caching
- OpenAI Responses API Reference (`usage`, `input_tokens`, `compact`): https://platform.openai.com/docs/api-reference/responses
- OpenAI Rate Limits: https://platform.openai.com/docs/guides/rate-limits
- Google Gemini API Context Caching (Implicit & Explicit): https://ai.google.dev/gemini-api/docs/caching
- Google Gemini API Token Counting (`countTokens`): https://ai.google.dev/gemini-api/docs/tokens
- Google Gemini API `GenerateContent` & `UsageMetadata` Reference: https://ai.google.dev/api/generate-content

### BYOS Subscription Harnesses
- Claude Code Headless Mode (`-p`, `--output-format`, `--max-turns`, `--max-budget-usd`): https://code.claude.com/docs/en/headless
- Claude Code Cost Management & Telemetry: https://code.claude.com/docs/en/costs
- Claude Agent SDK Cost Tracking: https://platform.claude.com/docs/en/agent-sdk/cost-tracking
- OpenAI Codex CLI Non-Interactive Mode (`codex exec --json`): https://developers.openai.com/codex/noninteractive
- Google Antigravity CLI Reference (`agy -p`, `--output-format`, `/usage`): https://antigravity.google/docs/cli/reference.md
- Google Antigravity Python SDK: https://github.com/google-antigravity/antigravity-sdk-python

### Context Engineering & Runaway-Loop Circuit Breakers
- Anthropic Engineering — *Effective Context Engineering for AI Agents*: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Anthropic Engineering — *Effective Harnesses for Long-Running Agents*: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- OpenHands SDK — *Stuck Detector*: https://docs.openhands.dev/sdk/guides/stuck-detector
- SWE-agent Configuration (`per_instance_cost_limit`, `per_instance_call_limit`, `total_cost_limit`): https://swe-agent.com/latest/config/
