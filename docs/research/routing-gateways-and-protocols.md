# Dynamic Model Routing, Inference Gateways, and ACP / MCP / Skills Protocol Maturity

**Scope:** Wayfinder Research Ticket #5 — Evaluating **GA / Beta** (strictly zero Alpha, Preview, or Demo runtime dependencies) components for Plinth's **Inference Gateway**, open-weight inference providers, and **ACP / MCP / Portable Skills** stack within a ~$5–$25/month cloud-first **Control Plane** envelope.

---

## Executive Recommendation

1. **Inference Gateway (Embeddable Rust Core + OpenRouter & Direct Adapters):** Embed **`switchyard-libsy`** (`Beta`, `v0.4.x`) directly inside Plinth's Rust **Inference Gateway** for provider-neutral **Phase** and trajectory-aware routing (`StageRouter`), while implementing Plinth's own `reqwest`-based HTTP transport, credential broker, and deterministic ZDR/fallback enforcement. **Exclude** Switchyard's `switchyard-llm-client` (`Alpha`), `switchyard-runner` (`Alpha`), and `switchyard-server` (`Demo`). Pair this core with **OpenRouter** (`GA`) for broad open-weight aggregation + built-in usage accounting, plus direct adapters for **Fireworks AI**, **Together AI**, **Groq**, **Cerebras**, **DeepInfra**, and local **vLLM / llama.cpp / Ollama** **Runners**.
2. **ACP (`v1` Stable) for Subscription Harness Adapters:** Adopt **ACP v1** (`agent-client-protocol` `2.0.0` Rust / `@agentclientprotocol/sdk` `2.12.x` TypeScript) as the wire protocol driving **Subscription Harness Adapters** (Gemini CLI native `--acp`, Goose, OpenCode via `opencode-acp`, Claude Code via `@agentclientprotocol/claude-agent-acp`, and Codex CLI via `@agentclientprotocol/codex-acp`). Pin strictly to **v1**; disable opt-in draft v2 builder flags.
3. **MCP (`2026-07-28` Stateless + `2025-11-25` Compat) Behind a Scoped Gateway:** Target **`rmcp >= 3.x`** (hard minimum `>= 2.1.0` to remediate `CVE-2026-63127` and `CVE-2026-64684`) in Rust and modular **`@modelcontextprotocol/server`** / **`@modelcontextprotocol/client`** v2 packages in TypeScript. Enforce per-**Phase** / per-**Agent** least privilege by terminating upstream MCP servers in a **Control Plane** / **Runner** **MCP Gateway** that filters `tools/list`, holds OAuth 2.1 tokens, and gates sensitive `tools/call` operations via **Deferred Approvals**.
4. **Portable Skills (`agentskills.io`):** Standardize **Capability Profile** procedural instructions on `.agents/skills/<name>/SKILL.md` with three-stage progressive disclosure so identical skills work across the **Built-in Harness** and ACP **Subscription Harness Adapters**.

---

## 1. Maturity Audit Table (Strict No-Alpha Gate)

