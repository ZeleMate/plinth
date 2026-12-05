# Multi-Harness Control Planes, Subscription Harness Adapters, and Alignment UX

> **Ticket**: Imported Research Baseline (prior ticket #4) (`ZeleMate/plinth (imported research baseline)`)
> **Scope**: Primary-source architectural study of T3 Code, Lucas Meijer's `AgentsInTheCloud` and `lplan` alignment UX, official programmatic **Executor** interfaces (Claude Code, OpenAI Codex, Google Antigravity, Cursor CLI, OpenCode, Pi, OpenRouter API), and open agent protocols (ACP, MCP).
> **Vocabulary**: All design concepts use the canonical domain terms defined in [`GLOSSARY.md`](../../GLOSSARY.md). Upstream tool/protocol symbols appear in `code spans` when referenced verbatim.

---

## Executive Summary

Modern multi-agent coding tools converge on a clean separation between a **local-first control plane** and **officially authenticated, vendor-sanctioned agent runtimes**:

1. **Control-Plane Separation (`pingdotgg/t3code`)**: Driving user-installed coding harnesses cleanly over official local subprocess/RPC interfaces—never extracting, proxying, or reselling consumer OAuth tokens—preserves Bring-Your-Own-Subscription (BYOS) compliance while enabling unified event-sourced **Run State** (SQLite), isolated git worktree **Runners**, and turn-level hidden git ref checkpoints.
2. **Isolation & Evaluation-First UX (`lucasmeijer/AgentsInTheCloud` + `lplan`)**: Moving from ad-hoc chat loops to container-per-workspace **Runners**, structured **Artifacts** (such as standalone HTML review views), and low-friction human alignment **Gates** (proposal-first ordering by blast radius, terse replies, unread-tail safety on partial rejection, progressive-disclosure foldouts) protects human review bandwidth.
3. **Hybrid Executor Surface**: Every tier-1 BYOS harness (Claude Code, Codex, Antigravity, Cursor) exposes an official headless CLI with NDJSON streaming and session resume, and several also expose stateful bidirectional JSON-RPC/SDK interfaces (`codex app-server`, Claude `stream-json` bidirectional stdio, Antigravity Python SDK, Pi `--mode rpc`). However, **ToS boundaries differ sharply between CLI execution and SDK/OAuth usage**—most notably Anthropic's strict prohibition on consumer OAuth credentials inside third-party harnesses and `--bare` mode's API-key-only requirement.
4. **Protocol Strategy (ACP + MCP)**: **ACP** (`agentclientprotocol`) provides an LSP-like universal adapter for the long tail of coding agents (and standardized `session/request_permission` callbacks), while **MCP** (`modelcontextprotocol.io`) provides **Phase**-scoped tool/data injection and out-of-band human elicitation. Native **Subscription Harness Adapters** remain necessary for tier-1 **Executors** to preserve structured JSON Schema output, granular cost telemetry, and deterministic sandbox/tool restrictions that ACP does not yet standardize.

---

## 1. T3 Code (`pingdotgg/t3code`): Local Control-Plane Architecture

**Primary Sources**:
- [github.com/pingdotgg/t3code](https://github.com/pingdotgg/t3code) (MIT-licensed monorepo, `apps/server`, `docs/internals/overview.md`, `docs/internals/providers.md`)
- [t3.codes](https://t3.codes)

### 1.1 Server Daemon & Event-Sourced State Engine

T3 Code is structured as a TypeScript/Bun monorepo separating thin client surfaces (Electron desktop, web UI, iOS/Android mobile apps) from a local host daemon (`apps/server`) started via the `t3` CLI or bundled inside the desktop app:

- **Effect-TS Service Architecture**: `apps/server` uses the `effect` ecosystem for dependency injection, scoped resource lifecycles, and typed concurrency across background subprocesses.
- **Command → Event → Projector Loop (`apps/server/src/orchestration-v2/`)**: Clients never invoke coding agents directly. Instead, clients send typed WebSocket RPC commands (e.g., `thread.turn.start`, `thread.approval.respond`, `thread.user-input.respond`) via `orchestration.dispatchCommand`. A pure decider turns commands into persisted events stored in local SQLite (`statev2.sqlite`); projectors derive read models for clients; queue-backed reactors execute external side effects against adapters and emit receipts.
- **Real-Time Multi-Client Sync & Remote Connectivity (`t3 connect`)**: Clients subscribe to live streams (e.g., `thread.message.assistant.delta`) via `orchestration.subscribeThread`. Remote access from mobile or secondary devices runs over LAN, Tailscale, or T3 Connect relay routing with preflight authorization—keeping credentials and execution strictly on the developer's machine.

### 1.2 Git Worktrees & Hidden Checkpoint Refs

To allow concurrent tasks without colliding on a shared working tree:
- **Worktree Isolation**: Each thread can run in its own isolated git worktree with git-ignored local metadata (`.t3`), enabling safe parallel edits, test runs, visual diff reviews, and one-click commit/push/PR flows.
- **Turn-Boundary Checkpoints**: Every turn concludes by recording a **checkpoint** as a hidden git reference. This gives the control plane zero-cost deterministic diffing, rollback, and state restoration independent of the underlying coding agent's internal history.

### 1.3 Pluggable Adapter & Registry Layer

Because coding harnesses use incompatible transports (Codex's JSON-RPC `app-server` over stdio, Claude Code's CLI/SDK, Cursor's CLI, OpenCode, Antigravity, ACP binaries), T3 Code decouples static configuration from live subprocesses under `apps/server/src/provider/`:

- **`ProviderAdapter.ts`**: Common contract normalizing session lifecycle, turn start/interrupt, approval responses, user-input responses, and normalized streaming events.
- **Driver + Adapter Pairs (`apps/server/src/provider/Layers/`)**: Each integration registers a driver (`driverKind`, `configSchema`, `create` factory) paired with an adapter (e.g., `ClaudeAdapter` / `ClaudeAdapterV2`, `CodexAdapter`, Cursor, OpenCode, Google Antigravity, Grok Build, plus an ACP registry/driver for generic ACP-compliant binaries).
- **Registries & Routing**: `ProviderInstanceRegistry` validates static user configs against each driver's schema; `ProviderAdapterRegistry` resolves a `ProviderInstanceId` to its running adapter; `ProviderService` maps abstract thread operations onto the bound instance, allowing mid-thread handoffs between different underlying harnesses.

### 1.4 Clean BYOS Boundary (No Token Reselling or OAuth Hijacking)

T3 Code stays on the compliant side of vendor Terms of Service through three architectural invariants:
1. **Zero Token Intermediation**: T3 Code does not sell tokens, run an inference proxy, or mint/extract provider OAuth credentials.
2. **Official Local Binaries Only**: It launches the user's already-installed, officially authenticated CLIs/daemons (`claude auth login`, `codex login`, etc.) on the user's own host.
3. **Credential Isolation in Local State**: `statev2.sqlite` stores orchestration metadata, project paths, and event logs without persisting raw provider session tokens.

### 1.5 Architectural Takeaways for Our Orchestrator

| T3 Code Pattern | Adopt or Diverge for `plinth` |
|---|---|
| Event-sourced SQLite state + decider/projector/reactor | **Adopt** for crash-resilient **Run State** and multi-client observability. |
| Hidden git ref checkpoints at turn boundaries | **Adopt** at **Phase** and **Gate** boundaries for deterministic rollback and diff inspection. |
| `Adapter` interface + driver/instance registries | **Adopt** as our **Executor** registry (unifying **Subscription Harness Adapters** and the **Built-in Harness**). |
| Open-ended interactive thread model | **Diverge**: Our **Orchestrator** is **Workflow**/**Phase**/**Artifact**-driven, executing bounded **Phases** in fresh context windows with explicit **Artifact** visibility and deterministic policy/budget enforcement. |

---

## 2. Lucas Meijer's `AgentsInTheCloud` and `lplan` Alignment UX

**Primary Sources**:
- [github.com/lucasmeijer/AgentsInTheCloud](https://github.com/lucasmeijer/AgentsInTheCloud) (`AGENTS.md`, `docs/automation.md`)
- [agentsinthecloud.com](https://agentsinthecloud.com)
- Lucas Meijer's Pi extensions and talks: `pi-bash-live-view`, `pi-terminal-signals` ([pi.dev](https://pi.dev)), *"A love letter to Pi"* (AI Engineer / AI Tinkerers)

### 2.1 `AgentsInTheCloud`: Remote Container Workspaces & Session Architecture

`AgentsInTheCloud` (MIT-licensed) is designed to run autonomous coding agents (Claude Code, Pi, Codex, and others) asynchronously on developer-owned infrastructure (VPS, dedicated Linux host, or local Mac Mini) without locking into a single AI lab:

- **Container-per-Workspace Runner**: Every task runs in its own isolated Docker container ("a mini-computer per workspace") with default inter-workspace network isolation. Each workspace bundles a terminal, live browser preview, and VS Code/file viewer accessible over a desktop and mobile web UI.
- **Event-Sourced Session Timeline**: Reasoning steps, tool calls, approvals, questions, plans, and errors are recorded sequentially on a shared event-sourced timeline, paired with live cost/usage tracking where reported by the underlying harness.
- **Workspace Lifecycle (`land`)**: Completing a task invokes a `land` action that commits changes, rebases as needed, and tears down the ephemeral container workspace.
- **Portable Skills & Minimalist Architecture**: Capabilities live in a standardized `.agents/skills` layout (mapped/symlinked into harness-specific paths like `.claude/skills`). Its `AGENTS.md` enforces minimal configuration, server-rendered HTML over heavy client SPA complexity, and direct error visibility (no defensive swallowing of failures).
- **Evaluation-First Artifacts**: Across `AgentsInTheCloud` and his *"A love letter to Pi"* talk, Meijer emphasizes optimizing for **human evaluation bandwidth** rather than raw terminal transcripts—having agents produce bespoke, self-contained **single-page HTML review artifacts** or interactive visual test harnesses so humans verify outcomes rapidly instead of reading walls of text.

### 2.2 `lplan` Alignment UX: Verification Status & Gate Design Formalization

> **Primary-Source Verification Note (Epistemic Hygiene)**
> During this research pass, two important distinctions were verified:
> 1. **Disambiguation**: The publicly indexed GitHub repository [`lnd3/lplan`](https://github.com/lnd3/lplan) is an unrelated 6-layer Git-submodule markdown planning framework (`ORIGIN.md` → `AXIOMS.md` → `theses/` → `master_plans/` → `projects/` → `designs/` → `actions/`). Do **not** conflate `lnd3/lplan` with Lucas Meijer's alignment UX workflow.
> 2. **Source Availability**: While `lucasmeijer/AgentsInTheCloud` (and community forks like *Kintsugi* adding editable per-agent plan panes shared via plan tools) publicly documents structured planning, evaluation-first HTML artifacts, and mental-bandwidth preservation, the verbatim prompt/skill text of Lucas Meijer's personal `lplan` workflow (opinionated proposal-first alignment, blast-radius ordering, `accept` / `3b` terse replies, partial-rejection unread-tail assumption, progressive-disclosure foldouts) was not publicly indexed in searchable web repositories at the time of this research. Where we describe the `lplan` interaction mechanics below, we treat them as **target alignment-UX design requirements** for our **Gate** layer rather than verified lines of a public file.

Translating those `lplan` alignment mechanics into our **Orchestrator**'s **Gate** architecture yields four high-leverage primitives:

1. **Opinionated Proposal-First Artifact**: Instead of open-ended interrogations ("What do you want me to do about X?"), the planning **Phase** emits a concrete, opinionated proposal **Artifact** containing numbered decisions with a clearly marked default recommendation (`a`) and concise alternatives (`b`, `c`). This shifts human effort from *generation* to *editing/veto*.
2. **Blast-Radius Ordering**: Decisions in the **Gate** **Artifact** are strictly sorted descending by architectural irreversibility and blast radius (data model, security/auth boundary, public contract first; local naming/formatting last). If a human rejects item #2, downstream items #3..N are invalidated early before wasting review attention.
3. **Terse Human Reply Grammar & Unread-Tail Safety**:
   - `accept` (or `lgtm`) approves all remaining proposed defaults and unlocks the next **Phase**.
   - Shorthand overrides such as `3b` or `2: use SQLite instead of JSONL` select/revise specific numbered decisions.
   - **Critical safety invariant (partial rejection assumes unread tail)**: If a human replies with a critique or override on item `k` (e.g., `3b` or `2 needs to stay read-only`) *without* an explicit `accept rest`, the **Orchestrator** MUST **not** assume items `k+1..N` were read or approved. The **Gate** re-runs the alignment **Phase** with item `k`'s revision, recomputes impacted downstream items, and re-presents the updated tail for confirmation.
4. **Progressive-Disclosure Foldouts**: Each numbered decision displays a compact 1–2 line summary and recommendation at top level, while rationale, rejected trade-offs, affected file lists, and code/diff evidence live inside collapsible foldouts (`<details>` in Markdown/HTML or expandable nodes in TUI/web UI). This aligns directly with Meijer's single-page HTML review artifact philosophy.

---

## 3. Official Programmatic Interfaces for Target Executors

### 3.1 Claude Code CLI (`claude`) & Claude Agent SDK

**Primary Sources**:
- Local official binary verification (`claude --help` inspected directly)
- [code.claude.com/docs/en/cli-reference](https://code.claude.com/docs/en/cli-reference), [code.claude.com/docs/en/headless](https://code.claude.com/docs/en/headless), [code.claude.com/docs/en/legal-and-compliance](https://code.claude.com/docs/en/legal-and-compliance)
- [github.com/anthropics/claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript) (`@anthropic-ai/claude-agent-sdk`), [github.com/anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)

**Key Programmatic Capabilities (verified via `claude --help` & official docs)**:
- **Headless & Bidirectional Streaming**:
  - Single-shot / turn execution: `claude -p "<prompt>" --output-format stream-json --verbose` (also supports `text` and single-blob `json`). Add `--include-partial-messages`, `--include-hook-events`, and `--forward-subagent-text` for granular telemetry.
  - Persistent bidirectional IPC: `--input-format stream-json --output-format stream-json` (+ `--replay-user-messages`) turns `claude -p` into a stateful stdio JSON-stream subprocess.
- **Structured Outputs**: `--json-schema '<json-schema>'` enforces strict JSON Schema validation, returning the validated payload in `structured_output`.
- **Session Control & Isolation**: `--resume <session-id>`, `--continue`, `--fork-session`, `--session-id <uuid>`, `--no-session-persistence`, and `--system-prompt-snapshot on|off` (locks rendered system prompt across resumes for prompt-cache stability).
- **Least-Privilege Tool Scoping & Sandboxing**:
  - `--tools <tools...>` restricts available built-in tools (`""` disables all tools; e.g., `"Read,Grep,Glob"` for read-only **Phases**).
  - `--allowedTools` / `--disallowedTools` provide pattern-level allow/deny (e.g., `"Bash(git *)"`, `"mcp__*"`).
  - `--permission-mode plan|dontAsk|acceptEdits|auto|manual|bypassPermissions` + `--permission-prompts host|none`.
  - `--restricted`: Removes command/code-execution tools (`Bash`, `PowerShell`, etc.) and `WebFetch` unless explicitly named in `--tools`, ignores user/project/local settings, confines file tools to working dirs, and refuses `bypassPermissions`.
  - `--strict-mcp-config --mcp-config <file>`: Prevents ambient user MCP servers from leaking into a **Phase**.
  - **Critical Isolation vs. Auth Discovery (`--bare` vs. `--safe-mode`)**:
    - `--bare` skips user hooks, LSP, plugins, auto-memory, keychain reads, and `CLAUDE.md` auto-discovery (`CLAUDE_CODE_SIMPLE=1`), **but strictly requires `ANTHROPIC_API_KEY` or `apiKeyHelper`—it never reads OAuth or keychain**.
    - `--safe-mode` (`CLAUDE_CODE_SAFE_MODE=1`) disables user customizations (`CLAUDE.md`, skills, plugins, hooks, MCP servers, workflows) **while keeping normal OAuth auth, model selection, built-in tools, and permissions intact**. For a BYOS **Subscription Harness Adapter**, `--safe-mode` (combined with `--tools`, `--permission-mode`, and `--strict-mcp-config`) is vastly superior to `--bare`, whereas `--bare` is ideal for API-key runs.
- **Budget & Cost Telemetry**: Emits `total_cost_usd` and token usage in JSON/stream-json results (estimated API-equivalent cost for subscription users) and enforces hard headless spend caps via `--max-budget-usd <amount>`.
- **Claude Agent SDK**: TypeScript (`@anthropic-ai/claude-agent-sdk`) and Python (`claude-agent-sdk`) libraries wrapping the Claude Code loop with programmatic hooks, in-process MCP servers, subagents, and permission callbacks.
- **ToS & Auth Boundary**: Anthropic's Consumer Terms and `legal-and-compliance` docs restrict consumer Pro/Max OAuth tokens strictly to native Anthropic surfaces (`claude.ai` and the official unmodified `claude` binary). Extracting/reusing consumer OAuth tokens in third-party harnesses or reselling/intermediating usage violates ToS. Programmatic apps built on the Agent SDK must authenticate with Console API keys (higher-tier Max/Team plans include bundled monthly API credits for Agent SDK / `claude -p`). Our **Subscription Harness Adapter** must therefore spawn the user's unmodified local `claude` binary cleanly and never touch OAuth tokens directly.

---

### 3.2 OpenAI Codex CLI (`codex exec`), Codex App Server, and Codex SDK

**Primary Sources**:
- [github.com/openai/codex](https://github.com/openai/codex) (`codex-rs/app-server`)
- [developers.openai.com/codex/noninteractive](https://developers.openai.com/codex/noninteractive), [developers.openai.com/codex/app-server](https://developers.openai.com/codex/app-server), [developers.openai.com/codex/cli/reference](https://developers.openai.com/codex/cli/reference), [developers.openai.com/codex/sdk](https://developers.openai.com/codex/sdk)

**Key Programmatic Capabilities**:
- **Non-Interactive CLI (`codex exec`)**:
  - Streams progress diagnostics to `stderr` and final output to `stdout`.
  - `--json` switches `stdout` to a JSONL event stream (`thread.started` with `thread_id`, `turn.started`, `item.completed`, `turn.completed` with token usage).
  - `--output-schema <file>` enforces strict JSON Schema output. *(Upstream caveat: GitHub issues in `openai/codex` document edge cases where active MCP/tools or certain schema keywords can interfere with strict output enforcement, and historical parity gaps between `--output-schema` and `codex exec resume`—our adapter should validate parsed JSON deterministically outside the LLM.)*
  - Session resume: `codex exec resume <thread_id>` or `--last`.
- **Codex App Server (`codex app-server`)**:
  - Official bidirectional JSON-RPC 2.0 daemon bundled inside the `codex` binary, speaking over `stdio` or WebSocket (`--listen ws://127.0.0.1:4500`). Powers OpenAI's VS Code extension, desktop app, and T3 Code's `CodexAdapter`.
  - Lifecycle: `initialize` handshake → `thread/start` (passing `cwd`, model, sandbox policy, `instructionSources`) → `turn/start` → streaming notifications (`item/started`, `item/delta`, `item/completed`) + interactive client-resolved approval callbacks (`commandExecution`, `fileChange`).
  - *(Upstream caveat: watch for fast-fail sandbox denial races where `item/started` or exit events can be skipped on immediate sandbox rejection.)*
- **Codex SDK (`@openai/codex-sdk`)**: TypeScript SDK for embedding Codex threads programmatically.
- **Sandboxing**: Built-in OS-level sandboxes (`read-only`, `workspace-write`, `danger-full-access`, using Linux `bwrap` / macOS Seatbelt), plus `codex sandbox --permission-profile <profile>` and self-hosted `codex exec-server` for remote command isolation.
- **ToS & Auth Boundary**: `codex login` authenticates against ChatGPT Plus/Pro/Business/Enterprise subscriptions (drawing from a shared rolling usage pool under OpenAI Terms of Use); `OPENAI_API_KEY` switches to pay-as-you-go API billing. Driving the official `codex` binary (`codex exec` or `codex app-server`) on the user's machine is sanctioned; siphoning or multiplexing subscription tokens across third-party backends violates ToS.

---

### 3.3 Google Antigravity (`agy` CLI & Python SDK)

**Primary Sources**:
- [antigravity.google/docs/cli/reference.md](https://antigravity.google/docs/cli/reference.md), [antigravity.google/docs/permissions.md](https://antigravity.google/docs/permissions.md), [antigravity.google/docs/sandbox.md](https://antigravity.google/docs/sandbox.md)
- [github.com/google-antigravity/antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) (`pip install google-antigravity`)

**Key Programmatic Capabilities**:
- **Antigravity CLI (`agy`)**:
  - Headless execution: `agy -p` / `--prompt` / `--print`, separating output (`stdout`) from diagnostics/progress (`stderr`).
  - Structured streaming: `--output-format text|json|stream-json` (NDJSON with live tool calls, token usage, and progress). Supports bidirectional IPC via `--input-format stream-json --output-format stream-json`.
  - Session resume: `agy -c` / `--continue`, or `agy --conversation <conversation_id>`.
  - Permissions & Sandboxing: Declarative rule engine in `~/.gemini/antigravity-cli/settings.json` with strict **`Deny > Ask > Allow`** precedence and target matchers (e.g., `command(git)`, `command(regex:npm run (build|lint))`, `write_file(src/)`), presets (`Default`, `Auto`, `Turbo`), `--sandbox` (OS-native macOS `sandbox-exec` Seatbelt / Linux namespaces blocking `~/.ssh` and `.env`), and `--dangerously-skip-permissions`.
- **Antigravity Python SDK (`google-antigravity`)**:
  - Bundles the compiled runtime binary inside platform-specific PyPI wheels.
  - **Read-only by default**: `LocalAgentConfig` runs in read-only mode unless `capabilities=CapabilitiesConfig()` is explicitly supplied to unlock write/shell tools—an ideal fit for least-privilege **Phase** scoping.
  - Exposes async streaming for response tokens, `response.thoughts`, and strongly-typed `response.tool_calls`; persists/resumes sessions via `save_dir` + `conversation_id`; provides native usage & budget tracking (`agent.conversation.total_usage`, `BudgetScope.LIFETIME`).
- **ToS & Auth Boundary**: Supports `oauth-personal` (Google Free/Pro/Ultra), `oauth-business` (Workspace/Gemini Enterprise), and `gemini-api-key` / GCP ADC. Google Antigravity Additional Terms strictly prohibit unauthorized third-party OAuth-bridge wrappers (resulting in 403/suspension); our **Subscription Harness Adapter** must invoke only the official `agy` binary or official `google-antigravity` SDK.

---

### 3.4 Cursor CLI (`agent` / `cursor-agent`)

**Primary Sources**:
- Cursor CLI official documentation ([cursor.com](https://cursor.com) CLI docs)

**Key Programmatic Capabilities**:
- Headless execution via `agent -p` (or `cursor-agent -p`) with `--output-format stream-json` (+ `--stream-partial-output` for token deltas).
- Session resume via `--resume <chatId>` or `--continue`.
- Built-in mode scoping: `--mode agent` (full write/shell), `--mode plan` (design/blueprint), and `--mode ask` (read-only exploration). Unattended automation uses `--force` / `--yolo` while respecting `.cursor/rules` deny rules.
- Auth via `agent login` (Cursor subscription pool) or `CURSOR_API_KEY` for headless/CI environments.

---

### 3.5 OpenCode, Pi (`pi-coding-agent`), and OpenRouter API

These three projects are dual-purpose for our architecture: OpenCode and Pi can serve either as **Executors** or as architectural blueprints (or embeddable runtimes) for our **Built-in Harness**, while OpenRouter is a premier direct-API gateway for our **Built-in Harness**.

#### OpenCode (`anomalyco/opencode`, formerly `sst/opencode`)
- **Primary Sources**: [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode), [opencode.ai/docs/sdk/](https://opencode.ai/docs/sdk/), `@opencode-ai/sdk` (v1) / `@opencode/sdk` (v2).
- **Architecture**: Provider-agnostic client/server coding harness with local SQLite session persistence.
- **Interfaces**:
  - `opencode run --format json --session <id> --agent <plan|build> "<prompt>"` (NDJSON streaming; `--agent plan` provides read-only analysis).
  - `opencode serve` (headless HTTP API secured by `OPENCODE_SERVER_PASSWORD`, paired with `opencode attach` or programmatic `createOpencodeServer()` / `createOpencodeClient()` SDK).
  - `opencode acp` (native ACP server mode).

#### Pi (`badlogic/pi-mono` / `@earendil-works/pi-coding-agent`)
- **Primary Sources**: [github.com/badlogic/pi-mono](https://github.com/badlogic/pi-mono), [pi.dev](https://pi.dev)
- **Architecture**: Minimal, highly hackable TypeScript coding harness explicitly designed to be embedded and extended rather than imposing a monolithic workflow.
- **Four Official Runtime Modes**:
  1. Interactive TUI
  2. Print / JSON Mode (`pi --mode json` — NDJSON events: `message_start`, `message_update`, `message_end`, `turn_end`, `agent_end`)
  3. **RPC Mode (`pi --mode rpc --no-session`)** — stateful bidirectional JSON protocol over `stdin`/`stdout` with correlation `id`s and bundled `RpcClient`
  4. **In-Process TypeScript SDK (`@earendil-works/pi-coding-agent`)** — `createAgentSession()` / `createAgentSessionRuntime()`, custom `ModelRuntime`, explicit tool allowlists (e.g., `read`, `grep`), and tree-structured session branching.

#### OpenRouter API (`openrouter.ai`)
- **Primary Sources**: [openrouter.ai/docs/guides/best-practices/usage-accounting](https://openrouter.ai/docs/guides/best-practices/usage-accounting), [openrouter.ai/docs/guides/routing/provider-selection](https://openrouter.ai/docs/guides/routing/provider-selection), [openrouter.ai/docs/guides/features/structured-outputs](https://openrouter.ai/docs/guides/features/structured-outputs), [openrouter.ai/docs/api-reference](https://openrouter.ai/docs/api-reference)
- **OpenAI-Compatible Gateway**: Single endpoint across Anthropic, OpenAI, Google, open-weights, and specialized providers.
- **Automatic Usage & Exact Cost Accounting**: Every streaming and non-streaming response automatically includes a `usage` object (deprecated `usage: { include: true }` is no longer required) containing `prompt_tokens`, `completion_tokens`, `total_tokens`, `prompt_tokens_details` (`cached_tokens`, `cache_write_tokens`), `completion_tokens_details` (`reasoning_tokens`), exact credit/USD `cost`, and `is_byok`. Historical verification is available via `GET /api/v1/generation?id=<gen_id>`.
- **Declarative Routing & Privacy Controls**: Per-request `provider` object supports `sort` (`"price"` / `:floor`, `"throughput"` / `:nitro`, `"latency"`), `order`, `only`, `ignore`, `allow_fallbacks`, `require_parameters: true` (ensures routing only to endpoints supporting strict `json_schema` structured outputs), and `zdr` / `dataCollection` (enforces Zero Data Retention endpoints—directly aligning with our local-first/privacy-preserving constraint).
- **BYOK Support**: Supports routing through user-supplied provider API keys (`is_byok: true`) with a generous monthly free-allowance tier before a 5% platform fee.

---

## 4. Open Agent Protocols: ACP and MCP

### 4.1 Agent Client Protocol (ACP)

**Primary Sources**:
- [agentclientprotocol.com](https://agentclientprotocol.com)
- [github.com/agentclientprotocol/agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol)
- Adapters: [`@agentclientprotocol/codex-acp`](https://github.com/agentclientprotocol/codex-acp), [`@agentclientprotocol/claude-agent-acp`](https://www.npmjs.com/package/@agentclientprotocol/claude-agent-acp)

**Protocol Design**:
- Originated by Zed Industries and co-developed with JetBrains (with a shared **ACP Agent Registry**); acts as the "LSP for AI coding agents."
- **Transport**: JSON-RPC 2.0 over newline-delimited `stdio` (local subprocesses) or HTTP/WebSockets (remote agents).
- **Core Methods**:
  - `initialize` — version & capability negotiation.
  - `session/new` — creates an isolated session with `cwd` and `mcpServers` list; returns `sessionId`.
  - `session/load` — restores a persisted session and replays history via `session/update`.
  - `session/prompt` — dispatches a user turn (text, file references, images).
  - `session/update` — agent→client streaming notifications (text chunks, thoughts, tool execution states, plan updates, stop reasons).
  - `session/request_permission` — agent→client authorization gate for file writes or shell execution, keeping the host **Orchestrator** in the security loop.
- **Official SDKs & Ecosystem**: TypeScript (`@agentclientprotocol/sdk`), Python (`agent-client-protocol`), Rust (`agent-client-protocol-schema`), Kotlin/Java (`acp-kotlin`). Native ACP agents include Gemini CLI, GitHub Copilot CLI, OpenCode (`opencode acp`), Goose, Cline, OpenHands, Mistral Vibe; adapter-backed agents include Claude Code (`claude-agent-acp`) and Codex (`codex-acp`).

**Fit & Limitations for Our Orchestrator**:
- **Strengths**: One generic ACP **Subscription Harness Adapter** unlocks the entire ACP Registry and natively routes tool permission requests (`session/request_permission`) into our **Orchestrator**'s deterministic policy engine.
- **Gaps vs. Native Adapters**: ACP is designed around interactive IDE sessions; it does not universally standardize strict JSON Schema structured outputs (`--json-schema` / `--output-schema`), hard USD spend caps (`--max-budget-usd`), uniform USD/cached-token telemetry, or harness-specific isolation flags (`--safe-mode`, `--restricted`, OS sandbox profiles).
- **Recommended Strategy**: Implement **native adapters** for tier-1 **Executors** (Claude Code, Codex, Antigravity) to capture full policy/schema/telemetry fidelity, plus **one generic ACP Adapter** for long-tail agents.

### 4.2 Model Context Protocol (MCP)

**Primary Sources**:
- [modelcontextprotocol.io/specification](https://modelcontextprotocol.io/specification) (`2025-03-26`, `2025-06-18`, `2025-11-25` revisions)

**Protocol Design & 2025 Evolution**:
- **Complementary Layer**: ACP governs *Orchestrator/Editor ↔ Agent*; MCP governs *Agent ↔ Tools/Data*. ACP's `session/new` explicitly passes `mcpServers` into the agent.
- **Streamable HTTP Transport** (introduced `2025-03-26`): Replaces legacy dual-connection HTTP+SSE with a single HTTP POST endpoint returning either a JSON object or a request-scoped SSE stream—cleaner for remote/containerized **Runners**.
- **Core Primitives**:
  - **Tools** (`tools/list`, `tools/call`) — now with read-only/destructive **tool annotations** and **structured tool outputs**.
  - **Resources** — URI-addressed read-only data contexts.
  - **Prompts** — reusable server-exposed prompt templates.
  - **Elicitation** (`2025-06-18`, expanded with URL-mode in `2025-11-25`) — allows servers to request structured form input or out-of-band URL flows (e.g., auth) with `accept` / `decline` / `cancel` semantics.
  - **Sampling** (`sampling/createMessage`) — server-to-client LLM completion requests (extended with tool calling in late 2025).

**Strategic Role in Our Orchestrator**:
1. **Least-Privilege Per-Phase Tool Injection**: Each **Phase** injects only the MCP servers authorized by the **Workflow** definition (e.g., `--mcp-config --strict-mcp-config` on Claude Code, `mcpServers` in ACP `session/new`, native MCP client in **Built-in Harness**).
2. **Uniform Artifact & Gate Bridge**: The **Orchestrator** itself can expose a tiny local MCP server to every **Executor** (e.g., `emit_artifact`, `propose_gate_decision`) so heterogeneous **Executors** produce schema-validated **Artifacts** even when a CLI lacks native `--json-schema` support.

---

## 5. Capability Comparison Matrix Across Official Executor Interfaces

| Executor Interface | Transport / Invocation | Streaming | Structured Output (JSON Schema) | Session Resume / Fork | Read-Only / Tool Restriction & Sandboxing | Usage & Cost Telemetry | ToS & Auth Boundary (BYOS vs. API) |
|---|---|---|---|---|---|---|---|
| **Claude Code CLI** (`claude -p`) | Subprocess (`-p`); one-shot or bidirectional `stream-json` stdio | NDJSON (`--output-format stream-json --verbose`, `--include-partial-messages`) | Native `--json-schema` (`structured_output` field) | `--resume <id>`, `--continue`, `--fork-session`, `--no-session-persistence` | `--tools ""` / allowlist, `--allowedTools`, `--disallowedTools`, `--restricted`, `--permission-mode plan\|dontAsk`, `--safe-mode`, `--strict-mcp-config` | Token usage + estimated `total_cost_usd`; hard cap `--max-budget-usd` | **BYOS compliant** when driving unmodified `claude` binary (`claude auth login`, `--safe-mode`). `--bare` forces API key only. Never extract OAuth tokens. |
| **Claude Agent SDK** (TS / Python) | In-process library wrapping Claude Code runtime | Async event/message iterator | Native structured output support | Session ID resume/fork | Programmatic tool allowlists, lifecycle hooks, permission callbacks, custom MCP | Token usage + `total_cost_usd` + budget controls | **API key required for products/apps** (`ANTHROPIC_API_KEY`; Max/Team plans include bundled API credits). Do not use consumer OAuth tokens for third-party harnesses. |
| **Codex CLI** (`codex exec`) | Subprocess (`codex exec`) | JSONL stdout (`--json`: `thread.started`, `item.*`, `turn.completed`); progress on stderr | `--output-schema <file>` *(caveat: verify outside LLM when MCP/resume active)* | `codex exec resume <thread_id>` / `--last` | OS-level sandbox profiles (`read-only`, `workspace-write`, `danger-full-access`; `bwrap`/Seatbelt) | Token usage in `turn.completed` events (no subscription-remaining-quota API) | **BYOS compliant** via `codex login` (ChatGPT Plus/Pro/Business/Enterprise shared pool) or `OPENAI_API_KEY` (API billing). |
| **Codex App Server** (`codex app-server`) | Persistent JSON-RPC 2.0 daemon (`stdio` or WebSocket) | Live JSON-RPC notifications (`item/started\|delta\|completed`) | Turn/model-level config (verify schema outside LLM) | `thread/start`, thread resume/history | Sandbox policy in `thread/start` + interactive `commandExecution`/`fileChange` approval callbacks | Turn/thread token telemetry | **BYOS compliant** via official bundled `codex` binary (`codex login`) or `OPENAI_API_KEY`. |
| **Antigravity CLI** (`agy -p`) | Subprocess (`-p`); one-shot or bidirectional `stream-json` stdio | NDJSON (`--output-format stream-json`); diagnostics on stderr | `--output-format json` (envelope; no native `--json-schema` flag documented) | `agy -c` / `--continue`, `--conversation <id>` | `settings.json` (`Deny > Ask > Allow`, `action(target)` rules), presets, OS `--sandbox` (Seatbelt/namespaces) | Token usage & progress in NDJSON stream | **BYOS compliant** via official `agy` binary (`oauth-personal` / `oauth-business`) or `gemini-api-key`/ADC. Third-party OAuth wrappers strictly banned. |
| **Antigravity Python SDK** (`google-antigravity`) | In-process Python async client + bundled compiled runtime binary | Async token stream, `response.thoughts`, typed `response.tool_calls` | Via model/tool wiring (no dedicated CLI schema flag) | `save_dir` + `conversation_id` | **Read-only by default**; write/shell tools require explicit `CapabilitiesConfig()` | `agent.conversation.total_usage`, `BudgetScope.LIFETIME` | Official Google SDK; uses authorized Google/Gemini credentials (never unofficial OAuth bridges). |
| **Cursor CLI** (`agent -p`) | Subprocess (`agent -p` / `cursor-agent -p`) | NDJSON (`--output-format stream-json`, `--stream-partial-output`) | JSON envelope (no native `--json-schema` flag documented) | `--resume <chatId>`, `--continue` | `--mode ask` (read-only), `--mode plan`, `--mode agent`, `--force`/`--yolo` (respects `.cursor/rules` deny) | Limited/plan-pooled telemetry | **BYOS compliant** via `agent login` (Cursor subscription) or `CURSOR_API_KEY`. |
| **OpenCode** (`run` / `serve` / SDK) | Subprocess (`opencode run`), HTTP server (`opencode serve`), ACP (`opencode acp`), or TS SDK | NDJSON (`--format json`) or HTTP/SSE stream | Tool/model dependent | SQLite `--session <id>` | `--agent plan` (read-only) vs. `--agent build`, permissions & plugins | Provider-reported token/cost metrics | Open-source harness; auth depends on configured upstream provider (API keys or sanctioned auth). |
| **Pi** (`pi-coding-agent`) | Subprocess (`--mode json` / `--mode rpc` stdio) or in-process TS SDK | NDJSON (`message_update`, `turn_end`, `agent_end`) or RPC events | Custom via SDK/tools | Tree-structured sessions, `--no-session` | Explicit tool allowlists in SDK (`read`, `grep`, etc.); minimal default surface | Provider-reported token/cost metrics | Open-source MIT harness; ideal **Built-in Harness** candidate or direct-API **Executor**. |
| **Built-in Harness + OpenRouter API** | Direct HTTPS (OpenAI-compatible Chat/Responses API) | SSE token & tool-call streaming | Native strict `json_schema` + `require_parameters: true` | **Orchestrator**-managed (explicit message arrays / **Artifacts**) | **100% Orchestrator-controlled** tool loop, sandboxed **Runner**, deterministic policy hooks | **Gold standard**: exact USD `cost`, `cached_tokens`, `cache_write_tokens`, `reasoning_tokens`, `is_byok`, `/api/v1/generation` | Pure pay-as-you-go API / BYOK (`zdr` / `dataCollection` privacy routing); zero subscription ToS risk. |
| **Generic ACP Adapter** (`agentclientprotocol`) | Subprocess JSON-RPC 2.0 over `stdio` (or HTTP/WS) | `session/update` notifications | Not standardized in core spec | `session/load` (capability-dependent; replays history) | Host-gated `session/request_permission` + scoped `mcpServers` in `session/new` | Not uniformly standardized across agents | Inherits ToS/auth of the underlying official ACP agent or adapter (`codex-acp`, `claude-agent-acp`, `opencode acp`). |

---

## 6. Newly-Surfaced Architectural Questions & Sharp Trade-Offs

These findings surface seven concrete design forks to resolve in downstream grilling tickets (**#7, #8, #9**):

1. **Native Adapters vs. ACP-First Adapter Layer (Grilling #7 / #8)**
   - *Trade-off*: Building only an ACP client cuts adapter code dramatically (supporting Claude via `claude-agent-acp`, Codex via `codex-acp`, OpenCode via `opencode acp`, Gemini CLI natively). **Cost**: losing Claude's `--json-schema`, `--max-budget-usd`, `--safe-mode`/`--restricted`, and Codex's explicit OS sandbox flags, while introducing an extra third-party bridge process that may lag upstream CLI releases.
   - *Sharp question*: Should we commit to **Native Tier-1 Adapters (Claude Code CLI, Codex, Antigravity) + 1 Generic ACP Adapter**, or bet on ACP-first and patch structured-output gaps via an Orchestrator-hosted MCP `emit_artifact` tool?

2. **Claude Code `--safe-mode` vs. `--bare` — Deterministic Phase Hygiene vs. BYOS Auth (Grilling #8)**
   - *Discovery*: `claude --bare` gives the cleanest deterministic **Phase** execution (no ambient hooks, plugins, or `CLAUDE.md`), **but explicitly disables OAuth/keychain and demands an API key**. Conversely, `claude --safe-mode` strips all user customizations while **preserving BYOS OAuth auth**.
   - *Sharp question*: Should our Claude Code **Subscription Harness Adapter** default to `--safe-mode --strict-mcp-config` for BYOS runs and switch to `--bare` only when an explicit `ANTHROPIC_API_KEY` is configured—and how do we replicate equivalent ambient-config isolation on Codex (`instructionSources`) and Antigravity?

3. **One-Shot Subprocess per Phase vs. Persistent Bidirectional RPC Daemon (Grilling #7 / #8)**
   - *Trade-off*: One-shot subprocesses (`claude -p`, `codex exec`, `agy -p`) match our isolated-**Phase** model cleanly, simplify crash recovery, and prevent state leakage. Persistent RPC daemons (`codex app-server`, `claude --input-format stream-json`, `pi --mode rpc`, ACP) enable mid-**Phase** interactive permission approvals, graceful turn interruption, and live human steering without process cold-start.
   - *Sharp question*: Do we standardize our **Executor** contract on **bidirectional streaming RPC** (so the **Orchestrator** owns mid-**Phase** tool approvals and cancellation), or keep **Phases** strictly non-interactive with pre-declared least-privilege tool allowlists and reserve human interaction exclusively for **Gates**?

4. **Build Our Built-in Harness from Scratch vs. Embed Pi / OpenCode Core (Grilling #7 / #8)**
   - *Trade-off*: Building a custom **Built-in Harness** directly on OpenRouter + first-party APIs gives total control over language stack (Python/Rust/Go/TS), policy hooks, secret redaction, and cost accounting with zero upstream churn. Embedding `@earendil-works/pi-coding-agent` (in-process SDK or `--mode rpc`) avoids re-implementing file editing, compaction, and tool loops—but couples the stack to TypeScript/Node/Bun (or forces an RPC boundary).
   - *Sharp question*: Does our implementation language choice (and our OWASP/Inspect AI security baseline) favor a minimal, auditable custom **Built-in Harness** over OpenRouter/native SDKs, or wrapping Pi's `--mode rpc`?

5. **Runner Isolation Tiering: Git Worktree + Hidden Ref Checkpoints vs. Container-per-Run (Grilling #9)**
   - *Trade-off*: T3 Code's git worktrees + hidden git ref checkpoints offer instant local DX and zero Docker overhead, but rely on each harness's OS sandbox (`--restricted`, `bwrap`, `sandbox-exec`) for security. `AgentsInTheCloud`'s Docker-container-per-workspace **Runner** gives true filesystem and inter-workspace network isolation, but complicates local BYOS CLI credential mounting and native macOS tooling.
   - *Sharp question*: Should our v1 **Runner** default to local git worktrees + OS sandboxes (with hidden git ref checkpoints per **Phase**) and treat Docker/VM containers as a pluggable high-assurance **Runner** for untrusted/YOLO **Phases**?

6. **Deterministic Gate Engine vs. Skill-Driven `lplan` Alignment UX (Grilling #7)**
   - *Trade-off*: Implementing `lplan` purely as a prompt/skill inside an **Executor** is fast to prototype, but leaves unread-tail safety and blast-radius ordering to LLM compliance. Enforcing a structured proposal **Artifact** schema in the **Orchestrator** (validated JSON → rendered with collapsible foldouts in CLI/TUI/HTML + deterministic parser for `accept` / `3b` that *refuses* to auto-approve unread tail items) guarantees the UX invariant across *every* **Executor** (Claude, Codex, Antigravity, Built-in Harness).
   - *Sharp question*: Should the **Orchestrator** own a first-class **Proposal Gate** schema + deterministic reply parser (using `emit_artifact` / `--json-schema`), or start with a Markdown convention and promote to structured JSON later?

7. **Asymmetric Budget Enforcement Across BYOS vs. Direct APIs (Grilling #9)**
   - *Trade-off*: OpenRouter returns exact USD `cost`, cached tokens, and reasoning tokens on every response; Claude Code `-p` returns estimated `total_cost_usd` and supports `--max-budget-usd`; Codex and Antigravity BYOS tiers draw from opaque rolling subscription quotas without a standard "quota remaining" API.
   - *Sharp question*: Should our deterministic budget policy define **two orthogonal budget envelopes** per **Workflow**/**Phase**—(a) hard USD + token caps for **Built-in Harness** / API-key **Executors**, and (b) hard turn-count, wall-clock timeout, and estimated-token caps for BYOS **Subscription Harness Adapters**?

---

## 7. Primary Source Index

- **T3 Code**:
  - Repository: https://github.com/pingdotgg/t3code
  - Site: https://t3.codes
- **Lucas Meijer / `AgentsInTheCloud` / Pi Ecosystem**:
  - Repository: https://github.com/lucasmeijer/AgentsInTheCloud
  - Project Portal: https://agentsinthecloud.com
  - Pi Agent (`pi-mono`): https://github.com/badlogic/pi-mono and https://pi.dev
  - Disambiguated (unrelated) `lplan` repo: https://github.com/lnd3/lplan
- **Claude Code & Claude Agent SDK**:
  - CLI Reference: https://code.claude.com/docs/en/cli-reference
  - Headless Mode: https://code.claude.com/docs/en/headless
  - Legal & Compliance: https://code.claude.com/docs/en/legal-and-compliance
  - TypeScript SDK: https://github.com/anthropics/claude-agent-sdk-typescript (`@anthropic-ai/claude-agent-sdk`)
  - Python SDK: https://github.com/anthropics/claude-agent-sdk-python
  - Local binary verification: `claude --help` (installed at `~/.local/bin/claude`)
- **OpenAI Codex**:
  - Repository: https://github.com/openai/codex (`codex-rs/app-server`)
  - Non-interactive Mode: https://developers.openai.com/codex/noninteractive
  - App Server Protocol: https://developers.openai.com/codex/app-server
  - CLI Reference & SDK: https://developers.openai.com/codex/cli/reference and https://developers.openai.com/codex/sdk
- **Google Antigravity**:
  - CLI Reference: https://antigravity.google/docs/cli/reference.md
  - Permissions & Security: https://antigravity.google/docs/permissions.md
  - Terminal Sandbox: https://antigravity.google/docs/sandbox.md
  - Python SDK: https://github.com/google-antigravity/antigravity-sdk-python (`google-antigravity`)
- **Cursor CLI**:
  - Official CLI Documentation: https://cursor.com
- **OpenCode**:
  - Repository: https://github.com/anomalyco/opencode (formerly `sst/opencode`)
  - SDK Docs: https://opencode.ai/docs/sdk/ (`@opencode-ai/sdk` / `@opencode/sdk`)
- **OpenRouter API**:
  - Usage Accounting: https://openrouter.ai/docs/guides/best-practices/usage-accounting
  - Provider Routing & Privacy (`zdr`): https://openrouter.ai/docs/guides/routing/provider-selection
  - Structured Outputs: https://openrouter.ai/docs/guides/features/structured-outputs
  - API Reference: https://openrouter.ai/docs/api-reference
- **Open Protocols**:
  - Agent Client Protocol (ACP): https://agentclientprotocol.com and https://github.com/agentclientprotocol/agent-client-protocol
  - ACP Adapters: https://github.com/agentclientprotocol/codex-acp and https://www.npmjs.com/package/@agentclientprotocol/claude-agent-acp
  - Model Context Protocol (MCP): https://modelcontextprotocol.io/specification
