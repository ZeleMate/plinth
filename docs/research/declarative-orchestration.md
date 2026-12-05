# Declarative Agent Orchestration & Context-Engineered Workflows

> **Imported Research Baseline (prior ticket #2)** — `ZeleMate/plinth (imported research baseline)`
> **Scope:** Primary-source synthesis of context-engineered agent workflows (HumanLayer / Dex Horthy, BoundaryML / Vaibhav Gupta), community QRSPI and `pi.dev` orchestrators, and declarative YAML/JSON vs. code-driven orchestration trade-offs, translated into architectural implications for our **Orchestrator**.

---

## Executive Summary

Across production coding-agent systems, a clear architectural consensus has emerged: **keep the inner loop agentic and bounded, and make the outer loop deterministic, context-isolated, and state-durable.** Monolithic, long-running conversational agents systematically degrade once context utilization passes ~40–60% (Dex Horthy's *"Dumb Zone"*) or when a single prompt exceeds ~150–200 total instructions. Modern systems counter this by decomposing work into discrete **Phases** executed in fresh context windows, connected only through explicit, size-budgeted **Artifacts** and low-friction human **Gates**.

For our **Orchestrator**, the strongest design is a **hybrid declarative outer loop + code-driven inner loop**: a version-controlled YAML/JSON **Workflow** defines **Phase** topology, explicit **Artifact** visibility (mechanically enforcing blind research / information hiding), per-**Phase** **Executor** routing (**Subscription Harness Adapter** vs. **Built-in Harness**), deterministic policy/budget caps, **Gates**, and bounded backward transitions—while avoiding the "YAML Turing tar pit" by delegating cyclic tool execution to the **Executor** and dynamic checks to typed schemas and deterministic hook scripts.

---

## 1. HumanLayer (Dex Horthy) & BoundaryML (Vaibhav Gupta)

### 1.1 *12-Factor Agents* (`humanlayer/12-factor-agents`)

Dex Horthy's [*12-Factor Agents*](https://github.com/humanlayer/12-factor-agents) adapts Heroku's 12-Factor App methodology to production LLM software, arguing that reliable agents are mostly deterministic software with carefully scoped LLM steps—not autonomous black-box frameworks:

| Factor | Principle | Architectural Implication for Our **Orchestrator** |
| :--- | :--- | :--- |
| **1. Natural language to tool calls** | Treat the LLM as a translator from unstructured intent into typed structured payloads; deterministic code executes side effects. | Keep side-effect authorization and execution outside the prompt loop. |
| **2. Own your prompts** | Maintain direct version-controlled ownership of prompts rather than hiding them inside opaque framework abstractions. | Store **Phase** prompt templates as first-class repo files referenced by the **Workflow**. |
| **3. Own your context window** | Explicitly construct, filter, and compress what enters every context window rather than blindly appending chat transcripts. | Enforce per-**Phase** **Artifact** allowlists and fresh context windows by default. |
| **4. Tools are just structured outputs** | Tool calls are typed JSON outputs validated and routed by host code. | Validate **Phase** exit **Artifacts** and structured signals deterministically. |
| **5. Unify execution state and business state** | Persist execution state in inspectable, durable domain storage rather than ephemeral in-memory framework runtimes. | Make **Run State** the single source of truth on disk, inspectable via CLI/UI. |
| **6. Launch / pause / resume with simple APIs** | Execution must serialize cleanly at any boundary and resume asynchronously (especially around human input). | Every **Gate** and **Phase** transition must be a durable pause/resume checkpoint. |
| **7. Contact humans with tool calls** | Model human alignment, clarification, and approval as first-class structured interactions, not ad-hoc terminal interrupts. | Treat **Gates** as explicit, structured state transitions (approve / iterate / reject / escalate). |
| **8. Own your control flow** | Never hand outer-loop branching, retries, and state transitions to an opaque agent loop; keep control flow explicit and inspectable. | Outer-loop transitions belong exclusively to the **Orchestrator**, never to LLM improvisation. |
| **9. Compact errors into context window** | Distill verbose stack traces and tool failures into concise summaries rather than dumping raw logs or crashing. | Apply deterministic backpressure/compaction to test & tool outputs inside the **Built-in Harness** and **Gate** verifiers. |
| **10. Small, focused agents** | Replace monolithic agents with narrow, single-purpose **Phases** composed inside a deterministic outer graph. | Keep each **Phase** to a single responsibility and minimal instruction budget (<40 instructions). |
| **11. Trigger from anywhere** | Decouple execution from interactive chat windows; support CLI, webhooks, tickets, and background triggers. | Separate the headless **Orchestrator** daemon/engine from CLI/TUI/Web frontends. |
| **12. Make your agent a stateless reducer** | Model each transition as a pure reduction `(RunState, Event) -> (NextRunState, Effects)`. | Enables deterministic replay, crash recovery, testing, and auditability of **Run State**. |

*Primary source:* [humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents).

### 1.2 Context Engineering & the RPI $\rightarrow$ QRSPI / CRISPY Evolution

In [*Advanced Context Engineering for Coding Agents*](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents) and his *"No Vibes Allowed"* engineering talks, Dex Horthy identified three empirical failure modes that break naive coding-agent loops in brownfield codebases:

1. **The "Dumb Zone" (~40–60% context utilization):** Once a context window fills past ~40% (roughly 75k–80k tokens on a 200k-token window) with raw file dumps, verbose test output, and dead-end retries, instruction adherence drops sharply and models drift into hallucination and sycophancy. HumanLayer counters this via **Frequent Intentional Compaction**—distilling findings into structured Markdown **Artifacts** and restarting in a fresh context window—and **deterministic backpressure** (e.g., collapsing passing test suites to a single `✓` and surfacing only failing assertions).
2. **Instruction budget overflow:** Frontier models reliably follow roughly 150–200 instructions total. Once system prompts, repo guidelines (`CLAUDE.md`/`AGENTS.md`), MCP tool schemas, and a monolithic 85-instruction workflow prompt are combined, agents silently skip steps—especially interactive checkpoints gated on "magic words."
3. **Why 3-phase RPI broke down at scale:** HumanLayer's original **RPI** (*Research → Plan → Implement*) suffered from two subtle traps:
   - **Ticket confirmation bias:** Giving the Research agent the feature ticket caused it to rationalize a preconceived fix instead of documenting objective codebase reality.
   - **The "1,000-line plan" review illusion:** Monolithic plans bury high-leverage architectural decisions inside low-level implementation detail, causing humans to skim and rubber-stamp flawed designs ("outsourcing your thinking").

This drove the evolution toward **QRSPI** (*Questions → Research → Design → Structure → Plan → Implement*) and HumanLayer's **CRISPY** mnemonic (*Context/Questions → Research → Iterate/Design → Structure → Plan → sYnthesize/Worktree → Implement*), splitting planning into compact, reviewable **Artifacts** with <40 instructions per **Phase** and explicit human **Gates** before implementation.

### 1.3 HumanLayer's `/rpi:create-*` vs. `/rpi:iterate-*` Conventions

In HumanLayer's CLI/plugin tooling (`humanlayer/humanlayer` and HumanLayer docs), workflows preserve the `/rpi:` namespace while establishing a crucial operational distinction between creation and revision:

- **`/rpi:create-*`** (e.g., `/rpi:create-research`, `/rpi:create-design-discussion`, `/rpi:create-structure-outline`): Runs in a **fresh context window** to mint a new numbered Markdown **Artifact** for a **Phase**.
- **`/rpi:iterate-*`** (e.g., `/rpi:iterate-design-discussion`, `/rpi:iterate-implementation`): Runs in a **fresh context window** when human **Gate** feedback or mid-**Run** discoveries require revision, mutating the existing **Artifact** in place without carrying forward stale conversational dead ends.

**Lesson for our Orchestrator:** Re-running a **Phase** after a **Gate** rejection is *not* the same as appending a chat message to an exhausted session. Each **Phase** needs an explicit `create` vs. `iterate` invocation mode so feedback enters a clean context window alongside the prior **Artifact** and targeted review notes.

### 1.4 CodeLayer / `hld` Daemon & JSON-RPC Architecture (`humanlayer/humanlayer`)

HumanLayer's local control plane (`github.com/humanlayer/humanlayer`, originally branded CodeLayer) demonstrates how to wrap external **Subscription Harness Adapters** (such as Claude Code, Codex, OpenCode, and Pi) inside a local-first daemon:

```text
Agent CLI (Claude Code / Codex) ──MCP / stream-json──▶ CLI (hlyr) / Session Mgr
                                                              │
                                            JSON-RPC over Unix socket (~/.humanlayer/daemon.sock)
                                                              │
UI (humanlayer-wui / desktop / CLI) ◀──────────────────▶ hld (Go Daemon) ──▶ SQLite (~/.humanlayer/daemon.db)
```

Key architectural patterns observed in `hld` (`hld/rpc`, `hld/session`, `hld/store`):
- **Local Unix domain socket + JSON-RPC:** `hld` binds `~/.humanlayer/daemon.sock` (or named pipe on Windows) so multiple frontends (CLI, desktop/Tauri, web UI) can attach, stream structured events, and resolve approvals concurrently without coupling UI lifetime to agent subprocess lifetime.
- **Session lifecycle RPCs:** Core RPC methods like `launchSession` and `continueSession` abstract subprocess invocation with explicit parameters (`query`, `model`, `working_dir`, `max_turns`, `allowed_tools`, `disallowed_tools`, permission flags) and force machine-readable streaming JSON (`OutputStreamJSON`) from the underlying coding CLI so the daemon can track turns, tool calls, and costs deterministically.
- **SQLite local durability (`daemon.db`):** Storing session metadata, event streams, prompts, and pending approvals in SQLite makes host state crash-resilient, transactionally safe across concurrent goroutines, and directly inspectable with standard `sqlite3` tooling.

*Primary source:* [humanlayer/humanlayer](https://github.com/humanlayer/humanlayer).

### 1.5 Agent Control Plane / ACP YAML Manifests (`humanlayer/agentcontrolplane`)

For distributed, asynchronous outer-loop orchestration, HumanLayer built **ACP** (`github.com/humanlayer/agentcontrolplane`) as Kubernetes Custom Resource Definitions (`apiVersion: acp.humanlayer.dev/v1alpha1`) backed by reconciliation controllers:

- **Declarative resource separation:**
  - `kind: LLM` — model provider, parameters, and `apiKeyFrom.secretKeyRef` (decoupling credentials from agent definitions).
  - `kind: MCPServer` — external tool server command/transport registration.
  - `kind: ContactChannel` — human approval/expertise routing (Slack, email, context about human).
  - `kind: Agent` — composes `llmRef`, `system` prompt, `mcpServers`, and `humanContactChannels`.
  - `kind: Task` — binds an `agentRef` and `userMessage` into an executable **Run**.
  - `kind: ToolCall` — controller-instantiated child resource tracking each async tool call or human approval (`status.state: Pending -> Completed`).
- **What transfers to a local-first Orchestrator (and what doesn't):** ACP's **resource decomposition** (separating model/executor profiles, tool/MCP bindings, human channels, phase definitions, and run instances) and its **reconciliation model** (desired spec vs. observed status, async pause on pending approvals) are directly reusable. Its Kubernetes/etcd operational footprint is *not* appropriate for a local-first developer tool—SQLite + filesystem **Artifacts** achieve the same reconciliation semantics locally with zero cluster overhead.

*Primary source:* [humanlayer/agentcontrolplane](https://github.com/humanlayer/agentcontrolplane).

### 1.6 Vaibhav Gupta / BoundaryML (*AI That Works* & BAML)

In the weekly live-coding engineering series [*AI That Works*](https://github.com/ai-that-works/ai-that-works) (co-hosted with Dex Horthy) and in [**BAML**](https://github.com/BoundaryML/baml) ([docs.boundaryml.com](https://docs.boundaryml.com)), Vaibhav Gupta advances the complementary half of reliable agent orchestration—**eliminating the "strings everywhere" failure mode** in AI "software factories":

1. **Typed LLM boundaries via Schema-Aligned Parsing (SAP):** Native strict JSON modes and provider-specific tool calling can degrade reasoning quality or fail completely on minor formatting glitches. BAML's SAP lets models reason naturally and then deterministically aligns, coerces, and validates messy output into strongly typed schemas—decoupling structured output reliability from any single model vendor's constrained-decoding quirks.
2. **Declarative model routing & fallback chains (`client<llm>` + `provider fallback`):** Model bindings, retries, and fallback chains are declared in config rather than hardcoded in imperative application logic, enabling single-line model swaps and resilient failover.
3. **Runtime schema extensibility (`TypeBuilder`):** When output enums or schemas depend on runtime state (e.g., dynamically discovered repository modules or ticket states), `TypeBuilder` injects dynamic constraints without abandoning static type checking.
4. **First-class observability (`Collector`):** Capturing raw HTTP request/response payloads, token counts, and latency out-of-band allows deterministic cost accounting and eval replay without polluting prompt logic.
5. **The "Software Factory" thesis (*AI That Works*):** Reliable coding pipelines treat agent loops like industrial assembly lines—narrow, typed **Phase** contracts, deterministic verification gates, explicit context curation, and strict separation between probabilistic reasoning and deterministic orchestration state.

*Primary sources:* [BoundaryML/baml](https://github.com/BoundaryML/baml), [docs.boundaryml.com](https://docs.boundaryml.com), [ai-that-works/ai-that-works](https://github.com/ai-that-works/ai-that-works).

---

## 2. Community QRSPI & Harness Orchestrators

### 2.1 `matanshavit/qrspi`: Canonical 8-Phase Pipeline, Blind Research & Artifact Budgets

[`matanshavit/qrspi`](https://github.com/matanshavit/qrspi) operationalizes Dex Horthy's QRSPI methodology into an 8-**Phase** Claude Code workflow with explicit information-hiding rules, size budgets, and backward transitions:

| # | Phase | Visible Inputs | Hidden Inputs | Output **Artifact** & Size Target | Primary Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Question** | User ticket/prompt | — | `task.md`, `questions.md` | Decompose task into neutral, factual codebase questions. |
| 2 | **Research** | `questions.md` + repo | **`task.md` (hidden!)** | `research.md` (~300 lines) | Objective documentarian fact-finding with `file:line` citations; zero premature opinions. |
| 3 | **Design** | `task.md`, `research.md` | — | `design.md` (~200 lines) | Interactive human **Gate**; surfaces trade-offs before architecture locks. |
| 4 | **Structure** | `design.md`, `research.md` | — | `structure.md` (~2 pages) | Vertical slices with explicit test checkpoints (avoids horizontal layer traps). |
| 5 | **Plan** | `structure.md`, `design.md`, `research.md` | — | `plan.md` | Tactical, atomic implementation steps separated from high-level design. |
| 6 | **Worktree** | Approved plan | — | Isolated `git worktree` | Clean **Runner** isolation before code mutation. |
| 7 | **Implement** | `plan.md` + worktree | — | Code changes + per-phase commits | Execute slice-by-slice in fresh contexts. |
| 8 | **PR** | Diff + `design.md` | — | GitHub Pull Request | Ground PR description in upfront design rationale. |

**Three defining design contributions of `matanshavit/qrspi`:**
- **Mechanical blind research (ticket hiding):** Withholding `task.md` during Phase 2 prevents confirmation bias. Critically, in prompt-only Claude Code skills this relies on convention/discipline; in our declarative **Orchestrator**, explicit `inputs` allowlists can enforce ticket hiding *mechanically* so the **Executor** physically cannot read `task.md`.
- **Instruction & Artifact size budgets:** Every **Phase** prompt stays under **40 instructions** (preserving headroom within the ~150–200 instruction ceiling), and **Artifacts** have explicit human-reviewability caps (`~300` lines for research, `~200` lines for design, `~2` pages for structure) so humans actually read what they approve at **Gates**.
- **First-class backward loops ("Going Backward"):** Software discovery is non-linear. `matanshavit/qrspi` codifies four explicit backward edges:
  - Research exposes bad/incomplete questions $\rightarrow$ loop back to **Question**.
  - Design exposes missing codebase facts $\rightarrow$ loop back to **Question + Research**.
  - Structure exposes a flawed design $\rightarrow$ loop back to **Design**.
  - Implementation hits a broken assumption $\rightarrow$ loop back to **Plan** or **Design**.

*Primary source:* [matanshavit/qrspi](https://github.com/matanshavit/qrspi).

### 2.2 `earlmundorf/rice-qrspi`: Config-Driven, Stack-Neutral Ticket Workflows & Ceremony Tiers

[`earlmundorf/rice-qrspi`](https://github.com/earlmundorf/rice-qrspi) generalizes QRSPI into a reusable, stack-neutral ticket-to-PR pipeline (Ticket/Questions $\rightarrow$ Blind Research $\rightarrow$ Design $\rightarrow$ Structure $\rightarrow$ Plan $\rightarrow$ Implement $\rightarrow$ Validate) with two major ergonomic lessons for declarative **Workflows**:

1. **Stack-neutrality via externalized configuration profiles:** All project-specific details (issue tracker integration like Jira/GitHub, test commands, lint commands, build steps, language conventions) are factored out of workflow prompts into project JSON config (`config.json` + stack profiles such as `fastapi.json`, `springboot.json`). The **Workflow** topology stays identical across React, Spring Boot, and Python repos.
2. **4-Tier Ceremony Scaling (`trivial` · `simple` · `full` · `comprehensive`):** Rigid 8-phase pipelines trigger developer revolt when applied to a one-line bug fix. `rice-qrspi` scales **Phase** inclusion and **Gate** strictness by task complexity:
   - `trivial`: Direct fix; bypasses formal multi-phase **Artifacts**.
   - `simple`: Lightweight path for localized bug fixes (skips heavy Design/Structure ceremony).
   - `full`: Standard QRSPI with focused human **Gates** at **Design**, **Structure**, and **Validate**.
   - `comprehensive`: Maximum isolation, exhaustive blind research, strict vertical slicing, and multi-checkpoint sign-off for high-risk architectural work.

*Primary source:* [earlmundorf/rice-qrspi](https://github.com/earlmundorf/rice-qrspi).

### 2.3 The `pi.dev` Ecosystem: Thin Dispatchers, Out-of-Band Previews & Crash-Resilient JSON State

Built on Mario Zechner's minimalist terminal coding harness [**Pi**](https://pi.dev) (tiny core system prompt, four primitives `read`/`write`/`edit`/`bash`, and a typed TypeScript extension API), the `pi.dev` community has converged on three lightweight orchestration packages that directly inform our local-first **Orchestrator**:

1. **`@ftrdotdev/pi-qrspi`** ([npm](https://www.npmjs.com/package/@ftrdotdev/pi-qrspi)):
   - **Fresh-context subagent orchestration:** The `/qrspi` entry point never drafts heavy artifacts in its own context window; it dispatches an isolated, fresh-context subagent per **Phase** (Questions $\rightarrow$ Research $\rightarrow$ Design $\rightarrow$ Structure $\rightarrow$ Plan $\rightarrow$ Iterate).
   - **Portable, frontmatter-stamped `.qrspi/` Artifacts:** Each **Phase** writes a Markdown **Artifact** with YAML frontmatter metadata into `.qrspi/`, sharing the exact same schema as OpenCode's `opencode-qrspi`—proving that filesystem **Artifact** schemas can decouple **Workflows** from any single coding harness.
   - **Out-of-band Artifact preview at Gates:** At human checkpoints, the orchestrator renders the **Artifact** via a dedicated user-facing preview mechanism *without injecting the raw document into the parent agent's context window*, keeping coordinator context tiny.
2. **`saifymatteo/pi-orchestrator`** ([GitHub](https://github.com/saifymatteo/pi-orchestrator)):
   - **Strict thin-dispatcher allow-list:** Strips file-editing tools from the parent coordinator so it is *mechanically prevented* from doing implementation work directly and must delegate to isolated worker **Executors**, paired with a live TUI fleet/queue widget.
3. **`stew675/pi-orchestration`** ([GitHub](https://github.com/stew675/pi-orchestration)):
   - **Crash-resilient JSON Run State:** Persists the authoritative execution plan and task status in `.pi/orchestration/plans/plan.json` alongside `.old` backup rotations to survive mid-write crashes.
   - **Automatic startup reconciliation & `/om-resume`:** On restart after a crash or interrupt, active plans are detected automatically, interrupted in-flight tasks safely reset to `pending`, and paused human clarification loops preserve their waiting state for clean resumption.
   - **Multi-model per-phase routing & dynamic replanning:** Assigns distinct models to planning vs. execution phases and exposes an explicit `orchestrate_replan` mechanism when runtime failures invalidate the static plan.

---

## 3. Architectural Comparison Matrix

| System | Outer-Loop Definition | Inner-Loop **Executor** | **Artifact** Visibility / Hiding | **Gate** Mechanism | **Run State** Persistence | Backward Loops / Replanning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HumanLayer `hld`** ([repo](https://github.com/humanlayer/humanlayer)) | Imperative Go daemon + `/rpi:*` commands | Claude Code / Codex / Pi subprocesses (`stream-json`) | Manual convention (`thoughts/` docs, fresh sessions) | MCP approval hooks + UI/CLI over `daemon.sock` JSON-RPC | SQLite (`~/.humanlayer/daemon.db`) | `/rpi:iterate-*` in fresh session |
| **HumanLayer ACP** ([repo](https://github.com/humanlayer/agentcontrolplane)) | Kubernetes YAML CRDs (`Agent`, `Task`, `MCPServer`, `ContactChannel`) | Controller-managed LLM + MCP `ToolCall` loop | Implicit per-`Task` context | Async `ContactChannel` + `ToolCall` status reconciliation | Kubernetes etcd CRD status | Controller reconciliation / new `Task` |
| **BoundaryML BAML** ([repo](https://github.com/BoundaryML/baml)) | Declarative `.baml` DSL (types, prompts, `client<llm>`, fallbacks) | Host language (Python/TS/Go/Rust) calls generated typed functions | Explicit function arguments (strictly typed) | Host code | Host app + `Collector` telemetry | Standard host-language loops |
| **`matanshavit/qrspi`** ([repo](https://github.com/matanshavit/qrspi)) | 8-phase Markdown skill prompts (<40 instructions each) | Claude Code | **Blind Research** (`task.md` hidden from Phase 2; convention-based) | Human review after Research/Design/Structure/Plan | `.md` **Artifacts** on disk | Explicit 4-rule backward loop table |
| **`earlmundorf/rice-qrspi`** ([repo](https://github.com/earlmundorf/rice-qrspi)) | Stack-neutral skill + JSON `config.json` / stack profiles | Claude Code | Blind Research + **4 ceremony tiers** (`trivial`–`comprehensive`) | Focused HITL gates at Design, Structure, Validate | `.md` **Artifacts** + ticket state | Manual re-entry per phase |
| **`@ftrdotdev/pi-qrspi`** ([npm](https://www.npmjs.com/package/@ftrdotdev/pi-qrspi)) | TypeScript Pi extension (`/qrspi`) | Fresh-context Pi subagents per phase | `.qrspi/` frontmatter Markdown + out-of-band preview | Mandatory pause + preview before every phase advance | `.qrspi/` files + frontmatter | Explicit Iterate phase |
| **`stew675/pi-orchestration`** ([repo](https://github.com/stew675/pi-orchestration)) | Markdown plan compiled into JSON task graph | Pi subagents (multi-model planner vs. executor) | Scoped task packets + live context pruning | Clarification pause + `/om-resume` | `.pi/orchestration/plans/plan.json` + `.old` rotation | `orchestrate_replan` + crash auto-reset |
| **Argo Workflows** ([docs](https://argoproj.github.io/workflows/)) | Declarative Kubernetes YAML DAGs | Container pods | Explicit `inputs.artifacts` / `outputs.artifacts` | `suspend` template | Kubernetes CRD / Postgres archive | `withItems`/`withParam` (clumsy for dynamic cycles) |
| **Temporal** ([docs](https://docs.temporal.io/)) | Code-driven durable workflows (Go/TS/Python/Java) | Activities (arbitrary code) | Standard function params | Async **Signals** & **Queries** | Event-sourced history replay | Native `for`/`while`/`if` |
| **LangGraph** ([repo](https://github.com/langchain-ai/langgraph)) | Code-driven cyclic state graph (Python/TS) | Graph nodes (LLM or tool functions) | Shared typed `State` object (risk of state bloat if unpruned) | `interrupt()` / breakpoints | Checkpointer (SQLite/Postgres) | Native cyclic edges |

---

## 4. Declarative YAML/JSON vs. Code-Driven Orchestration Trade-offs

### 4.1 Where Declarative YAML/JSON Excels

1. **Static & semi-static Phase topologies (DAGs + bounded cycles):** Making the **Workflow** graph pure data enables static schema validation *before* spending a single token—catching missing **Artifact** dependencies, unreachable **Phases**, invalid **Executor** names, or unbounded loops at load time (as in Argo Workflows and ACP CRDs).
2. **Mechanically enforced Artifact visibility & information hiding:** Prompt-based skills (`matanshavit/qrspi`, `rice-qrspi`) can only *ask* an agent not to look at `task.md` during Research. A declarative **Workflow** with an explicit `inputs` allowlist (and `deny_paths` / workspace staging) lets the **Orchestrator** physically mount or pass *only* `questions.md` into the Research **Phase**'s **Runner** and prompt context—turning blind research and secret/data redaction into deterministic invariants.
3. **First-class Gates, Executor routing, and policy enforcement:** Declaring `executor`, `tools_allow`, `sandbox`, `budget` (max tokens, USD, wall-clock timeout, max turns), and `gate` (human approval + deterministic test/lint verifiers) in YAML/JSON guarantees that security and cost policies are enforced *outside* the LLM, auditable in PR diffs, and uniform across both **Subscription Harness Adapters** and the **Built-in Harness**.
4. **Crash-resilient, diffable Run State & portability:** Because **Phase** IDs, transition edges, and **Artifact** paths are static identifiers rather than opaque stack frames or closures, **Run State** serializes cleanly to SQLite/JSON, survives process restarts, supports visual TUI/Web inspection, and allows safe resumption even across **Orchestrator** upgrades (avoiding Temporal's strict workflow-code determinism replay hazards).

### 4.2 Where Declarative YAML/JSON Breaks Down ("The YAML Turing Tar Pit")

Industry experience with Argo Workflows, GitHub Actions, and Kubernetes manifests exposes a sharp complexity cliff whenever declarative configs try to act as a general-purpose programming language:

1. **Dynamic loops & runtime fan-out:** Static YAML handles fixed linear stages cleanly, but iterating over an unknown number of vertical slices discovered at runtime (e.g., `structure.md` emits 5 slices that must each run Plan $\rightarrow$ Implement $\rightarrow$ Verify in isolated worktrees) quickly degrades into unreadable templating (`{{steps.structure.outputs.parameters.slices}}`, `withParam`).
2. **Complex conditional branching & expression languages:** Embedding routing logic inside stringified Jinja/CEL/JSONPath expressions creates untyped, hard-to-test "programming in strings"—violating both 12-Factor Agent #8 (*Own your control flow*) and BAML's anti-"strings everywhere" principle.
3. **Data transformation & schema coercion:** Reshaping messy LLM prose into structured inputs for downstream **Phases** cannot be done cleanly in YAML without external parsers or scripts.
4. **Debugging & mid-Run replanning:** Declarative engines lack native IDE breakpoints, type-checked refactoring, and stack traces; when an implementation **Phase** discovers an unexpected architectural blocker, rigid DAG engines struggle to re-route cleanly unless backward loops and manual overrides are first-class primitives.

### 4.3 How Real Systems Bridge the Gap: The Hybrid Pattern

Production systems avoid both extremes (brittle "programming in YAML" vs. opaque, uninspectable imperative scripts) through five concrete bridging mechanisms:

1. **Declarative Outer Loop + Code-Driven / Agentic Inner Loop:** The **Workflow** YAML/JSON strictly models the *coarse* state machine (typically 3–10 **Phases**), while all messy cyclic reasoning (grep $\rightarrow$ read $\rightarrow$ edit $\rightarrow$ test $\rightarrow$ fix) lives inside the **Executor**'s inner loop—bounded by hard turn/token/time caps.
2. **Bounded Finite Transitions (`on_approve`, `on_iterate`, `on_backtrack`):** Instead of arbitrary `while` loops in YAML, allow explicit named backward edges with mandatory `max_iterations` caps and `mode: create | iterate` semantics (combining HumanLayer's `/rpi:iterate-*` with `matanshavit/qrspi`'s 4 backward rules).
3. **Structured Artifact Frontmatter / Companion JSON as the Only Control Interface:** Rather than parsing free-form Markdown in YAML expressions, **Phases** emit human-readable Markdown with a validated YAML frontmatter block (or companion `.json` file, validated via JSON Schema / SAP-style recovery). Simple declarative routing—such as `for_each: structure.json#slices` or branching on a validated enum (`outcome: pass | needs_research | redesign`)—stays tiny, typed, and statically checkable.
4. **Deterministic Hook Escape Hatches (Not a YAML Expression Language):** Any non-trivial deterministic verification or data prep (running tests, checking artifact line budgets, linting, fetching Jira/GitHub tickets, computing diffs) is invoked as a declarative hook pointing to a real command/script/plugin with structured exit-code/JSON contracts—never re-implemented in YAML templating.
5. **Overlay Profiles & Ceremony Tiers:** Separate base **Workflow** topology from repo-specific stack configs (`rice-qrspi`) and ceremony tiers (`trivial` / `simple` / `full` / `comprehensive`) so users customize behavior declaratively without forking or duplicating entire **Workflow** files.

---

## 5. Schema, State & Control-Plane Design Implications for Our Orchestrator

### 5.1 Declarative **Workflow** Schema Sketch (Illustrative)

Below is a concrete synthesis showing how our YAML/JSON **Workflow** can unify HumanLayer's context discipline, `matanshavit/qrspi`'s blind research & backward loops, `rice-qrspi`'s tiers, and our standing BYOS + Built-in Harness requirements:

```yaml
schema_version: "1"
name: qrspi-feature
tiers:
  trivial:  { phases: [implement, validate] }
  simple:   { phases: [research, plan, implement, validate] }
  full:     { phases: [question, research, design, structure, plan, implement, validate] }

defaults:
  context: fresh                      # Always fresh context window unless explicitly resumed
  artifact_dir: ".runs/${run.id}"     # Scoped Run artifact directory

phases:
  - id: question
    executor: { type: subscription, adapter: claude-code, profile: fast }
    prompt: prompts/question.md       # Kept <40 instructions
    inputs: [ticket.md]
    outputs:
      - path: questions.md
        max_lines: 120                # Deterministic artifact size budget check
    tools_allow: []                   # Pure decomposition; no repo mutation

  - id: research
    executor: { type: builtin, model: "openrouter/anthropic/claude-sonnet-4" }
    runner: { mode: read-only }
    prompt: prompts/research.md
    inputs: [questions.md]            # Explicit allowlist -> ticket.md is MECHANICALLY HIDDEN
    deny_artifacts: [ticket.md]       # Belt-and-suspenders enforcement
    outputs:
      - path: research.md
        max_lines: 300
        frontmatter_schema: schemas/research-meta.json
    budget: { max_tokens: 80000, max_cost_usd: 1.50, timeout_sec: 300 }
    transitions:
      - when: "output.status == 'bad_questions'"
        to: question
        mode: iterate
        max_loops: 2
      - default: design

  - id: design
    executor: { type: subscription, adapter: claude-code, profile: reasoning }
    prompt: prompts/design.md
    iterate_prompt: prompts/design-iterate.md   # /rpi:iterate-* pattern in fresh context
    inputs: [ticket.md, research.md]            # Ticket reintroduced here
    outputs:
      - path: design.md
        max_lines: 200
    gate:
      type: human
      preview: design.md                        # Out-of-band preview (@ftrdotdev/pi-qrspi)
      actions:
        approve: structure
        iterate: { to: design, mode: iterate, max_loops: 3 }
        backtrack: { to: question, mode: iterate, max_loops: 2 }

  - id: implement
    executor: { type: subscription, adapter: codex }
    runner: { mode: git-worktree }              # Isolated Runner per slice/run
    for_each: "structure.json#/slices"          # Bounded fan-out over validated JSON artifact
    inputs: [plan.md, design.md]
    budget: { max_turns: 40, timeout_sec: 900 }
    gate:
      type: deterministic
      hooks: ["hooks/run-tests-quiet.sh"]       # Quiet-mode backpressure (12-Factor #9)
      on_fail: { to: implement, mode: iterate, max_loops: 2 }
```

### 5.2 **Run State** & Persistence Lessons

Combining HumanLayer `hld` (`daemon.db` SQLite + `daemon.sock` JSON-RPC), `stew675/pi-orchestration` (`plan.json` + `.old` rotation + crash auto-reset), and 12-Factor Agents #5/#6/#12 yields a clean local-first persistence model:

1. **Dual-layer durability (SQLite index/event log + filesystem Artifacts):**
   - **Artifacts** live as plain versioned Markdown/JSON files in a scoped **Run** directory (`.runs/<run-id>/artifacts/`) so they are human-readable, diffable, previewable in any editor, and optionally committable to Git (as in `.qrspi/`).
   - **Run State** lives in SQLite (with WAL mode) *or* atomic write-rename JSON (`state.json` + `state.json.prev`) backed by an append-only event log (`events.jsonl`). Using SQLite as the authoritative **Run State** store (projected to an optional human-inspectable `state.json` snapshot) handles concurrent UI/CLI clients cleanly like `hld`, while preserving crash safety and `sqlite3` inspectability.
2. **Explicit `RunState` fields required across BYOS + Built-in Executors:**
   - `run_id`, `workflow_ref` + `workflow_sha256` (pinning the spec version for the **Run**), `tier`, `status` (`running | waiting_gate | completed | failed | cancelled`).
   - `active_phase`, `phase_attempts` (tracking `create` vs. `iterate` count per **Phase** to enforce `max_loops` deterministically).
   - `executor_refs` (opaque session IDs for **Subscription Harness Adapters** like Claude Code `session_id` when explicit resume is opted into, vs. message-log pointers for the **Built-in Harness**).
   - `artifact_manifest` (path, content hash, line count, schema-validation status, producing phase/attempt).
   - `gate_history` (timestamps, human decision, structured feedback notes, deterministic hook exit codes & compacted failure summaries).
   - `budget_ledger` (input/output/cached tokens, USD spend for API **Executors**, turn counts, wall-clock seconds—enforced deterministically by the **Orchestrator**).
3. **Crash-recovery invariants:**
   - Every **Phase** dispatch writes an `in_flight` transition *before* spawning the **Executor** process.
   - On daemon/CLI startup, any `in_flight` **Phase** whose **Executor** PID is dead is deterministically reconciled to `interrupted` (resettable to `pending` or resumable via explicit `resume` command, mirroring `pi-orchestration`'s `/om-resume`).
   - Waiting **Gates** require zero live processes—human approval can happen minutes or days later via CLI, TUI, or Web UI over the local IPC socket.

### 5.3 Alignment with Standing Project Constraints (`AGENTS.md`)

- **Unified BYOS + API execution:** Per-**Phase** `executor` declarations let cheap/fast API models (via the **Built-in Harness**) handle bounded blind research or structured extraction while **Subscription Harness Adapters** (Claude Code, Codex, Antigravity) handle heavy interactive design or implementation—all through one uniform **Phase** contract.
- **Local-first & privacy-preserving:** Local Unix socket IPC (`hld` style) + local SQLite/filesystem **Run State** + zero telemetry by default; explicit `inputs` allowlists and `deny_artifacts` boundaries double as privacy/redaction boundaries between **Phases** routed to different **Executors** (e.g., preventing sensitive context from crossing into an external API **Phase**).
- **Security & budget as first-class policies:** Tool allowlists (`tools_allow`), **Runner** isolation (`read-only` vs. `git-worktree` vs. container), and hard token/USD/turn/time limits are enforced by the **Orchestrator** outer loop and never entrusted to prompt instructions.

---

## 6. Open Architectural Questions for Downstream Grilling (#7 & #8)

These sharp trade-offs surfaced by the primary-source evidence should be resolved explicitly in downstream design grilling:

1. **Where do we draw the line on dynamic fan-out in YAML?**
   - Should the **Workflow** schema support a single bounded primitive like `for_each` over a schema-validated JSON **Artifact** (e.g., vertical slices from `structure.json`), or keep v1 strictly single-path (linear + bounded backward edges) and defer parallel slice fan-out until v2?
2. **Hard vs. soft enforcement of Artifact size budgets and blind research:**
   - For blind research (`deny_artifacts: [ticket.md]`), should the **Orchestrator** enforce isolation at the **Runner** filesystem level (e.g., staging **Artifacts** outside the repo or bind-mounting only allowed files), or only via prompt assembly (which a **Subscription Harness Adapter** with `bash`/`read` tools could accidentally bypass if `.runs/` lives inside the repo)?
   - When an **Artifact** exceeds `max_lines` (e.g., a 600-line `design.md`), should that trigger an automatic deterministic compaction/iterate pass, or surface as a warning at the human **Gate**?
3. **Daemon + SQLite (`hld` model) vs. CLI-first atomic JSON (`pi-orchestration` model) for v1:**
   - Does v1 need a persistent background daemon (`hld`-style Unix socket JSON-RPC + SQLite) immediately to support multiple frontends and long-running background **Runs**, or should v1 start as a single-process CLI **Orchestrator** backed by SQLite (or atomic JSON + `events.jsonl`) with the daemon protocol cleanly layered on top?
4. **Structured phase handoffs: Markdown + YAML frontmatter vs. companion JSON + SAP:**
   - Should inter-**Phase** routing signals (`status: pass | bad_questions | redesign`, slice lists) live in YAML frontmatter inside Markdown **Artifacts** (like `@ftrdotdev/pi-qrspi`), or in a separate JSON **Artifact** extracted/recovered via a BAML/SAP-style tolerant parser so brittle formatting from **Subscription Harness Adapters** never crashes a **Phase** transition?
5. **How should `iterate` mode interact with Subscription Harness Adapter sessions?**
   - Should `iterate` *always* launch a fresh context window with `(prior_artifact + gate_feedback)` (HumanLayer `/rpi:iterate-*` strictness) to stay out of the "Dumb Zone", or allow optional `context: resume` (`continueSession` / `--resume`) for quick micro-tweaks at a human **Gate**?

---

## Primary Sources Cited

1. HumanLayer, *12-Factor Agents* — [https://github.com/humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents)
2. HumanLayer, *Advanced Context Engineering for Coding Agents* — [https://github.com/humanlayer/advanced-context-engineering-for-coding-agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents)
3. HumanLayer, *HumanLayer / CodeLayer (`hld` daemon, JSON-RPC, SQLite, `/rpi:*` workflows)* — [https://github.com/humanlayer/humanlayer](https://github.com/humanlayer/humanlayer)
4. HumanLayer, *Agent Control Plane (ACP — Kubernetes CRDs `acp.humanlayer.dev/v1alpha1`)* — [https://github.com/humanlayer/agentcontrolplane](https://github.com/humanlayer/agentcontrolplane)
5. BoundaryML (Vaibhav Gupta), *BAML Repository* — [https://github.com/BoundaryML/baml](https://github.com/BoundaryML/baml)
6. BoundaryML, *BAML Documentation (Schema-Aligned Parsing, `client<llm>`, `fallback`, `TypeBuilder`, `Collector`)* — [https://docs.boundaryml.com](https://docs.boundaryml.com)
7. Vaibhav Gupta & Dex Horthy, *AI That Works (Workshop Code & Sessions)* — [https://github.com/ai-that-works/ai-that-works](https://github.com/ai-that-works/ai-that-works)
8. Matan Shavit, *QRSPI (8-Phase Workflow, Blind Research, Budgets, Backward Loops)* — [https://github.com/matanshavit/qrspi](https://github.com/matanshavit/qrspi)
9. Earl Mundorf, *rice-qrspi (Config-Driven Stack-Neutral Ticket Workflow & 4-Tier Ceremony)* — [https://github.com/earlmundorf/rice-qrspi](https://github.com/earlmundorf/rice-qrspi)
10. Mario Zechner, *Pi Coding Agent* — [https://pi.dev](https://pi.dev)
11. `@ftrdotdev/pi-qrspi`, *QRSPI Planning & Subagent Orchestration Package for Pi* — [https://www.npmjs.com/package/@ftrdotdev/pi-qrspi](https://www.npmjs.com/package/@ftrdotdev/pi-qrspi)
12. `stew675/pi-orchestration`, *Crash-Resilient Multi-Model Orchestration for Pi* — [https://github.com/stew675/pi-orchestration](https://github.com/stew675/pi-orchestration)
13. `saifymatteo/pi-orchestrator`, *Thin-Dispatcher Subagent Orchestrator for Pi* — [https://github.com/saifymatteo/pi-orchestrator](https://github.com/saifymatteo/pi-orchestrator)
14. Argo Project, *Argo Workflows Documentation* — [https://argoproj.github.io/workflows/](https://argoproj.github.io/workflows/)
15. Temporal Technologies, *Temporal Durable Execution Documentation* — [https://docs.temporal.io/](https://docs.temporal.io/)
16. LangChain, *LangGraph* — [https://github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)