| Component / SDK | Primary Source | Runtime / Model | Maturity | Plinth Verdict | Rationale & Constraints |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`switchyard-libsy`** (`v0.4.x`) | `NVIDIA-NeMo/Switchyard` | Rust crate (no HTTP stack) | **Beta** | **Adopt (Core)** | Embeddable `Algorithm` trait & `StageRouter`; wrap behind internal trait until `v1.0`. |
| **`switchyard-llm-client`** | `NVIDIA-NeMo/Switchyard` | Rust HTTP client | **Alpha** | **Disqualified-Alpha** | Violates No-Alpha Policy; replace with Plinth-owned `reqwest` transport. |
| **`switchyard-runner`** | `NVIDIA-NeMo/Switchyard` | Rust runtime adapter | **Alpha** | **Disqualified-Alpha** | Violates No-Alpha Policy; experimental runtime integration layer. |
| **`switchyard-server`** | `NVIDIA-NeMo/Switchyard` | Rust standalone proxy | **Demo** | **Disqualified-Demo** | Upstream explicitly restricts to local demo/eval only; non-production. |
| **`NeMo-Relay`** (`nemo-relay` `v0.11.x`) | `NVIDIA/NeMo-Relay` | Rust core + FFI / gRPC | **Beta** | **Optional (Defer)** | `ScopeStack`, ATOF/OTel tracing, gRPC workers; overlaps **Built-in Harness** hooks. |
| **OpenRouter** | `openrouter.ai/docs` | Hosted multi-provider API | **GA** | **Adopt (Aggregator)** | Native `provider` routing, ZDR tiering, automatic `usage.cost` & cache accounting. |
| **Portkey AI Gateway** (`v2.29.x`) | `Portkey-AI/gateway` | TypeScript / Node.js (MIT) | **GA** | **Reference / Alt** | <1ms TS data plane, 50+ guardrails, MCP governance; extra Node sidecar for Rust core. |
| **Bifrost** (`v2.8.x`) | `maximhq/bifrost` | Go binary | **GA** | **Reference / Alt** | Sub-millisecond failover + MCP gateway; adds Go sidecar vs. embedding in Rust. |
| **LiteLLM** (`v1.100+`) | `BerriAI/litellm` | Python proxy / SDK (MIT) | **GA** | **Avoid for Core** | Heavy RAM/Postgres footprint for $5–$25/mo envelope; prior proxy CVE/supply-chain scrutiny. |
| **vLLM Semantic Router** (`v0.3`/`v0.4`) | `vllm-project/semantic-router` | Go + Rust (Candle) + Envoy | **Beta** | **Avoid for Core** | Built for Kubernetes Envoy `ExtProc` MoM clusters; excessive operational overhead. |
| **RouteLLM** | `lm-sys/RouteLLM` | Python research framework | **Disqualified-Alpha** | **Disqualified-Alpha** | Research-stage router (`routellm`); lacks GA/Beta gateway hardening and SemVer releases. |
| **ACP Spec & SDKs** (v1; Rust `2.0.0`, TS `2.12.x`) | `agentclientprotocol/agent-client-protocol` | JSON-RPC 2.0 (`stdio`) | **GA (v1)** | **Adopt (v1 Only)** | Stable v1 client/agent contracts; **exclude** opt-in draft v2 builder flags. |
| **MCP Rust SDK `rmcp`** (`3.x`) | `modelcontextprotocol/rust-sdk` | Rust (`tokio`) | **GA** | **Adopt (`>= 2.1.0` / `3.x`)** | Targets `2026-07-28` + `2025-11-25` compat; `< 2.1.0` vulnerable to OAuth/auth-leak CVEs. |
| **MCP TS SDK v2** (`@modelcontextprotocol/server`, `client`) | `modelcontextprotocol/typescript-sdk` | TypeScript (modular) | **GA** | **Adopt (TS UI/Tools)** | Targets `2026-07-28` spec; legacy single-package `@modelcontextprotocol/sdk` v1 is maintenance-only. |
| **Agent Skills** (`.agents/skills`) | `agentskills.io` | Markdown + YAML spec | **GA** | **Adopt** | Cross-harness portable skill format with three-stage progressive disclosure. |

---

## 2. Dynamic Model Routing & Gateways Analysis

### 2.1 Embedding `switchyard-libsy` vs. Standalone Gateways
In `NVIDIA-NeMo/Switchyard`, only **`switchyard-libsy`** (`Beta`, `v0.4.x`, alongside neutral schema definitions in `switchyard-protocol`) reaches Beta maturity. Crucially, `libsy` owns **zero** network sockets, HTTP clients, or API keys:
- **Execution Inversion:** `Algorithm::run_stream` yields declarative steps (such as `Step::CallModel`) back to Plinth's **Inference Gateway**. Plinth executes the HTTP call inside its own Rust **Runner** or **Control Plane** egress layer, retaining deterministic control over credential brokering, timeouts, retries, and **Phase** budget caps.
- **Trajectory-Aware `StageRouter` (`stage_router`):** Rather than classifying complexity solely from the opening prompt, `StageRouter` inspects recent tool-call outcomes across a **Run**:
  - Routine exploration, file reads, and clean incremental edits stay on `efficient_target` (`picker = "efficient_first"`).
  - Repeated tool errors, failed verifications, or reasoning loops cross `confidence_threshold` and escalate to `capable_target`, de-escalating once execution stabilizes.
  - Reference configuration model in Switchyard:
    ```toml
    [routes.stage]
    id = "switchyard/stage"
    type = "stage_router"
    capable_target = "frontier-or-reasoning-model"
    efficient_target = "fast-open-weight-model"
    picker = "efficient_first"
    confidence_threshold = 0.5
    ```
