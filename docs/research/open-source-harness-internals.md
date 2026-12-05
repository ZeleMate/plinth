# Open-Source Coding Harness Internals: Codex, OpenCode, T3 Code, Pi, and Hermes Agent

> **Imported Research Baseline**: prior ticket #14 (`wayfinder:research`)  
> **Scope**: Primary-source architectural analysis of five open-source agent harnesses to inform the design of our **Orchestrator**, **Subscription Harness Adapters**, **Built-in Harness**, and **Runners**.  
> **Vocabulary**: All design analysis uses canonical terms from [GLOSSARY.md](../../GLOSSARY.md). When referencing upstream source symbols (e.g., T3 Code's `ProviderAdapter`), upstream names appear in backticks and are mapped explicitly to our domain vocabulary.

---

## Executive Summary

Across the five open-source harnesses examined, a clear structural split emerges between **inner-loop coding runtimes** (Codex, OpenCode, Pi, Hermes Agent) and **outer-loop control planes** (T3 Code):

1. **Prompt-cache stability dictates loop architecture.** Both OpenAI Codex and Nous Research's Hermes Agent treat exact-prefix caching as a first-class invariant: static instructions, tool schemas, and frozen memory/environment snapshots sit at the front of the prompt, while mutating context appends strictly at the tail. Mid-run tool-list or memory mutations silently destroy prefix cache hit rates.
2. **Edit primitives are model-family-sensitive, not universal.** Codex pairs a freeform Lark grammar (`apply_patch.lark`) with constrained decoding for OpenAI models; OpenCode maintains *both* a multi-strategy fuzzy string replacer (`edit.ts`) and `apply_patch.ts`; Pi insists on a strict exact-match `edit` tool; Hermes uses a multi-mode `patch` parser. Our **Built-in Harness** should decouple edit syntax per model family rather than hardcoding one format.
3. **Outer-loop durability belongs in an event-sourced store + Git refs, not transcript blobs.** T3 Code demonstrates a clean separation: an append-only SQLite event store + outbox worker owns **Run State**, while workspace snapshots live as hidden Git trees (`refs/t3/`) rather than database blobs.
4. **Tool surface minimalism vs. capability breadth is an explicit Phase-level knob.** Pi proves a 4-tool core (`read`, `write`, `edit`, `bash`) with hard truncation budgets (~2,000 lines / 50 KB) and a ~300-word system prompt handles frontier coding remarkably well—whereas OpenCode's native LSP diagnostics loop and Hermes's `execute_code` IPC batching and pluggable container/cloud **Runners** solve real failure modes (silent type regressions, intermediate-output context bloat, host blast radius).
5. **Security cannot be left to "YOLO by default" or fragile nested OS sandboxes.** Pi omits built-in sandboxing/permissions; Codex's host-level Seatbelt (`sandbox-exec`) breaks when nested inside another sandbox (`exit status: 71`); OpenCode's last-match-wins permission rules and Hermes's pluggable container/serverless **Runners** (`docker`, `modal`, `daytona`, `ssh`) offer complementary layers for our **Orchestrator** + **Runner** boundary.

---

## 1. OpenAI Codex (`openai/codex`)

**Primary Sources**:
- Repository: [`openai/codex`](https://github.com/openai/codex) (Rust workspace under `codex-rs/`)
- Engineering deep-dives: OpenAI, [*Unrolling the Codex agent loop*](https://openai.com/index/unrolling-the-codex-agent-loop/) and [*Unlocking the Codex harness: how we built the App Server*](https://openai.com/index/unlocking-the-codex-harness/)

### 1.1 Rust Core Architecture (`codex-rs`)
Codex's core runtime is implemented as a modular Rust workspace under `codex-rs/`, decoupling the inner loop from frontends (`codex-rs/core`, `codex-rs/apply-patch`, `codex-rs/execpolicy`, `codex-rs/linux-sandbox`, `codex-rs/windows-sandbox-rs`, `codex-rs/sandboxing`, `codex-rs/utils/output-truncation`, and `codex-rs/app-server`). Rather than embedding agent state directly in a TUI or IDE extension, OpenAI exposed the runtime through **`codex app-server`**—a bidirectional "JSON-RPC lite" protocol framed as JSON Lines over `stdio` (or tunneled sockets). It standardizes three outer-facing primitives: **Items** (atomic inputs/outputs/tool calls), **Turns** (one unit of agent work), and **Threads** (durable multi-turn sessions), allowing CLI, desktop, web, and IDE clients to share one harness implementation.

### 1.2 Inner Agent Loop & Stateless Responses API
As documented in *Unrolling the Codex agent loop*, the core cycle (`user input → prompt assembly → model inference → tool execution → observation append → repeat`) intentionally runs **statelessly** against OpenAI's `/responses` endpoint rather than relying on server-side thread pointers (`previous_response_id`).
- **Zero Data Retention (ZDR) & Portability**: Every turn sends the full conversation prefix; encrypted reasoning items are round-tripped back to the server so reasoning continuity works without server-side session storage.
- **Exact-Prefix Prompt Caching**: Prompt assembly follows a strict ordering (`system → developer / AGENTS.md → static tool/sandbox declarations → conversation history & observations`). Because prompt caching requires exact token-prefix equality, Codex avoids mutating tool definitions or prepending dynamic metadata mid-turn.

### 1.3 `apply_patch` vs. Edit Tools
Instead of JSON-encoded `old_string`/`new_string` parameters (which are prone to JSON escaping bugs on multi-line code), Codex uses a dedicated freeform patch tool implemented in `codex-rs/apply-patch` and wired in `codex-rs/core/src/apply_patch.rs`.
- **Formal Grammar & Constrained Decoding**: The patch syntax (`*** Begin Patch ***`, `Add File`, `Update File`, `Delete File`) is specified as a formal Lark grammar (`codex-rs/core/assets/tools/apply_patch.lark`). OpenAI's API enforces this grammar via constrained decoding during sampling, making syntactically invalid patches structurally impossible to emit.
- **Atomic Multi-File Streaming**: A single `apply_patch` invocation can create, update, and delete multiple files in one tool turn, parsed incrementally via `StreamingPatchParser`.
- **Trade-off**: `apply_patch` shines for models post-trained on its exact V4A grammar (OpenAI GPT-5/Codex families) with constrained decoding support, but non-OpenAI models frequently misfire on custom patch markers unless backed by fallback matching or standard string-replace tools.

### 1.4 Shell Execution & Output Truncation
- **PTY-Backed Execution (`unified_exec`)**: Command execution runs through `codex-rs/core/src/tools/handlers/unified_exec.rs`, managing interactive PTY sessions, process lifecycles, and streaming output.
- **Middle-Preserving Truncation**: To stop giant test logs or file dumps from blowing up context, `codex-rs/utils/output-truncation` and `codex-rs/utils/string/src/truncate.rs` enforce explicit length policies (e.g., `TruncationPolicy::Bytes(10_000)` / token budgets) via `truncate_middle` / `truncate_middle_chars`. Preserving *both* the head (command context/initial failure) and tail (final stack trace/exit summary) with an explicit truncation notice header (`original token count`) outperforms naive head-only clipping for build/test output.

### 1.5 Context Compaction
Long-running sessions are managed by `codex-rs/core/src/context_manager/history.rs`. When estimated token weight (accounting for reasoning items via headers such as `x-reasoning-included`, tool results, and turns) crosses `auto_compact_limit`, Codex invokes compaction (including OpenAI's `/responses/compact` endpoint) to replace older history with a condensed representation. Known failure modes tracked in upstream issues include goal drift or cyclic retries when repeated compactions drop subtle constraints from earlier turns.

### 1.6 Approvals & OS-Level Sandboxing
Codex adopts a defense-in-depth host sandboxing architecture rather than requiring containers by default:
- **Policy Evaluation (`codex-rs/execpolicy`)**: Command-matching rules and prefix policies (`ExecApprovalRequirement`, `PatchPolicyMatcher`) determine whether an action auto-runs, requires human confirmation, or escalates outside the sandbox.
- **OS Primitives**:
  - **macOS**: Spawns child processes under `sandbox-exec` with dynamically generated Seatbelt profiles (`read-only`, `workspace-write`).
  - **Linux**: Uses `bubblewrap` (`bwrap`) namespaces + `seccomp` filters (`codex-rs/linux-sandbox`).
  - **Windows**: Uses restricted tokens and workspace write-root ACL policies (`codex-rs/windows-sandbox-rs`).
- **Key Operational Weakness**: Because macOS prohibits nesting Seatbelt profiles, running Codex inside an already-sandboxed outer **Runner** or CI container frequently fails immediately with `exit status: 71` (`sandbox_apply: Operation not permitted`) unless outer/inner sandboxing responsibilities are explicitly coordinated.

---

## 2. OpenCode (`anomalyco/opencode`, formerly `sst/opencode`)

**Primary Sources**:
- Repository: [`anomalyco/opencode`](https://github.com/anomalyco/opencode) (TypeScript/Bun monorepo, `packages/opencode/`, `packages/tui/`)
- Official Documentation: [`opencode.ai/docs`](https://opencode.ai/docs) (Permissions, Tools, Server, LSP, Agents, Compaction, Plugins)
- Model Metadata Registry: [`models.dev`](https://models.dev)

### 2.1 Client/Server Architecture
OpenCode cleanly decouples its execution daemon from every UI surface:
- **HTTP + OpenAPI + SSE Core**: `opencode serve` runs a TypeScript/Bun backend built on **Hono** with typed **OpenAPI** routes and a **Server-Sent Events (SSE)** event bus streaming token deltas, tool states, diagnostics, and permission prompts.
- **Multi-Surface Clients**: The interactive terminal client (`packages/tui`, built with `@opentui/core` and `@opentui/solid` after moving from an earlier Go/Bubble Tea TUI), web UI (`opencode web`), Tauri desktop app, IDE extensions, and generated TypeScript SDK all connect to the same server (locally or remotely via `opencode attach [url]`). Non-interactive scripting runs via `opencode run`.

### 2.2 Provider & Model Abstraction
OpenCode avoids bespoke per-vendor HTTP glue by pairing the **Vercel AI SDK** (`ai-sdk`) for multi-provider streaming/tool-calling with **[`models.dev`](https://models.dev)**—an open-source catalog of context windows, pricing, tool/reasoning capabilities, and provider endpoints. This lets OpenCode support dozens of direct APIs, OpenRouter, and local models with consistent capability metadata and cost accounting.

### 2.3 Tool Loop, Cascading Fuzzy Edit, and LSP Integration
- **Hybrid Edit Primitives**: OpenCode ships *both* `packages/opencode/src/tool/edit.ts` and `packages/opencode/src/tool/apply_patch.ts`. Crucially, `edit.ts` implements a **cascading fuzzy replacer chain** (`SimpleReplacer → LineTrimmedReplacer → WhitespaceNormalizedReplacer → BlockAnchorReplacer`, plus Unicode NFC/NFD and CRLF/LF handling) so minor indentation or whitespace mismatches from diverse models do not waste retry turns. Meanwhile, `apply_patch.ts` serves models specifically tuned for patch syntax.
- **First-Class LSP Diagnostics Feedback Loop**: OpenCode auto-discovers and launches project language servers (TypeScript, Roslyn, Kotlin, etc.) over stdio/IPC. Immediately after a file mutation tool writes changes, OpenCode pushes `textDocument/didChange`, collects pull diagnostics (compiler/type errors and warnings), and injects those diagnostics directly into the tool result returned to the LLM. This closes the syntax/type feedback loop inside the edit turn without burning a separate shell-build turn.

### 2.4 Permission System & Built-in Modes
Configured in `opencode.json` / `opencode.jsonc`, permissions are evaluated as an ordered rule list of `(action, resource, effect)` where `effect ∈ {allow, deny, ask}` and **last matching rule wins** (defaulting to `ask`). Wildcards scope both built-in tools (`"shell": "git push *" → deny`, `"read": "*.env" → deny`) and MCP tools (`"mymcp_*" → ask`). Runtime user decisions persist to SQLite. Two built-in agent profiles ship by default:
- **`build`**: Full read/write/shell workflow.
- **`plan`**: Read-only exploration mode denying file edits and gating shell execution.

### 2.5 Session Storage & Two-Stage Context Compaction
- **SQLite Persistence (`opencode.db`)**: OpenCode migrated from flat JSON files to a local SQLite database (`~/.local/share/opencode/opencode.db`) storing sessions, messages, project metadata, and persisted permissions. Concurrent access across multiple processes or container mounts has been a recurring source of SQLite lock edge cases in upstream issues.
- **Two-Stage Pruning + Compaction (`packages/opencode/src/session/compaction.ts`)**:
  1. **Tool-Output Pruning (`SessionCompaction.prune()`)**: Replaces stale tool outputs older than a protected recency window (`PRUNE_PROTECT`, hardcoded at `40_000` tokens in upstream code, alongside `PRUNE_MINIMUM`) with `[Old tool result content cleared]`, reclaiming space cheaply without an LLM summarization call.
  2. **LLM Compaction**: When context still approaches the window ceiling (or on `/compact`), OpenCode summarizes earlier turns into a compacted checkpoint and fires a `session.compacted` plugin hook.
- **Trade-off**: Hardcoded absolute thresholds (`PRUNE_PROTECT = 40_000`) scale poorly across models spanning 32k to 1M+ context windows—a documented pain point in `anomalyco/opencode` issues (#16285, #21208). Proportional or model-metadata-aware thresholds (using `models.dev` context limits) are strictly better.

### 2.6 Extensibility
OpenCode supports four extension vectors: TypeScript/Bun lifecycle plugins (hooking `session.compacted`, auth, secret-redaction filters, sandbox runners), local custom tools under `.opencode/tools/`, native MCP servers, and reusable Markdown agent skills + custom agent definitions (`opencode agent create`).

---

## 3. T3 Code (`pingdotgg/t3code`)

**Primary Sources**:
- Repository: [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code)
- Internal architecture runbooks: [`docs/README.md`](https://github.com/pingdotgg/t3code/blob/main/docs/README.md) and [`AGENTS.md`](https://github.com/pingdotgg/t3code/blob/main/AGENTS.md)
- Core server modules: `apps/server/src/orchestration-v2/` (`Orchestrator.ts`, `EventSink.ts`, `EffectWorker.ts`), `apps/server/src/provider/` (`ProviderAdapter.ts`, `ClaudeAdapter.ts` / `ClaudeAdapterV2.ts`, `CodexAdapter.ts`)

### 3.1 Inner vs. Outer Harness Boundary
T3 Code is the sharpest architectural reference for our **Orchestrator** / **Subscription Harness Adapter** boundary because it **deliberately does NOT build an inner LLM loop**. Instead, T3 Code operates strictly as a local-first **BYOS outer-loop control plane**:
- It relies on the user's already-authenticated host CLIs/SDKs (`codex login` via Codex App Server, `claude auth login` via Anthropic's Claude Agent SDK, etc.)—zero token proxying or unofficial auth scraping.
- The inner harness owns prompt assembly, tool execution, and compaction; T3 Code's server (`apps/server`) owns durable state, multi-surface client sync (Electron desktop, web, mobile via WebSockets / Tailscale / tunnels), approval routing, worktree management, diff inspection, and Git-backed checkpoints.

### 3.2 Event-Sourced SQLite Architecture (Effect TS)
Built in TypeScript on **Effect TS** and Node's built-in `node:sqlite` (`statev2.sqlite`), `apps/server` enforces strict separation between *domain intent* and *side effects*:
1. **Command Dispatch (`orchestration.dispatchCommand`)**: Clients never invoke an underlying coding CLI directly. Every user action (`thread.turn.start`, `thread.turn.interrupt`, approval response, checkpoint revert) enters `Orchestrator.ts` as a typed command.
2. **Pure Decision → Atomic Transaction (`EventSink.ts`)**: The orchestrator evaluates the command against current state and emits normalized domain events (`orchestration_events`). `EventSink.ts` commits four things in **one ACID SQLite transaction**:
   - Append-only domain events,
   - Idempotent command receipts (preventing duplicate execution on client retries),
   - Materialized read-model projections (so UI views never drift ahead of the log),
   - Outbox jobs describing required side effects.
3. **Outbox Workers (`EffectWorker.ts`)**: Specialized reactors (`ProviderCommandReactor`, `ProviderRuntimeIngestion`, `CheckpointReactor`) drain the outbox *after* durable commit, talk to external CLIs or Git, and feed results back as new events. A server crash mid-turn never corrupts state or loses in-flight approvals.

### 3.3 Thread, Turn, and Git-Native Checkpoint Abstractions
- **Threads & Turns**: A Thread tracks a durable task timeline synchronized across connected surfaces; a Turn encapsulates one prompt → agent execution → diff/output cycle.
- **Hidden Git Tree Checkpoints (`refs/t3/`)**: Rather than serializing file snapshots or full working-tree blobs into SQLite after every turn, `CheckpointReactor` writes workspace snapshots as **Git tree objects under hidden refs (`refs/t3/`)**.
  - Keeps the user's active Git branch and reflog completely clean.
  - Eliminates SQLite database bloat.
  - Makes per-turn diffing and instant rollbacks native, fast Git object operations.

### 3.4 Adapter Lifecycle Design (`ProviderAdapter`)
All upstream coding CLIs plug into `apps/server/src/provider/` via a common `ProviderAdapter` contract managed by `ProviderAdapterRegistry`, `ProviderInstanceRegistry`, and `ProviderService`:
- Concrete adapters (`CodexAdapter.ts`, `ClaudeAdapter.ts` / `ClaudeAdapterV2.ts`) translate bidirectionally:
  - **Inbound**: Normalize vendor-specific stdout/JSON-RPC/SDK events (reasoning traces, tool calls, plans, approval prompts) into canonical T3 Code domain events.
  - **Outbound**: Translate canonical commands (start/interrupt turn, allow/deny permission prompt) back into the upstream protocol.
- **Sharp Weaknesses & Scaling Risks**:
  - **Serialized SQLite write contention**: Heavy streaming or subagent bursts generate high event volume through a single serialized SQLite writer, requiring projection caching, event batching, and log compaction.
  - **Adapter maintenance drag**: Upstream CLI protocols evolve rapidly (evidenced by `ClaudeAdapterV2` / `CodexAdapterV2` iterations); any leak of vendor-specific event semantics into the core orchestrator creates brittle coupling.
  - **No Built-in Harness**: Because T3 Code delegates the entire inner loop, it cannot enforce per-**Phase** tool scoping, token/cost caps, or custom compaction policies on direct model APIs without an inner runtime.

---

## 4. Pi (`badlogic/pi-mono` / `@earendil-works/pi-coding-agent`)

**Primary Sources**:
- Repository: [`badlogic/pi-mono`](https://github.com/badlogic/pi-mono) (packages: `packages/ai`, `packages/agent` / `pi-agent-core`, `packages/tui` / `pi-tui`, `packages/coding-agent`, originally published as `@mariozechner/pi-coding-agent` and transitioned/mirrored under `@earendil-works/pi-coding-agent` / [`pi.dev`](https://pi.dev))
- Author engineering write-up: Mario Zechner, [*What I learned building an opinionated and minimal coding agent*](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/) (Nov 30, 2025)
- Protocol & internals docs: `packages/coding-agent/docs/rpc.md`, `packages/coding-agent/src/core/tools/truncate.ts`, `packages/coding-agent/src/core/extensions/`

### 4.1 Layered Monorepo & Minimalist 4-Tool Philosophy
Pi is structured as four clean TypeScript packages:
- `packages/ai`: Unified multi-provider streaming, tool-calling, model registry, and cost tracking across Anthropic, OpenAI, Google, OpenRouter, local models, and subscriptions (supporting mid-session model switching).
- `packages/agent` (`pi-agent-core`): Minimal stateful inner agent loop and event stream.
- `packages/tui` (`pi-tui`): Differential-rendering terminal UI.
- `packages/coding-agent`: The coding harness, CLI, session tree manager, extension loader, RPC mode, and SDK (`createAgentSession()`).

Mario Zechner's core thesis is **"primitives, not features"**:
- **Four Core Tools**: Out of the box, Pi gives the model only **`read`**, **`write`**, **`edit`** (exact string match), and **`bash`** (with optional read-only helpers `grep`/`find`/`ls` available via tool flags). Frontier models are already heavily RL-trained on Unix utilities (`rg`, `find`, `git`, `sed`), so shipping 20+ specialized search/wrapper tools wastes context tokens and duplicates `bash`.
- **Ultra-Lean System Prompt**: ~300 words, fully user-owned (`system.md`), with zero hidden behind-the-scenes context injections.
- **Deterministic Tool Truncation (`truncate.ts`)**: `truncateHead` / `truncateTail` enforce hard caps of **2,000 lines or 50 KB** per tool output chunk before injecting results into LLM context.

### 4.2 Why Pi Deliberately Omits Core Features
In his Nov 2025 essay, Zechner explains four deliberate omissions from `pi-coding-agent` core:
1. **No built-in MCP**: Loading external MCP server tool definitions upfront dumps thousands of idle schema tokens into every turn's system prompt, violating progressive disclosure. CLI tools invoked via `bash` (or user-installed extensions) incur zero idle token tax.
2. **No built-in subagents**: Recursive agent loops hide context, obscure token spend, and complicate debugging. Pi favors a transparent single loop; users who want parallel workers can spawn them explicitly via `bash`/`tmux` or an extension.
3. **No built-in plan mode or todo tool**: Rigid harness-enforced modes fight frontier models' natural planning abilities and add prompt bloat; teams wanting a planning workflow can compose it as a thin extension.
4. **No default permission prompts ("YOLO by default")**: Zechner argues interactive per-command approval dialogs become "safety theater" (users reflexively click approve). Safety boundaries—if desired—belong either in an OS/container sandbox or explicit opt-in extensions (`permission-gate.ts`, `protected-paths.ts`).

### 4.3 Tree-Structured JSONL Sessions & Branch Summaries
Pi's most original state primitive is its **append-only JSONL session tree**:
- Every persisted entry (message, tool call/result, model switch, custom extension state) carries an `id` and a `parentId`.
- Active LLM context is reconstructed by walking `currentLeaf → root`.
- Using `/tree` or `/fork`, a developer can rewind past a dead-end exploration or side quest and branch cleanly without poisoning the active context window.
- When branching away from an abandoned subtree, Pi can write a **`branch_summary`** entry (`fromId`, LLM-generated summary) onto the new branch—retaining lessons learned from the failed attempt without dragging raw failed tool logs forward. Standard compaction likewise lives transparently in `AgentSession` and can be overridden via extension hooks.

### 4.4 Extension Model, SDK, and `--mode rpc`
- **Hot-Reloading TypeScript Extensions**: Extensions (`packages/coding-agent/src/core/extensions/`) hook lifecycle events, register slash commands/tools, customize TUI rendering (`ctx.ui.select()`), override compaction, or enforce guardrails (`permission-gate.ts`, `protected-paths.ts`). Bundles install directly from local paths, git repos, or npm (`pi install git:github.com/...`).
- **Programmatic Embedding (`createAgentSession`) & `--mode rpc`**: External orchestrators can either embed Pi directly in TypeScript via `createAgentSession()` or drive it language-agnostically via **`pi --mode rpc`** (JSONL commands and streaming events over `stdin`/`stdout`, covering prompts, queues, model/thinking-level switches, bash execution, compaction, and tree navigation).

### 4.5 Sharp Weaknesses for Our Architecture
Pi's defaults explicitly conflict with our standing security constraints (`AGENTS.md`): no built-in OS sandbox, no default least-privilege tool scoping or secret redaction, no built-in LSP diagnostics, and no built-in outer **Workflow**/**Gate** orchestration. However, its **core inner-loop minimalism** (4 tools, ~300-word prompt, hard output caps, tree-structured session replay, clean RPC/SDK surface) is the gold-standard blueprint for our **Built-in Harness** once wrapped in our **Orchestrator**'s deterministic policies and **Runner** isolation.

---

## 5. Hermes Agent (Nous Research, `NousResearch/hermes-agent`)

**Primary Sources**:
- Repository: [`NousResearch/hermes-agent`](https://github.com/NousResearch/hermes-agent) (Python runtime: `run_agent.py`, `agent/conversation_loop.py`, `agent/turn_*.py`, `agent/context_engine.py`, `agent/context_compressor.py`, `tools/registry.py`, `tools/patch_parser.py`, `tools/approval.py`, `tools/skills_guard.py`, `environments/`, `gateway/`, `acp_adapter/`)
- Official Documentation: [`hermes-agent.nousresearch.com/docs`](https://hermes-agent.nousresearch.com/docs) (and machine-readable index [`llms.txt`](https://hermes-agent.nousresearch.com/docs/llms.txt))
- Procedural skills standard: [`agentskills.io`](https://agentskills.io)

### 5.1 Architecture & Tool Loop
Unlike pure terminal coding CLIs, Hermes Agent is a **Python-based, always-on autonomous agent harness** designed to operate across both CLI/IDE (via `acp_adapter/` implementing Agent Client Protocol for VS Code, Zed, JetBrains) and 20+ messaging platforms simultaneously (`gateway/`: Telegram, Discord, Slack, WhatsApp, Signal, etc.):
- **Modular Turn Pipeline**: `run_agent.py` acts as a thin facade over `agent/conversation_loop.py` and discrete `agent/turn_*.py` phases (iteration prep, API execution, error recovery, overflow handling), resolving 18+ model backends (Nous Portal, OpenRouter, Anthropic, OpenAI, etc.).
- **Tiered Prompt Assembly & Cache Stability**: `prompt_builder.py` / `system_prompt.py` builds prompts in three ordered zones—**Stable** (identity, tool guides, core skill index) → **Context** (project files) → **Volatile** (memory snapshots, user profile, timestamps)—paired with explicit Anthropic cache breakpoints in `prompt_caching.py`.
- **Self-Registering Tool Registry (`tools/registry.py`)**: Ships 70–80 tools across ~28 toolsets (file ops, `patch` via `tools/patch_parser.py` supporting unified/V4A diffs and targeted replacements, web search, vision, cron, `delegate_task` subagents, MCP `mcp__<server>__<tool>`).
- **Programmatic Tool Batching (`execute_code`)**: A standout primitive—`execute_code` lets the model write a short Python script running in a child process that invokes Hermes tools over Unix domain sockets, looping/filtering locally and returning only the final distilled result to the LLM context window. This eliminates multi-turn round trips and intermediate context bloat for bulk file or API inspection.

### 5.2 Persistent Memory & Autonomous Procedural Skills
Hermes is distinguished by a **closed-loop cross-session learning architecture** without weight retraining:
- **Bounded, Cache-Friendly Curated Memory (`~/.hermes/memories/`)**:
  - `MEMORY.md` (operational/environment notes, hard-capped at ~2,200 chars / ~800 tokens).
  - `USER.md` (user profile/preferences, hard-capped at ~1,375 chars / ~500 tokens, optionally paired with Honcho dialectic modeling).
  - **Frozen Session-Start Snapshots**: Both files are injected as a **frozen snapshot** at session initialization so mid-session `memory` tool edits write to disk without invalidating the active session's prompt prefix cache.
- **Cross-Session Recall (`~/.hermes/state.db`)**: Full session transcripts live in SQLite with **FTS5 full-text indexing**, queried on demand via `session_search` + LLM summarization.
- **Self-Authoring Procedural Skills (`SKILL.md` / `agentskills.io`)**: After solving non-trivial multi-step tasks, Hermes can autonomously author or patch reusable Markdown skills under `~/.hermes/skills/` using `skill_manage` (preferring token-efficient patches over full rewrites). Skills load via **progressive disclosure** (only lightweight metadata sits in the prompt; full `SKILL.md` bodies load on demand), guarded by `tools/skills_guard.py`, usage ledgers, and a background Curator service.

### 5.3 Pluggable Terminal & Sandbox Backends (`environments/`)
Hermes provides the richest pluggable **Runner** abstraction of all five harnesses (`hermes config set terminal.backend <backend>`):
- **`local`**: Direct host execution (default; gated by `tools/approval.py` dangerous-command pattern checks).
- **`docker`**: Persistent or ephemeral container sandboxes with CPU/memory/disk caps and optional air-gapping (`docker_network: false`).
- **`ssh`**: Remote host/VPS execution.
- **`modal` & `daytona`**: Serverless cloud sandboxes that hibernate when idle and wake on demand.
- **`vercel_sandbox`** and plugin backends like **`singularity`** (Apptainer) for HPC/high-security isolation.
Even browser/computer-use drivers execute inside the selected backend rather than touching the user's host desktop.

### 5.4 Context Compression & RL Trajectory Lineage
- **Two Compression Modes (`agent/context_engine.py`, `agent/context_compressor.py`)**:
  - **Threshold Compression**: Summarizes middle turns via an auxiliary LLM call when approaching window limits (or via `/compress`).
  - **Micro-Compaction (`compression.micro_compact: true`)**: Continuously folds the single oldest un-absorbed exchange into a running summary after each turn, smoothing latency and avoiding sudden mid-task summarization stalls.
- **Atropos RL Trajectory Heritage**: Hermes natively logs, compresses, and exports multi-turn tool-calling trajectories (e.g., ShareGPT format) for Nous Research's **Atropos** asynchronous RL environment framework.

### 5.5 What Makes Hermes Distinctive — and Its Sharp Trade-Offs
Compared to pure coding CLIs (Codex, OpenCode, Pi), Hermes is built for **long-horizon, multi-channel autonomy and procedural self-improvement**. The flip side is surface area: 70–80 tools, autonomous memory/skill mutation, and persistent background gateways widen the prompt-injection and state-drift attack surface compared to bounded, deterministic coding **Phases**. For deterministic software engineering **Workflows**, autonomous memory mutation should be opt-in and **Gate**-reviewed rather than silently persisted.

---

## 6. Side-by-Side Internal Architecture Matrix

| Dimension | OpenAI Codex (`openai/codex`) | OpenCode (`anomalyco/opencode`) | T3 Code (`pingdotgg/t3code`) | Pi (`badlogic/pi-mono`) | Hermes Agent (`NousResearch/hermes-agent`) |
|---|---|---|---|---|---|
| **Primary Role** | Inner coding harness + `app-server` | Inner coding harness + client/server daemon | **Outer-loop control plane only** (BYOS orchestrator) | Minimalist inner coding harness & embeddable SDK | Always-on autonomous/coding agent + multi-channel gateway |
| **Language / Runtime** | Rust (`codex-rs` workspace) | TypeScript / Bun (Hono server + `@opentui/solid` TUI) | TypeScript / Node (`Effect TS` + `node:sqlite`) | TypeScript / Node (`pi-ai`, `pi-agent-core`, `pi-tui`) | Python (`run_agent.py`, `agent/`, `tools/`, `environments/`) |
| **Toolset Philosophy** | Curated core (`apply_patch`, `unified_exec`, file/search) + MCP | Rich built-in (`read`, `write`, `edit`, `apply_patch`, `bash`, LSP) + MCP + custom tools | **Delegates tool loop** entirely to wrapped CLIs (`Codex`, `Claude Code`) | **Radical minimalism**: 4 core tools (`read`, `write`, `edit`, `bash`), ~300-word prompt | **Maximalist modular**: 70–80 tools across ~28 toolsets + `execute_code` IPC + MCP |
| **Edit Primitive** | Freeform `apply_patch` enforced via Lark grammar (`apply_patch.lark`) + constrained decoding | Dual: cascading fuzzy replacer (`edit.ts`) + `apply_patch.ts` | Delegated to inner harness | Strict exact-match `edit` + `write` | `patch` (`tools/patch_parser.py`: unified/V4A + targeted replace) |
| **Session & State Model** | Stateless `/responses` API calls; Threads/Turns/Items via `app-server` | Local SQLite (`opencode.db`) + SSE event bus | **Event-sourced SQLite** (`statev2.sqlite` + atomic outbox) + **hidden Git refs (`refs/t3/`)** | **Tree-structured append-only JSONL** (`id`/`parentId` DAG + `branch_summary`) | SQLite (`state.db` + FTS5 `session_search`) + frozen `MEMORY.md`/`USER.md` snapshots |
| **Context Management** | Exact-prefix caching + `truncate_middle` (~10 KB) + `/responses/compact` | `SessionCompaction.prune()` (`PRUNE_PROTECT=40k`) + LLM compaction + plugin hook | Delegated to inner harness; server compacts event projections | `truncateHead`/`truncateTail` (2,000 lines / 50 KB) + `/tree` branching + pluggable compaction | Tiered prompt + cache breakpoints + threshold compression or `micro_compact` + `execute_code` |
| **Security & Sandboxing** | Host OS sandboxes (`sandbox-exec` Seatbelt, Linux `bwrap`/`seccomp`, Win restricted token) + `execpolicy` | Ordered `allow`/`deny`/`ask` permission rules (last-match-wins) + `plan`/`build` modes | Delegates tool execution; routes approval round-trips cleanly across UIs | **None by default ("YOLO")**; opt-in via TS extensions (`permission-gate.ts`) | Pluggable **Runners** (`local`, `docker`, `ssh`, `modal`, `daytona`, `vercel_sandbox`, `singularity`) + `tools/approval.py` |
| **Extension / Control Interface** | `codex app-server` (bidirectional JSON-RPC lite over stdio), MCP, `AGENTS.md` | Hono OpenAPI/SSE server, TS SDK, TS/Bun plugins, `.opencode/tools/`, MCP, skills | `ProviderAdapter` interface + WebSocket RPC (`orchestration.dispatchCommand`) | Hot-reloading TS extensions, npm/git packages, `createAgentSession()` SDK, `--mode rpc` JSONL | Self-registering Python tools, `SKILL.md` (`agentskills.io`), MCP, `acp_adapter/` (IDE ACP), plugin backends |
| **Signature Strength** | Constrained-grammar multi-file patches, OS-level sandboxing, cache-disciplined Rust core | Native LSP diagnostics feedback loop + model-agnostic fuzzy edit + clean client/server | Crash-resilient ACID event/outbox spine + zero-bloat Git tree checkpoints (`refs/t3/`) | Unmatched context clarity, branching JSONL session trees, zero-bloat embeddable core | Pluggable cloud/container sandboxes, `execute_code` context savings, cache-safe frozen memory & procedural skills |
| **Sharp Weakness** | macOS Seatbelt breaks under nested sandboxes (`exit 71`); `apply_patch` grammar coupled to OpenAI models | Hardcoded `PRUNE_PROTECT=40k` scales poorly to 1M contexts; SQLite multi-process lock friction; no native OS sandbox | No Built-in Harness (no direct-API inner loop); single SQLite writer contention; upstream CLI adapter drift | No built-in sandbox, permission gate, LSP, or multi-agent orchestration (conflicts with strict security defaults) | Large tool/prompt surface; autonomous memory/skill edits risk drift & prompt-injection persistence |

---

## 7. Actionable Architectural Recommendations

Mapping these findings onto our canonical architecture in [GLOSSARY.md](../../GLOSSARY.md) and standing constraints in [AGENTS.md](../../AGENTS.md):

### 7.1 For the **Orchestrator** (Outer-Loop Control Plane)
1. **Adopt T3 Code's Event-Sourced SQLite + Atomic Outbox Pattern for Run State**: Persist **Run State** (active **Phase**, phase statuses, command receipts, budget counters, **Gate** decisions, and **Subscription Harness Adapter** session IDs) as an append-only event log + transactional projections + outbox jobs in SQLite (WAL mode). Batch high-frequency streaming deltas in memory or a separate append log so token streaming never starves the SQLite writer.
2. **Adopt Hidden Git Tree Checkpoints (`refs/aoh/...`) per Phase/Turn**: Store workspace checkpoints before and after every **Phase** (or mutating turn) as hidden Git trees rather than database blobs. This powers deterministic **Gate** diffs, clean rollback on backward **Workflow** transitions, and reproducible **Artifact** provenance with zero impact on the user's working branch.
3. **Treat `Orchestrator ↔ Executor` as a Typed Bidirectional Protocol (Codex App Server / Pi RPC / T3 `ProviderAdapter` Synthesis)**: Define a single internal **Executor** contract emitting normalized events (phase output, tool request, approval prompt, token/cost telemetry, **Artifact** write, terminal state) and accepting canonical control signals (start, interrupt, approve/deny, inject **Gate** feedback). Both **Subscription Harness Adapters** (wrapping Codex `app-server`, Claude Agent SDK, etc.) and our **Built-in Harness** must implement this exact contract.
4. **Enforce Budget, Security, and Privacy Policies Deterministically Outside the LLM**: Combine OpenCode's ordered `(action, resource, effect)` last-match-wins permission rules with hard token/cost/wall-clock caps evaluated in the **Orchestrator** before every tool dispatch and API turn—never trusting prompt instructions alone.

### 7.2 For the **Built-in Harness** (Direct Model API Inner Loop)
1. **Start from Pi's Minimal Core, Not a 70-Tool Kitchen Sink**: Default each **Phase** to a lean, user-inspectable system prompt and a minimal core toolset (`read`, `write`, `edit`, `bash`), expanding per-**Phase** strictly via declarative **Workflow** tool allowlists (e.g., read-only research **Phases** omit `write`/`edit` and restrict `bash`). Keep MCP tools opt-in and progressively disclosed per **Phase** so idle schemas never tax prompt caches.
2. **Make Edit Primitives Model-Family-Aware**: Ship OpenCode's **cascading fuzzy string replacer** (`Simple → LineTrimmed → WhitespaceNormalized → BlockAnchor`) as the universal default for Anthropic, Gemini, OpenRouter, and local models, while optionally exposing Codex-style `apply_patch` for OpenAI models tuned on V4A patch grammars.
3. **Engineer for Prompt-Cache Stability First**: Follow Codex and Hermes's strict prefix layout (`static system prompt → static Phase tool schemas → frozen Phase Artifacts & environment snapshot → append-only turn history`). Never mutate tool lists, inject ticking timestamps, or edit loaded **Artifacts** mid-**Phase** in place.
4. **Combine Codex Middle-Truncation with Proportional Two-Stage Compaction**:
   - Enforce hard per-tool output budgets (e.g., 2,000 lines / ~10–50 KB configurable per **Phase**) using **middle-preserving truncation** (`head + truncation notice + tail`) for shell outputs and head/offset pagination for file reads.
   - Implement two-stage context control: (a) prune stale tool results using a **proportional** recency threshold (e.g., percentage of the model's context window from a `models.dev`-style registry, avoiding OpenCode's hardcoded 40k bug), followed by (b) explicit compaction only when needed—preferring fresh **Phase** handoffs via explicit **Artifacts** over multi-round lossy compaction.
5. **Borrow Three High-Leverage Primitives Selectively**:
   - **From OpenCode**: Optional **LSP diagnostics hook** injected directly into `edit`/`write` tool responses during implementation **Phases** to catch type/syntax errors in zero extra turns.
   - **From Pi**: **Tree-structured JSONL transcript logs** (`id`/`parentId`) inside each **Phase** so failed attempts or **Gate** rejections can branch cleanly with a `branch_summary` instead of polluting retries.
   - **From Hermes**: Evaluate a bounded, opt-in **`execute_code`-style batch helper** (running strictly inside the active **Runner**) for exploration **Phases** that must scan dozens of files without flooding context.

### 7.3 For **Runners** (Pluggable Execution Sandboxes)
1. **Adopt Hermes's Pluggable Backend Interface (`local`, `git-worktree`, `docker`, `ssh`/remote VM)**: Isolate **Built-in Harness** and **Subscription Harness Adapter** execution at the **Runner** boundary with configurable CPU/memory/network controls (defaulting to least-privilege network-off containers for untrusted/autonomous **Phases**).
2. **Explicitly Coordinate Outer vs. Inner Sandboxing**: Because Codex's macOS Seatbelt (`sandbox-exec`) crashes when nested (`exit status: 71`), **Subscription Harness Adapters** must inspect **Runner** capabilities and pass explicit sandbox configuration (e.g., delegating isolation to the outer container **Runner** rather than double-nesting host Seatbelt).

---

## 8. Primary Source Index

1. **OpenAI Codex**:
   - Source repository: https://github.com/openai/codex (`codex-rs/core`, `codex-rs/apply-patch`, `codex-rs/execpolicy`, `codex-rs/app-server`, `codex-rs/linux-sandbox`, `codex-rs/windows-sandbox-rs`, `codex-rs/utils/output-truncation`, `codex-rs/core/assets/tools/apply_patch.lark`)
   - Engineering write-up: https://openai.com/index/unrolling-the-codex-agent-loop/
   - Engineering write-up: https://openai.com/index/unlocking-the-codex-harness/
2. **OpenCode**:
   - Source repository: https://github.com/anomalyco/opencode (`packages/opencode/src/tool/edit.ts`, `packages/opencode/src/tool/apply_patch.ts`, `packages/opencode/src/session/compaction.ts`, `packages/tui/`)
   - Official docs: https://opencode.ai/docs
   - Model catalog: https://models.dev
3. **T3 Code**:
   - Source repository: https://github.com/pingdotgg/t3code (`apps/server/src/orchestration-v2/`, `apps/server/src/provider/`, `docs/README.md`, `AGENTS.md`)
   - Developer runbook: https://github.com/pingdotgg/t3code/blob/main/docs/README.md
   - Architectural invariants: https://github.com/pingdotgg/t3code/blob/main/AGENTS.md
4. **Pi**:
   - Source repository: https://github.com/badlogic/pi-mono (`packages/ai`, `packages/agent`, `packages/tui`, `packages/coding-agent`, `packages/coding-agent/docs/rpc.md`, `packages/coding-agent/src/core/tools/truncate.ts`, `packages/coding-agent/src/core/extensions/`)
   - Project site: https://pi.dev
   - Author write-up: Mario Zechner, *What I learned building an opinionated and minimal coding agent* — https://mariozechner.at/posts/2025-11-30-pi-coding-agent/
5. **Hermes Agent (Nous Research)**:
   - Source repository: https://github.com/NousResearch/hermes-agent (`run_agent.py`, `agent/conversation_loop.py`, `agent/context_compressor.py`, `tools/registry.py`, `tools/patch_parser.py`, `tools/approval.py`, `tools/skills_guard.py`, `environments/`, `gateway/`, `acp_adapter/`)
   - Official docs: https://hermes-agent.nousresearch.com/docs (and https://hermes-agent.nousresearch.com/docs/llms.txt)
   - Open skill standard: https://agentskills.io