- **Why Not `LiteLLM`, `Bifrost`, `Portkey`, or `vLLM Semantic Router` as the Core?**
  - **LiteLLM (`GA`):** Broadest provider catalog (100+ providers), but running a Python proxy + PostgreSQL logging store consumes significant baseline RAM and expands the supply-chain/CVE surface around master API keys (requiring digest-pinned containers and isolated admin surfaces).
  - **Bifrost (`GA`) & Portkey (`GA`):** Both offer sub-millisecond data planes (Go and MIT-licensed TypeScript, respectively) plus built-in MCP governance. They are strong alternatives if Plinth ever splits out an external proxy tier, but running a separate Go or Node.js gateway process adds operational moving parts for a ~$5–$25/month single-binary Rust **Control Plane**.
  - **vLLM Semantic Router (`Beta`, `v0.3 Themis` / `v0.4 Hermes`):** High-throughput Go gRPC + Rust (Candle) classifier built around Envoy `ExtProc` for Kubernetes Mixture-of-Models clusters—over-engineered for Plinth's scale-to-zero cloud envelope.
  - **`NeMo-Relay` (`Beta`, `v0.11.x`):** Provides Rust `ScopeStack` interception, middleware hooks, and ATOF/OpenTelemetry export. Plinth's **Built-in Harness** already tracks tool boundaries, performance meters, and **Self-Improvement Memory (SIM)** traces natively, so `NeMo-Relay` is unnecessary at v0.1 unless out-of-process gRPC interceptor plugins are added later.

### 2.2 Privacy-Tier Pinning & Deterministic Fallback
Plinth's **Inference Gateway** must enforce data-handling boundaries outside the LLM:
1. **Three Explicit Privacy Pins per Phase / Capability Profile:**
   - `local-only`: Dispatches exclusively to self-hosted `vLLM`, `llama.cpp`, or `Ollama` on a local or private VPC **Runner**; cloud endpoints are unreachable by policy.
   - `strict-zdr`: Allows only verified Zero Data Retention cloud endpoints (no routine prompt/completion persistence and no training).
   - `standard`: Permits endpoints with bounded operational/safety-retention logging (still excluding training-enabled endpoints by default).
2. **Eliminating the OpenRouter Fallback Trap:** OpenRouter defaults to `provider.allow_fallbacks: true`. On `429` or `502` errors, OpenRouter can automatically fail over to backup endpoints—potentially crossing out of strict ZDR if misconfigured. For `strict-zdr` **Runs**, Plinth must explicitly serialize:
   ```json
   {
     "model": "open-weight/target-model",
     "provider": {
       "zdr": true,
       "allow_fallbacks": false
     }
   }
   ```
   When no ZDR endpoint is healthy, OpenRouter returns HTTP `503`, allowing Plinth's **Inference Gateway** to execute a deterministic fallback to another vetted ZDR provider or pause cleanly rather than leaking payloads.

---

## 3. Open-Source & Open-Weight Inference Providers

All audited providers and local engines expose OpenAI-compatible `/v1/chat/completions` APIs, allowing **Built-in Harness** calls to swap endpoints cleanly via the **Inference Gateway**. Key operational differences center on **ZDR defaults**, **KV prompt caching**, and **structured output / tool-calling fidelity**:

| Provider / Engine | ZDR Guarantees | Prompt Caching & ZDR Compatibility | Structured Outputs & Tool Calling | API Compatibility & Accounting |
| :--- | :--- | :--- | :--- | :--- |
| **OpenRouter** (`GA`) | **Per-request & account policy** (`provider.zdr: true`); distinguishes ZDR vs. Safety Retention vs. Training. | In-memory caching treated as ZDR-compatible; reports `cached_tokens` & `cache_write_tokens`. | Pass-through varies by upstream provider/model; supports JSON Schema & tools. | Automatic `usage.cost` (USD) & cache metrics on every response (`usage: { include: true }` is deprecated). |
| **Fireworks AI** (`GA`) | **Default ZDR** for open-weight inference; **caveat:** Responses API defaults to `store=True` (30-day retention) unless disabled or Enterprise ZDR enforced. | Automatic prefix KV caching in volatile GPU memory; documented ZDR-compliant. | Native JSON Schema / grammar-constrained decoding & reliable tool calling. | OpenAI-compatible; disable `store` or enforce org-level ZDR blocklist. |
| **Together AI** (`GA`) | **Default ZDR** for new organizations (prompt storage off by default). | Transient in-memory state during serving; non-persistent under ZDR. | JSON mode, schema constraints, and OpenAI-format tool calling. | OpenAI-compatible; audit legacy orgs to verify prompt storage is off. |
| **Groq** (`GA`) | **Opt-in ZDR** in Console Data Controls (otherwise up to 30-day debug/abuse logging; never trained on). | Automatic prefix caching in volatile memory; Trust Center confirms ZDR-compatible. | JSON mode / schema & tool calling on supported open models. | Very low TTFT on LPU silicon; verify Console ZDR toggle before `strict-zdr` routing. |
| **Cerebras** (`GA`) | **Default non-retention** for inference inputs/outputs; no training. | Automatic 128-token block caching (~5-min TTL) in ephemeral memory (ZDR-compliant). | Structured JSON outputs & tool calling. | Extreme tok/s throughput (WSE); strong `efficient_target` for `StageRouter`. |
| **DeepInfra** (`GA`) | **Default ZDR** on standard inference (in-memory only; SOC 2 / ISO 27001). | Ephemeral GPU KV context caching (e.g., DeepSeek/vLLM prefix sharing). | JSON schema & tool calling (vLLM-derived serving). | Cost-effective pay-per-token open-weight baseline. |
| **vLLM** (`GA`, Self-Hosted) | **Self-hosted** (`local-only` / private VPC). | First-class `--enable-prefix-caching` across multi-tenant **Runs**. | Native `xgrammar` / `guidance` schema enforcement + built-in tool parsers. | OpenAI-compatible (`:8000/v1`); ideal for multi-**Agent** GPU **Runners**. |
| **llama.cpp / Ollama** (`GA`, Local) | **Self-hosted** (`local-only`). | `llama-server` KV slot recycling; Ollama single-instance implicit reuse. | GBNF `--grammar` / `response_format` + GGUF chat-template tool parsers. | `:8080/v1` / `:11434/v1`; ideal for outbound-connecting local **Runners**. |

### Operational Takeaways for the Built-in Harness
1. **Cache-Safe System Prompts:** Providers uniformly treat volatile GPU/RAM KV-tensor caches (short TTLs, e.g., ~5 minutes to 24 hours) as ZDR-compliant because raw payloads are not persisted to disk. Nevertheless, Plinth must never bake tenant secrets, credentials, or raw PII into static system prompts or JSON schema definitions that populate shared prefix caches.
2. **OpenRouter Usage Telemetry:** OpenRouter automatically emits exact billing and cache telemetry on every terminal response and final streaming chunk (note: `usage: { include: true }` is deprecated and has no effect):
   ```json
   {
     "usage": {
       "input_tokens": 194,
       "input_tokens_details": { "cached_tokens": 128, "cache_write_tokens": 0 },
       "output_tokens": 2,
       "output_tokens_details": { "reasoning_tokens": 0 },
       "total_tokens": 196,
       "cost": 0.00095,
       "is_byok": false
     }
   }
   ```
   This gives the **Built-in Harness** exact USD `cost` and cache hit/write accounting without maintaining fragile local token-price tables.
3. **Model-Scoped Tool Quirks:** Because open-weight tool-calling templates vary across vLLM, Fireworks, Groq, and GGUF engines, **Capability Profiles** should carry per-model structured-output/tool-strictness hints rather than assuming uniform frontier schema adherence.

---

## 4. Agent & Tool Protocol Maturity (ACP, MCP, Portable Skills)

### 4.1 ACP (Agent Client Protocol) — `Subscription Harness Adapter` Contract
- **Spec & SDK Readiness:** ACP **v1** is **GA** and stable (`agentclientprotocol/agent-client-protocol`). Official SDKs exist for Rust (`agent-client-protocol` `2.0.0`, `agent-client-protocol-schema` `v1.22.x`) and TypeScript (`@agentclientprotocol/sdk` `2.12.x`). Protocol **v2** remains an unstable draft behind opt-in builder flags and is excluded under Plinth's No-Alpha Policy.
- **Bidirectional Wire Flow & Governance:**
  - Transport: Line-delimited JSON-RPC 2.0 over `stdio` between the client (**Subscription Harness Adapter**) and agent subprocess.
  - Lifecycle: `initialize` → `session/new` → `session/prompt` → streaming `session/update` notifications carrying text chunks, reasoning blocks, tool execution states, and standardized code diffs.
  - **Permission & Sandbox Boundary:** ACP exposes client-mediated capabilities (`session/request_permission`, `fs/*`, `terminal/*`). Instead of giving external CLI agents unrestricted local filesystem/shell privileges, Plinth's **Subscription Harness Adapter** acts as the ACP client—enforcing **Runner** filesystem/egress bounds and suspending high-risk `session/request_permission` requests into Plinth **Deferred Approval** **Gates**.
- **Native Harnesses vs. Official Adapters:**
  - **Native ACP:** **Gemini CLI** implements ACP natively (`--acp` over `stdio`); **Goose** supports ACP both as host and bridge.
  - **Official Adapters:** **Claude Code** (`@agentclientprotocol/claude-agent-acp`, superseding `@zed-industries/claude-code-acp`), **OpenAI Codex CLI** (`@agentclientprotocol/codex-acp`), and **OpenCode** (`opencode-acp`) expose standardized ACP interfaces via adapter subprocesses tracked in the official ACP Registry (`agentclientprotocol/registry`).

### 4.2 MCP (Model Context Protocol) — Breaking Transitions & Least Privilege
- **Spec Evolution & Breaking-Change Surface:**
  - `2025-03-26`: Replaced legacy HTTP+SSE with **Streamable HTTP** (client HTTP POST to a single endpoint, returning JSON or request-scoped SSE).
  - `2025-06-18` & `2025-11-25`: Hardened **OAuth 2.1** flows—mandating PKCE (`S256`), RFC 8707 Resource Indicators (binding tokens to target MCP servers), RFC 9728 Protected Resource Metadata, and RFC 8414/7591 discovery/DCR.
  - **`2026-07-28` ("MCP 2.0") — Major Breaking Shift:** Removed mandatory protocol-level sessions (`Mcp-Session-Id`) and the required `initialize` handshake path in favor of **stateless per-request metadata** (`_meta["io.modelcontextprotocol/protocolVersion"]` and `clientCapabilities`), introduced SEP-2243 HTTP routing headers (`Mcp-Method`, `Mcp-Name`, `Mcp-Param-*`) for proxy/gateway routing without body parsing, and replaced server-initiated core requests with `InputRequiredResult` (Multi Round-Trip Requests) and `io.modelcontextprotocol/tasks`.

| MCP Capability / Layer | `2025-11-25` (Stateful Line) | `2026-07-28` ("MCP 2.0" Stateless Line) | Plinth Impact |
| :--- | :--- | :--- | :--- |
| **Transport** | Streamable HTTP + `Mcp-Session-Id` | Stateless Streamable HTTP (`_meta` per call) | Eliminates sticky session state across scale-to-zero **Runners**. |
| **Proxy Routing** | Requires JSON-RPC body inspection | SEP-2243 headers (`Mcp-Method`, `Mcp-Name`, `Mcp-Param-*`) | **MCP Gateway** can route & enforce policy at HTTP layer. |
| **Multi-Turn Server Prompts** | Server-initiated requests | `InputRequiredResult` (`resultType` discriminator) | Maps cleanly to **Deferred Approvals** without open sockets. |
| **Rust SDK (`rmcp`)** | `2.x` (`>= 2.1.0` security floor) | `3.x` (backward-compatible with `2025-11-25`) | Pin `rmcp >= 3.x`; patches `CVE-2026-63127` & `CVE-2026-64684`. |
| **TS SDK** | `@modelcontextprotocol/sdk` v1.x (maint.) | `@modelcontextprotocol/server` + `client` v2 | Use modular v2 packages for TS UI/tooling surfaces. |
- **SDK Readiness & Mandatory Security Floor:**
  - **Rust (`rmcp` `3.x`, up to `3.12.x`):** Official `modelcontextprotocol/rust-sdk` supports `2026-07-28` while retaining backward compatibility for `2025-11-25`. Modular features (`transport-streamable-http-server`, `transport-streamable-http-client-reqwest`, `auth`) fit Plinth's Rust core cleanly. **Mandatory Policy Floor:** Pin **`rmcp >= 2.1.0`** (preferring `3.x`) because `2.0.0` fixed `CVE-2026-63127` (OAuth metadata validation) and `2.1.0` fixed `CVE-2026-64684` (cross-origin auth-header leakage across HTTP redirects).
  - **TypeScript (`v2` vs. `v1`):** Adopt modular v2 packages (**`@modelcontextprotocol/server`**, **`@modelcontextprotocol/client`**, `@modelcontextprotocol/core`) for `2026-07-28` compliance; `@modelcontextprotocol/sdk` v1.x is maintenance-only (`2025-11-25`).
- **Per-Phase / Per-Agent Least-Privilege Tool Scoping:** Registering raw `.mcp.json` servers directly inside an **Executor** creates context bloat (schema overload degrading tool accuracy) and full-catalog blast radius. Plinth should place a **Runner / Control Plane MCP Gateway** between **Executors** and upstream MCP servers to:
  1. **Broker Credentials:** Hold upstream OAuth 2.1 refresh/access tokens outside the **Runner** sandbox.
  2. **Filter `tools/list` per Phase:** Expose only the exact tool subset declared in the active **Phase** / **Capability Profile**.
  3. **Gate `tools/call`:** Enforce tool-level OAuth scopes (aligned with SEP-1880) and route elevated/mutating tool invocations through Plinth **Deferred Approvals**.

### 4.3 Portable Skills (`.agents/skills` / `agentskills.io`)
- **Directory & Manifest Standard:** Self-contained Git-versioned directory:
  ```text
  .agents/skills/<skill-name>/
  ├── SKILL.md          # Required: YAML frontmatter + Markdown procedure
  ├── scripts/          # Optional: Deterministic helper scripts
  ├── references/       # Optional: On-demand reference docs
  └── assets/           # Optional: Templates or static configs
  ```
  YAML frontmatter pins `name` (<= 64 chars, `[a-z0-9-]`) and `description` (<= 1024 chars, used for routing/matching), plus optional `license`, `compatibility`, and `metadata`.
- **Three-Stage Progressive Disclosure:**
  1. *Discovery:* Load only `name` + `description` at **Phase** startup (minimal context footprint).
  2. *Activation:* Load full `SKILL.md` only when task semantics match `description`.
  3. *Execution:* Fetch `references/` or run `scripts/` only when step instructions require them.
- **Cross-Harness Portability:** Natively recognized across Claude Code, Codex environments, Cursor, Gemini CLI, and open-source harnesses—allowing Plinth **Capability Profiles** to mount one canonical Git-tracked skill library across both the **Built-in Harness** and **Subscription Harness Adapters**.

---

## 5. Plinth Target Architecture Mapping

| Plinth Concept | Selected GA / Beta Stack | Boundary & Policy Enforcement |
| :--- | :--- | :--- |
| **Inference Gateway** | Embedded `switchyard-libsy` (`Beta`) + Plinth `reqwest` HTTP executor | Owns credentials, `StageRouter` escalation, `local-only`/`strict-zdr` pins, `allow_fallbacks: false`, and **Phase** budget caps. |
| **Built-in Harness** | OpenAI-compatible `/v1/chat/completions` + OpenRouter/provider adapters | Consumes `usage.cost` & `cached_tokens`, enforces cache-safe static prompts, applies **Capability Profile** tool-strictness flags. |
| **Subscription Harness Adapter** | **ACP v1** (`agent-client-protocol` `2.0.0` / `@agentclientprotocol/sdk` `2.12.x`) | Drives Gemini CLI (`--acp`), Goose, OpenCode (`opencode-acp`), Claude Code, and Codex CLI via `stdio` JSON-RPC 2.0. |
| **Tool & Credential Gateway** | **MCP** (`rmcp >= 3.x` Rust, `@modelcontextprotocol/*` v2 TS) | Brokers OAuth 2.1 (PKCE + RFC 8707), filters `tools/list` per **Phase**, maps `session/request_permission` & `tools/call` to **Deferred Approvals**. |
| **Capability Profile Skills** | **Portable Skills** (`.agents/skills/<name>/SKILL.md`, `agentskills.io`) | Git-versioned, three-stage progressive disclosure shared identically across **Built-in Harness** and ACP **Executors**. |

---

## 6. Newly-Surfaced Architecture Decisions for Downstream Tickets

1. **Trait Boundary Over `switchyard-libsy` (`Beta`):** Wrapping `libsy`'s `Algorithm` trait behind Plinth's own **Inference Gateway** interface shields **Workflow** specs from pre-`1.0` breaking changes—what should Plinth's canonical routing metadata schema (`Phase`, privacy tier, remaining budget, failure streak) look like?
2. **OpenRouter vs. Direct Provider Credentials:** Should Plinth default BYOK users to OpenRouter for single-key convenience + `usage.cost` telemetry while offering direct Fireworks/Together/Groq/Cerebras adapters for lower latency and stricter ZDR SLAs?
3. **MCP `2026-07-28` vs. `2025-11-25` Gateway Translation:** Since many third-party MCP servers still speak stateful `2025-11-25` Streamable HTTP while `rmcp 3.x` / TS v2 default to stateless `2026-07-28`, should Plinth's **MCP Gateway** normalize both versions transparently?
4. **ACP Permission Mapping to `Deferred Approval`:** How should ACP's synchronous `session/request_permission` RPC interact with Plinth's asynchronous **Deferred Approval** pause/resume model (e.g., short-timeout wait vs. checkpointing and re-hydrating the ACP subprocess)?

---

## Primary Sources Cited
- `NVIDIA-NeMo/Switchyard` (Stability matrix, `switchyard-libsy`, `StageRouter`): https://github.com/NVIDIA-NeMo/Switchyard
- `NVIDIA/NeMo-Relay` (`nemo-relay` Beta status, `ScopeStack`, ATOF/OTel): https://github.com/NVIDIA/NeMo-Relay
- OpenRouter Documentation (ZDR, `provider.allow_fallbacks`, automatic `usage` accounting): https://openrouter.ai/docs
- `BerriAI/litellm`: https://github.com/BerriAI/litellm
- `Portkey-AI/gateway`: https://github.com/Portkey-AI/gateway
- `maximhq/bifrost`: https://github.com/maximhq/bifrost
- `vllm-project/semantic-router`: https://github.com/vllm-project/semantic-router
- `lm-sys/RouteLLM`: https://github.com/lm-sys/RouteLLM
- Open-Weight Provider Docs: Together AI (`together.ai`), Fireworks AI (`fireworks.ai`), Groq Trust Center & Docs (`groq.com`), Cerebras (`cerebras.ai`), DeepInfra (`deepinfra.com`), vLLM (`vllm.ai`)
- Agent Client Protocol (Spec, Rust SDK, TS SDK, Registry): https://agentclientprotocol.com and https://github.com/agentclientprotocol/agent-client-protocol
- Model Context Protocol (Spec `2025-03-26` / `2025-11-25` / `2026-07-28`, OAuth 2.1, `rust-sdk` `rmcp`, `typescript-sdk` v2): https://modelcontextprotocol.io and https://github.com/modelcontextprotocol/rust-sdk
- Agent Skills Open Specification: https://agentskills.io
