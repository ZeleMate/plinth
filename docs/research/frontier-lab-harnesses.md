# Frontier Lab Coding Agent Harnesses: Warp, Anthropic, and OpenAI

> **Ticket**: Imported Research Baseline (prior ticket #3) (`ZeleMate/plinth (imported research baseline)`)
> **Scope**: Primary-source synthesis of coding-agent harness architectures, engineering blogs, and official technical documentation from **Warp**, **Anthropic**, and **OpenAI** (2025–2026).
> **Vocabulary**: Written in the canonical domain language of [`GLOSSARY.md`](../../GLOSSARY.md). Vendor-native terms (e.g., OpenAI's `Thread`/`Turn`/`Item`, Warp's `Foreman`/`Work Item`, Anthropic's `Session`/`Subagent`) are marked in backticks or quotes when citing vendor internals and explicitly mapped to our canonical terms (**Orchestrator**, **Executor**, **Subscription Harness Adapter**, **Built-in Harness**, **Workflow**, **Phase**, **Artifact**, **Gate**, **Run**, **Run State**, **Runner**).

---

## Executive Summary

Across 2025–2026, Warp, Anthropic, and OpenAI independently converged on a foundational architectural conclusion: **model capability alone does not produce reliable software engineering; the surrounding harness—context curation, tool boundaries, deterministic verification back-pressure, sandboxing, and review topology—is the decisive lever.**

At the same time, the three teams exhibit **sharp, instructive architectural divergences** driven by their vantage points:
- **Warp** treats multi-agent development as a **multi-harness control-plane problem** (evolving from an AI-native terminal into an Agentic Development Environment, **Oz**, and **Warp Factories**), orchestrating heterogeneous **Executors** (Warp Agent, Claude Code, Codex) in cloud container **Runners**, separating builders from adversarial reviewers, and mitigating the human review bottleneck via merge-risk scoring and visual proof **Artifacts**.
- **Anthropic** treats harness design as an **assumption-pruning and context-economics discipline**: start with the simplest deterministic **Workflow** before reaching for autonomous loops; manage "context rot" via prompt-cache-stable prefixes, compaction, and fresh-context **Artifact** handoffs; enforce hard security policies via deterministic lifecycle hooks + OS sandboxing + safety classifiers; and continuously delete harness scaffolding as frontier models outgrow earlier failure modes (e.g., Opus 4.5 → Opus 4.6).
- **OpenAI** splits the problem into a **cleanly decoupled local/remote harness runtime** (stateless Responses API loop + bidirectional JSON-RPC **Codex App Server** + OS-native sandboxing) paired with **repository-embedded harness engineering** ("maps, not manuals" in `AGENTS.md`, custom architectural linters that coach agents on failure, per-worktree observability stacks, agent-to-agent review loops, continuous background "garbage collection" PRs, and low-blocking merge policies).

For `plinth`, these findings strongly validate our core split between a declarative outer-loop **Orchestrator**, pluggable **Subscription Harness Adapters** and **Built-in Harness**, explicit file-based **Artifacts** between **Phases**, deterministic policy/verification **Gates**, and isolated **Runners**—while sharpening concrete design trade-offs for downstream grilling tickets (#7, #8, #9).

---

## 1. Warp: Multi-Harness Control Plane, ADE & Cloud Software Factories

Warp's public engineering writings trace an evolution from an AI-native terminal (**Warp 2.0 ADE**) to a cloud orchestration control plane (**Oz**) and declarative team-scale **Warp Factories** (`factory.yaml`), alongside a standalone **Warp Agent CLI**.

### 1.1 Multi-Harness Control Plane & Orchestration (Oz → Warp Factories)
- **Orchestration as a control problem, not a tab dashboard**: Rather than managing isolated terminal sessions manually, Warp evolved **Oz** into **Warp Factories**—declarative, version-controlled pipelines (`factory.yaml`) defining **Work Items** (issues, support threads, PRs, scheduled jobs), **Blueprints**, and named **Stages** with typed inputs/outputs and explicit handoffs ([Introducing Oz](https://www.warp.dev/blog/introducing-oz-the-orchestration-platform-for-cloud-agents); [Introducing Warp Factories](https://www.warp.dev/blog/introducing-warp-factories)).
- **Foreman + Specialized Child Workers**: A front-door `Foreman` agent handles intake, triage, and decomposition, delegating bounded subtasks to specialized child workers (triage, spec, implementation, verification, review) that execute in parallel ([Introducing Warp Factories](https://www.warp.dev/blog/introducing-warp-factories); [Warp Docs](https://docs.warp.dev)).
- **Explicit Multi-Harness Routing**: Warp rejects single-harness lock-in. Both Oz/Factories and the Warp ADE act as a "single pane of glass" across **Warp Agent, Claude Code, and Codex**, dynamically routing tasks by complexity, cost, or role—for example, using one harness/model to implement a change and a different harness/model to adversarially review it ([A single pane of glass for managing all of your cloud agents](https://www.warp.dev/blog/a-single-pane-of-glass-for-managing-all-of-your-cloud-agents)).

### 1.2 Context Management & Codebase Legibility
- **Narrow Context Lanes**: Warp splits triage, implementation, and review across separate agents rather than accumulating one monolithic conversation, explicitly preventing context decay across unrelated stages ([Introducing Warp Factories](https://www.warp.dev/blog/introducing-warp-factories)).
- **Codebase Indexing & Multi-Repo Environments**: Warp maintains repository indexes (respecting `.gitignore` and `.warpindexingignore`), supports interactive `@`-symbol/file references and terminal Block context capture locally, and lets cloud environments mount multiple repositories simultaneously for cross-repo changes (e.g., client/server contract updates) ([Introducing Warp 2.0](https://www.warp.dev/blog/introducing-warp-2-0-reimagining-coding-with-the-agentic-development-environment); [Warp Docs](https://docs.warp.dev)).
- **Repo Rules & Cross-Harness Memory**: Warp supports global, team, and repository-level instruction files (`WARP.md` and standard `AGENTS.md`) applied consistently across local terminal, CLI, and cloud runs, complemented by Oz's cross-harness memory layer retaining team conventions across runs ([Warp Docs](https://docs.warp.dev); [A single pane of glass](https://www.warp.dev/blog/a-single-pane-of-glass-for-managing-all-of-your-cloud-agents)).

### 1.3 Terminal UX, Diff Review & Solving the Code Review Bottleneck
Warp's engineering team explicitly identifies **verification and human review capacity**—not code generation—as the primary bottleneck once agents generate PRs at scale ([Addressing the code review bottleneck](https://www.warp.dev/blog/addressing-the-code-review-bottleneck)):
1. **Block Model & Interactive Batched Diff Review**: Locally, Warp's Block Model interleaves command output, agent reasoning, and proposed edits in a unified scroll stream with dedicated diff panels where developers leave multiple inline comments and batch-dispatch them back to the agent in a single pass ([Introducing Warp 2.0](https://www.warp.dev/blog/introducing-warp-2-0-reimagining-coding-with-the-agentic-development-environment); [How Warp Works](https://www.warp.dev/blog/how-warp-works)).
2. **Adversarial Multi-Pass Review Before Humans Look**: Operating on the premise that *an agent cannot reliably grade its own work*, Warp runs an independent review agent (two-pass "make it work" → "make it good") with full codebase context before human review ([Addressing the code review bottleneck](https://www.warp.dev/blog/addressing-the-code-review-bottleneck); [How to build a cloud software factory - self-improving code review](https://www.warp.dev/blog/how-to-build-a-cloud-software-factory-self-improving-code-review)).
3. **End-to-End Computer-Use Verification & Proof Artifacts**: Cloud sandboxes spin up headless X11 displays (`Xvfb`) and browser automation (Chrome DevTools MCP / WebMCP) so agents exercise UI flows like real users and attach screenshots, recordings, and state logs directly to PRs—turning human review from "investigation" into fast "confirmation" ([Addressing the code review bottleneck](https://www.warp.dev/blog/addressing-the-code-review-bottleneck)).
4. **Automated Merge-Risk Scoring**: Skills such as `/merge-risk` score PRs by blast radius, complexity, and revertibility so humans fast-track low-risk diffs and concentrate deep scrutiny on high-risk changes ([Addressing the code review bottleneck](https://www.warp.dev/blog/addressing-the-code-review-bottleneck)).

### 1.4 Sandboxing, Autonomy & Self-Improving Benchmarks
- **Cloud Container Runners**: Oz/Factories execute in ephemeral Docker/container sandboxes (built with Namespace) with filesystem/network isolation, sidecar-injected CLI/git/cert tooling, short-lived user-scoped GitHub credentials (preserving developer attribution and least-privilege repo access), and optional managed self-hosting for private networks ([Introducing Oz](https://www.warp.dev/blog/introducing-oz-the-orchestration-platform-for-cloud-agents); [Warp Docs](https://docs.warp.dev)).
- **Local Autonomy Profiles & Hard Denylists**: Locally, **Agent Profiles** tune autonomy tiers (from tightly supervised to full auto), tool permissions, and MCP access, while user/admin **command denylists** unconditionally override autonomy settings ([Warp Docs](https://docs.warp.dev)).
- **Harness Optimization & Factory Benchmarks**: Warp validated harness design on public benchmarks—scoring #1 on Terminal-Bench (52%) through fallback chains, enforced todo maintenance, and fine-grained long-running shell control ([How we scored #1 on Terminal-Bench (52%)](https://www.warp.dev/blog/how-we-scored-1-on-terminal-bench-52)), and 71% / 75.8% on SWE-bench Verified using lightweight planning, targeted code tools, and `best@k` wrappers ([Warp scores 71% on SWE-bench Verified](https://www.warp.dev/blog/warp-scores-71-on-swe-bench-verified)). In Warp Factories, **Factory Benchmarks** replay historical team runs through automated scorers to optimize model/harness routing and subagent message efficiency—reportedly cutting cost-per-PR by 63–75%—and automatically open PRs proposing skill/prompt improvements from past failures ([How to build a cloud software factory - self-improving code review](https://www.warp.dev/blog/how-to-build-a-cloud-software-factory-self-improving-code-review)).

---

## 2. Anthropic: Context Economics, Evaporating Scaffolds & Deterministic Guardrails

Anthropic's engineering blog series (2024–2026) and Claude Code documentation provide the most explicit theoretical and empirical treatment of **context economics**, **harness lifecycle**, **multi-agent evaluation**, and **layered permission/sandbox engineering**.

### 2.1 Foundational Philosophy: Start Simple, Prune Stale Assumptions
- **Workflows vs. Agents**: In [*Building Effective Agents*](https://www.anthropic.com/research/building-effective-agents), Anthropic draws a crisp boundary between **Workflows** (deterministic code paths orchestrating LLMs and tools via chaining, routing, parallelization, orchestrator-workers, or evaluator-optimizer loops) and **Agents** (LLMs dynamically directing their own tool calls and control flow). Their primary recommendation: start with the simplest composable pattern and add autonomy only when flexibility pays for latency, cost, and error-compounding risk.
- **"Every component in a harness encodes an assumption about what the model can't do on its own"**: In [*Harness design for long-running application development*](https://www.anthropic.com/engineering/harness-design-long-running-apps) (March 2026, Prithvi Rajasekaran), Anthropic demonstrates that harness complexity is **not monotonically beneficial**—assumptions encoded for one model generation become dead weight on the next. When migrating from Sonnet 4.5 / Opus 4.5 to **Opus 4.6**, improved native coherence eliminated "context anxiety" (prematurely wrapping up near perceived context limits), allowing Anthropic to **delete rigid sprint-decomposition loops and mandatory mid-run context resets**, while retaining the **Planner** (to prevent under-scoping) and moving the **Evaluator** to lighter or end-of-run checks on tasks within the model's comfort zone.

### 2.2 Context Engineering, Compaction & Multi-Window Stigmergy
- **Context Rot & Finite Attention Budget**: [*Effective Context Engineering for AI Agents*](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) reframes prompt design as dynamic **context engineering**: recall and reasoning degrade as token counts grow ("context rot"), even well below hard context limits. Production harnesses rely on four levers:
  1. **Just-in-Time (JIT) retrieval** via lightweight identifiers/paths rather than pre-stuffing entire files.
  2. **Tool-result clearing** to drop stale raw command outputs while preserving semantic conclusions.
  3. **Cache-aware compaction**, pinning immutable system prompts and tool definitions at token zero so summarization points do not needlessly invalidate prompt caches.
  4. **Subagent context isolation** so noisy exploratory searches stay out of the main thread.
- **Compaction Alone Fails on Multi-Hour Horizons**: [*Effective Harnesses for Long-Running Agents*](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) documents the "shift-work problem" across discrete context windows: without external structure, agents either one-shot too much and leave half-broken code or declare victory prematurely. Anthropic's two-role harness uses:
  - An **Initializer Agent** (first run only) to bootstrap the environment, init scripts, Git repo, and a structured JSON feature checklist (intentionally JSON rather than freeform Markdown because models are less likely to casually overwrite or delete structured test entries).
  - An incremental **Coding Agent** (subsequent runs) that reads Git history, `claude-progress.txt`, and the feature checklist, verifies baseline health via browser automation, implements *one* feature, verifies it end-to-end, commits cleanly, and updates handoff **Artifacts** for the next shift.

### 2.3 Multi-Agent Architectures & Adversarial Evaluation
- **GAN-Inspired Planner–Generator–Evaluator Loop**: Addressing the **self-evaluation trap** (models exhibit sunk-cost bias and praise their own broken output), [*Harness design for long-running application development*](https://www.anthropic.com/engineering/harness-design-long-running-apps) separates:
  1. **Planner**: Expands a 1–4 sentence brief into an ambitious product spec without brittle low-level micromanagement.
  2. **Generator**: Builds features iteratively against versioned **Artifacts** and Git commits.
  3. **Evaluator**: A skeptical QA agent with **zero access to the Generator's reasoning trace**, exercising the running app via **Playwright MCP** against an explicit rubric.
  - **Measured Cost/Quality Trade-Off**: On complex full-stack apps (e.g., retro game maker / browser DAW), a raw solo agent ran fast and cheap (~$9, ~20 min) but delivered broken/incomplete apps, whereas the full multi-agent harness cost $100–$200+ over hours but produced cohesive, working software.
- **Breadth-First Orchestrator-Workers**: In [*Building a multi-agent research system*](https://www.anthropic.com/engineering/multi-agent-research-system), a lead orchestrator fans out parallel subagents across isolated context windows to explore orthogonal hypotheses and compress findings back to the lead—excelling on parallelizable research while warning that multi-agent setups multiply token spend and struggle on tightly coupled, sequential coding edits where shared state is constant.

### 2.4 Claude Code Architecture: Sandboxing, Hooks, Auto Mode & Agent SDK
- **OS-Level Sandboxing & Its Explicit Boundary Caveat**: [*Making Claude Code safer with sandboxing*](https://www.anthropic.com/engineering/claude-code-sandboxing) and the [Claude Code Sandboxing Docs](https://code.claude.com/docs/en/sandboxing) detail OS-level isolation (`seatbelt` on macOS, `bubblewrap` on Linux, open-sourced as `@anthropic-ai/sandbox-runtime`) combining **filesystem isolation** (cwd + temp writes only) and **network isolation** (local proxy enforcing domain allowlists, preventing silent credential/SSH-key exfiltration). Internal telemetry showed sandboxing cut manual permission prompts by **84%**. Crucially, Anthropic documents that this OS sandbox wraps **shell commands** (`Bash`), while built-in file tools, web tools, hooks, and local MCP servers run outside that specific boundary—so high-risk or untrusted workloads require outer container/gVisor/VM **Runners** ([Sandbox Docs](https://code.claude.com/docs/en/sandbox)).
- **Auto Mode Classifiers vs. Approval Fatigue**: In [*How We Built Claude Code Auto Mode: A Safer Way to Skip Permissions*](https://www.anthropic.com/engineering/claude-code-auto-mode), Anthropic reports that human users rubber-stamp **~93%** of repetitive permission prompts. In a controlled study of 1,053 testers, their Auto Mode risk classifier blocked **89%** of dangerous commands versus only **13.6%** caught by fatigued humans, while Team/Enterprise users saw a **~25% increase** in shipped PRs.
- **Deterministic Hooks & Permission Precedence**: Claude Code exposes lifecycle hooks (`PreToolUse`, `PermissionRequest`, `SubagentStart`, etc.) executing shell commands, HTTP calls, or prompts ([Hooks Reference](https://code.claude.com/docs/en/hooks-reference); [Permissions Docs](https://code.claude.com/docs/en/permissions)). Permission evaluation follows a strict, deterministic precedence:
  `Hooks → Deny rules → Ask rules → Permission mode → Allow rules → Custom canUseTool callbacks`
  Because `PreToolUse` hooks run first—even under permissive/bypass modes—they provide enforceable, non-LLM-bypassable organizational guardrails.
- **Headless CLI, Subagents, Agent Teams & Claude Agent SDK**: Claude Code runs non-interactively via `-p` ([Headless Docs](https://code.claude.com/docs/en/headless)) or programmatically via the TypeScript/Python **Claude Agent SDK** ([*Building agents with the Claude Agent SDK*](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)), separating the session log, harness loop, and sandbox. Custom [Subagents](https://code.claude.com/docs/en/sub-agents) (`.claude/agents/`) run isolated tasks and return only final summaries, while experimental [Agent Teams](https://code.claude.com/docs/en/agent-teams) coordinate peer sessions via task lists and messaging.

### 2.5 Internal Anthropic Engineering Usage
Across Anthropic's internal teams ([*Claude Code Best Practices*](https://www.anthropic.com/research/claude-code-best-practices) and internal case studies), high-leverage practices include: maintaining concise repo `CLAUDE.md` files for rapid codebase onboarding; enforcing **test-driven development (TDD)** loops so verification anchors code generation; feeding live stack traces and dashboard screenshots during Kubernetes/infrastructure incident debugging; running automated `/security-review` passes in CI; and letting non-engineering teams (finance, product design, legal) author plain-text workflow specifications executed by Claude Code.

---

## 3. OpenAI: Stateless Agent Loops, Decoupled App Server & Agent-First Harness Engineering

OpenAI's 2026 Codex engineering trilogy—[*Unrolling the Codex agent loop*](https://openai.com/index/unrolling-the-codex-agent-loop), [*Unlocking the Codex harness: how we built the App Server*](https://openai.com/index/unlocking-the-codex-harness), and [*Harness engineering: leveraging Codex in an agent-first world*](https://openai.com/index/harness-engineering/)—provides an unusually candid blueprint of both the **inner-loop runtime** and **outer-loop repository engineering**.

### 3.1 Unrolling the Codex Agent Loop (Statelessness, Prompt Caching & Compaction)
In [*Unrolling the Codex agent loop*](https://openai.com/index/unrolling-the-codex-agent-loop) (Michael Bolin), OpenAI details how the Codex CLI drives the inner loop:
- **Stateless Responses API + Zero Data Retention (ZDR)**: Codex intentionally avoids server-side stateful chaining (`previous_response_id`), instead resubmitting the full accumulated (or compacted) conversation state on every turn. This preserves statelessness and guarantees compatibility with enterprise **Zero Data Retention (ZDR)** policies, passing opaque `encrypted_content` items back to preserve chain-of-thought reasoning without server-side retention.
- **Exact-Prefix Prompt Caching Discipline**: Prompt caching requires exact prefix matches; mutating tool ordering, dynamically injecting MCP tool definitions mid-run, or altering early environment blocks triggers catastrophic cache misses in multi-turn coding loops. Stable static prefixes (system instructions + fixed tool schemas) are therefore a hard inner-loop architectural invariant.
- **Opaque `/responses/compact` Endpoint**: When context nears capacity, Codex invokes `/responses/compact`, replacing verbose intermediate assistant turns, raw tool calls, and bulky shell outputs with a single compressed, encrypted compaction item while **preserving original user messages verbatim**.

### 3.2 Unlocking the Codex Harness: The App Server Protocol
In [*Unlocking the Codex harness: how we built the App Server*](https://openai.com/index/unlocking-the-codex-harness) (Celia Chen), OpenAI explains how they extracted the core Rust Codex harness into a reusable, long-lived **App Server** powering the CLI, IDE extensions, desktop apps, and web clients simultaneously:
- **Bidirectional JSON-RPC over `stdio`**: Clients communicate with the App Server via structured bidirectional JSON-RPC (over `stdio` or HTTP streams), cleanly separating UI rendering from harness execution.
- **Three Canonical Protocol Primitives**:
  1. `Thread`: A persistent, isolated conversation container supporting `start`, `resume`, and `fork`.
  2. `Turn`: A discrete unit of agent work driven by a user prompt through potentially many hidden tool-call round-trips.
  3. `Item`: Atomic typed I/O units with explicit lifecycles (user messages, text deltas, tool calls, command executions, file edits/diffs).
- **Server-Initiated Approval Pauses**: Because JSON-RPC is bidirectional, when a tool call requires authorization, the App Server proactively sends an approval request to the client, **pauses the `Turn`**, displays the diff/command in the client surface, and resumes cleanly upon client response.
- **Clean Separation of App Server vs. MCP**: OpenAI uses **JSON-RPC App Server** for *client-to-harness lifecycle & streaming control*, while confining **MCP** to its strength: connecting the harness to *external tools and data sources* (GitHub, Linear, Sentry, Chrome DevTools).

### 3.3 Harness Engineering in an Agent-First World
In [*Harness engineering: leveraging Codex in an agent-first world*](https://openai.com/index/harness-engineering/) (Ryan Lopopolo), OpenAI documents a 5-month experiment in which a small engineering team built and shipped a real internal/alpha product (~1M LOC, ~1,500 PRs, averaging **3.5 PRs per engineer per day**) with **zero manually written code** ("Humans steer. Agents execute"):
1. **Maps, Not Manuals (`AGENTS.md`)**: A monolithic 1,000-line `AGENTS.md` failed—it rotted, crowded out task context, and could not be verified. OpenAI replaced it with a **~100-line `AGENTS.md` table of contents** pointing to structured, versioned documentation in `docs/` that is mechanically checked for staleness (doc-gardening agents).
2. **Mechanical Architecture & "Taste Invariants"**: Rather than correcting style or layering violations repeatedly in human PR reviews, engineers encode architectural boundaries (strict layered dependency rules, naming/logging/schema invariants) as **custom linters and structural tests**. Crucially, linter error messages are written as **remediation instructions for the agent**, turning every failed check into automated coaching.
3. **Application & Observability Legibility**: Every git worktree can boot the application and an ephemeral local observability stack—exposing UI state via **Chrome DevTools MCP** and structured logs/metrics/traces via **LogQL / PromQL**—so Codex can reproduce bugs, verify fixes, and inspect runtime behavior autonomously without human copy-pasting.
4. **Agent-to-Agent Review ("Ralph Wiggum Loop")**: Codex runs iterative self-verification and requests peer agent reviews until automated checks and agent reviewers pass before surfacing a PR to humans.
5. **Continuous "Garbage Collection" Against Entropy**: High-throughput agent codebases accumulate architectural drift faster than "cleanup Fridays" can fix. OpenAI runs scheduled background Codex jobs that grade module quality and open tiny, targeted refactoring PRs reviewable in under a minute and quickly automerged.
6. **Inversion of Merge Philosophy**: In a high-throughput agent workflow, **corrections are cheap and waiting is expensive**. OpenAI adopted short-lived PRs and minimal blocking merge gates, preferring rapid follow-up fix runs over lengthy human review queues.

### 3.4 Sandboxing, Enterprise Governance & Multi-Agent Execution
Per the [OpenAI Codex Documentation](https://developers.openai.com/codex/):
- **OS-Native Process Sandboxing Over Mandatory Containers**: Locally, Codex enforces workspace write boundaries and default-off network access via OS-native primitives (macOS `seatbelt`, Linux `Landlock`/`seccomp`, Windows native process isolation) explicitly because Docker containers break host-native toolchains (e.g., macOS Xcode / iOS simulators). A standalone `codex sandbox` utility extends the same constraints to arbitrary developer tools and MCP servers.
- **Enterprise Policy & OpenTelemetry**: Administrators lock down sandboxing and approval rules via non-overridable cloud/managed `requirements.toml` and **Starlark** policy rules, while exporting prompts, approval decisions, MCP calls, and network proxy verdicts to SIEMs via **OpenTelemetry (`otel`)**.
- **Native Multi-Agent & Managed Agents API**: Newer Codex releases support parallel root-to-subagent delegation for concurrent exploration/testing, alongside a managed **Agents API** exposing OpenAI's harness (state, compaction, recovery) over custom application tools.

---

## 4. Cross-Lab Architecture Matrix

| Dimension | Warp (ADE / Oz / Factories) | Anthropic (Claude Code / Agent SDK) | OpenAI (Codex / App Server / Harness Eng.) |
|---|---|---|---|
| **Primary Harness Posture** | **Multi-harness control plane** (`factory.yaml`, Oz, ADE) orchestrating Warp Agent, Claude Code, Codex | **Minimal, assumption-pruned harness**; SDK library + CLI; delete scaffolding as models improve | **Decoupled runtime (`App Server`) + heavy repo-embedded harness** (linters, docs, observability) |
| **Client–Harness Protocol** | ADE UI + `oz` CLI/SDK + cloud API + Warp Agent CLI | CLI (`-p` / stream) + Python/TS **Claude Agent SDK** | Bidirectional **JSON-RPC over `stdio`/HTTP** (`Thread` / `Turn` / `Item`) |
| **Context Strategy** | Narrow per-role context lanes, codebase indexing, multi-repo mount, `WARP.md`/`AGENTS.md`, cross-harness memory | Cache-aware prefix pinning, JIT retrieval, tool-result clearing, compaction + fresh-context **Artifact** handoffs (`claude-progress.txt`, JSON specs) | Stateless full-history resubmission (ZDR), strict prefix-cache stability, `/responses/compact` opaque compaction, ~100-line `AGENTS.md` "map" → `docs/` |
| **Multi-Agent Pattern** | `Foreman` + specialized child workers (triage, spec, builder, reviewer); cross-harness adversarial review | Orchestrator-worker (research); GAN-inspired **Planner–Generator–Evaluator**; `.claude/agents/` Subagents & Agent Teams | Root-to-subagent parallel delegation; agent-to-agent PR review loops ("Ralph Wiggum"); scheduled background GC agents |
| **Verification Back-Pressure** | Adversarial reviewer agent + headless `Xvfb`/Chrome DevTools UI runs + visual PR proof + Factory Benchmarks | Automated tests/TDD + isolated **Playwright MCP** Evaluator with zero access to generator trace | Custom architectural linters (agent-coaching errors) + per-worktree Chrome DevTools MCP + ephemeral LogQL/PromQL observability |
| **Runner / Sandbox Model** | Ephemeral cloud containers (Namespace/Docker), sidecar tooling, short-lived user-scoped GitHub tokens; local profiles + denylists | OS-native `seatbelt`/`bubblewrap` for shell commands (84% prompt cut) + outer containers/VMs recommended for full isolation | OS-native `seatbelt`/`Landlock`/Windows isolation (preserving host toolchains like Xcode) + `codex sandbox` + cloud containers |
| **Permission & Approval Model** | Agent Profiles + Admin command denylists (always override) | Strict precedence: `Hooks → Deny → Ask → Mode → Allow → callback`; Auto Mode safety classifier (89% block rate) | Approval policies (`on-request`, trust tiers) via JSON-RPC bidirectional pause + Starlark `requirements.toml` enterprise policies |
| **Human Review Bottleneck** | Adversarial pre-review + visual proof **Artifacts** + `/merge-risk` triage tiers + batched inline diff comments | Evaluator catches functional bugs before human; Auto Mode cuts inline approval fatigue (+25% PRs) | Low-blocking merge gates ("corrections cheap, waiting expensive") + agent-to-agent review + 1-min background GC PRs |
| **Observability & Self-Improvement** | Factory Benchmarks & trace scorers auto-opening PRs to refine skills/routing (63–75% cost reduction) | Session logs + Agent SDK modular hooks; manual harness pruning across model upgrades | OpenTelemetry (`otel`) SIEM exports + doc-gardening & continuous GC agents remediating entropy |

---

## 5. Deep Convergences: What All Three Labs Independently Arrived At

Despite different products and monetization models, Warp, Anthropic, and OpenAI converged on **seven non-negotiable engineering principles**—each directly reinforcing our design in `GLOSSARY.md`:

1. **The Harness Dominates Raw Model Choice**: All three treat agent reliability as a systems engineering problem ($\text{System} = \text{Model} + \text{Harness}$). Tool ergonomics, environment legibility, and verification loops routinely swing outcomes more than switching frontier models.
2. **Externalized, Structured Artifacts Beat Monolithic Chat State**: Long-horizon reliability requires pushing durable state out of the LLM context window into versioned files, Git commits, structured specs/checklists, and typed handoff **Artifacts**—our exact **Phase** + **Artifact** + **Run State** separation.
3. **Repository Context Must Be a Concise Map, Not a Bloated Manual**: Both OpenAI (~100-line `AGENTS.md` → `docs/`) and Anthropic (JIT retrieval, concise `CLAUDE.md`) warn that giant upfront instruction dumps cause context rot and go stale. Warp likewise combines compact `AGENTS.md`/`WARP.md` rules with indexed on-demand lookup.
4. **Agents Cannot Reliably Grade Their Own Work**: Warp's adversarial cross-model reviewer, Anthropic's trace-isolated Playwright Evaluator, and OpenAI's agent-to-agent review loop all reject single-context self-review due to sunk-cost bias. Independent verification **Phases** (ideally with separate **Executors** or fresh context) are mandatory.
5. **End-to-End Runtime Verification Back-Pressure Replaces "Looks Good to Me"**: Static unit tests are necessary but insufficient. All three wire agents into real execution feedback—headless browsers (`Playwright MCP`, `Chrome DevTools MCP`, `Xvfb`), live logs/metrics (`LogQL`/`PromQL`), and custom linters whose error messages coach the agent toward compliance.
6. **Manual Per-Turn Human Approvals Fail at Scale**: Anthropic's 93% rubber-stamping metric, Warp's `/merge-risk` + Admin denylists, and OpenAI's Starlark `requirements.toml` + low-blocking merges all point to the same conclusion: **move enforcement from fatiguing inline human prompts into deterministic sandboxes, pre-tool hooks, and tiered Gates.**
7. **Prompt-Cache Prefix Stability Is a First-Class Inner-Loop Invariant**: Both Anthropic and OpenAI explicitly highlight that mutating system prompts, tool ordering, or dynamic MCP schemas mid-loop silently destroys prompt caching and multiplies token cost and latency—an essential requirement for our **Built-in Harness**.

---

## 6. Sharpest Disagreements & Architectural Trade-Offs

Where the three labs disagree is even more valuable for our architecture, because each tension marks a genuine design fork:

### 6.1 Thin / Evaporating Harness vs. Rich Full-SDLC Control Plane
- **Anthropic's thesis**: Every harness component encodes an assumption about model limitations; build thin, modular harnesses and aggressively delete scaffolding (like sprint loops) as models advance.
- **Warp's thesis**: Teams need a rich, multi-harness, declarative control plane (`factory.yaml`, work items, benchmarks, cross-harness memory, scorers) because enterprise SDLC orchestration, governance, and cost routing remain hard even with perfect models.
- **OpenAI's thesis**: Keep the *runtime* harness clean and uniform (`App Server`), but invest heavily in *repository-embedded* harness infrastructure (custom architectural linters, doc-gardening, per-worktree observability stacks).
- **Implication for `plinth`**: Separate **durable outer-loop control-plane concerns** (policies, budgets, **Run State**, **Gates**, **Artifacts**, **Runner** isolation—which do *not* evaporate as models improve) from **model-compensating Phase scaffolding** (which should remain declarative in **Workflow** YAML so users can simplify or swap it per model without rewriting the **Orchestrator**).

### 6.2 In-Session Context Compaction vs. Fresh-Context Artifact Handoffs
- **OpenAI & Anthropic (Opus 4.6)**: Lean harder on native/API compaction (`/responses/compact`, cache-aware compaction) to preserve continuity inside long turns without jarring resets—especially now that frontier models exhibit less context anxiety.
- **Anthropic (Long-Running Harnesses) & Warp**: Favor fresh context windows per bounded **Phase** or role (Initializer/Coding/Evaluator, Foreman/Builder/Reviewer), communicating exclusively through explicit files/Git **Artifacts** to guarantee zero context contamination and clean separation of concerns.
- **Implication**: Support **fresh context per Phase by default** (matching `GLOSSARY.md` and enabling heterogeneous **Executors** across phases), while allowing **explicit session resumption + compaction** within a single long-running **Phase** (both inside our **Built-in Harness** and via native resume/compact flags in **Subscription Harness Adapters**).

### 6.3 Single-Thread Execution vs. Parallel Subagents / Orchestrator-Workers
- **When subagents win**: Breadth-first exploration, parallel independent modules, and adversarial verification (Anthropic's research system & GAN Evaluator; Warp's Foreman/workers; OpenAI's parallel test/exploration delegation).
- **When subagents hurt**: Tightly coupled sequential code edits where coordination/message-passing overhead burns tokens (Anthropic's cost jump from ~$9 solo to $100–$200+ multi-agent; Warp's scorers explicitly catching chatty no-op subagent loops).
- **Implication**: Make fan-out/fan-in and adversarial review **explicit, budget-capped Workflow constructs** rather than letting an inner-loop **Executor** recursively spawn unbounded subagents invisibly.

### 6.4 OS-Native Process Sandboxing vs. Ephemeral Containers / VMs
- **OpenAI & Anthropic (local CLI)**: Prefer OS-native sandboxing (`seatbelt`, `bubblewrap`/`Landlock`, Windows native isolation) for low latency and compatibility with host toolchains (Xcode, iOS simulators, local dev services). However, Anthropic explicitly warns that shell-only OS sandboxes leave built-in file tools, hooks, and local MCP servers outside the boundary.
- **Warp (Oz/Factories) & Anthropic (production advice)**: Favor ephemeral cloud containers/VMs (Namespace/Docker/gVisor) with injected short-lived credentials and `Xvfb` for true blast-radius containment and unattended execution.
- **Implication**: Our **Runner** abstraction must be genuinely tiered—supporting **local git worktree + OS sandbox** (fast dev loop, host toolchains) *and* **container/VM Runners** (strict network/FS isolation for autonomous or untrusted **Phases**), while never mistaking a bash-only sandbox for complete **Executor** isolation.

### 6.5 Human Review Bottleneck: Fast Auto-Merge + GC vs. Tiered Risk-Scored Gates
- **OpenAI's bet**: Minimize blocking human merge gates ("corrections are cheap, waiting is expensive"), leaning on automated linters, agent-to-agent review, and continuous background garbage-collection PRs to control entropy.
- **Warp's bet**: Keep humans in control of high-risk merges, but compress human review time by running adversarial cross-model review first, attaching visual/browser proof **Artifacts**, and triaging PRs via `/merge-risk` scoring.
- **Anthropic's bet**: Replace fatiguing low-level human approvals with deterministic `PreToolUse` hooks + trained Auto Mode risk classifiers, reserving human attention for architectural steering and high-stakes decisions.
- **Implication**: **Gates** in `plinth` should not be binary "always pause for human" vs. "YOLO." They should be **policy-configurable** (deterministic verification checks → optional adversarial reviewer **Phase** → risk-tiered human approval **Gate** with compact proof **Artifacts**).

### 6.6 Adapter Integration Protocol: Bidirectional JSON-RPC vs. Embedded SDK vs. Headless CLI
- **OpenAI**: Exposes a first-class bidirectional JSON-RPC **App Server** (`Thread`/`Turn`/`Item`) with native streaming and pause/resume approval hooks.
- **Anthropic**: Exposes both headless CLI (`claude -p`) and programmatic **Claude Agent SDK** (Python/TS) with hook callbacks (`PreToolUse`, `canUseTool`).
- **Warp**: Treats external harnesses (Claude Code, Codex, Warp Agent) as pluggable backends behind a unified cloud/local control plane.
- **Implication**: Our **Subscription Harness Adapter** interface should normalize around a common event/lifecycle contract (start/resume/cancel, structured streaming events, explicit **Artifact** handoff, normalized token/cost telemetry, and deterministic policy/approval interception) while speaking each vendor's highest-fidelity official interface (e.g., Codex App Server JSON-RPC, Claude Agent SDK / headless JSON stream) rather than fragile terminal scraping.

---

## 7. Surfaced Architectural Questions for Downstream Grilling Tickets (#7, #8, #9)

These concrete questions emerged directly from comparing the three labs and should feed into downstream design grilling:

1. **Adapter Fidelity vs. Least-Common-Denominator Contract (Ticket #7 / Executor & Adapter Design)**:
   - Should our **Subscription Harness Adapter** contract expose bidirectional mid-**Phase** approval interception (like Codex App Server JSON-RPC and Claude Agent SDK `canUseTool`/`PreToolUse` hooks), or enforce security strictly at the **Runner** sandbox + pre/post-**Phase** **Gate** boundary so adapters remain simple and uniform across CLIs that lack bidirectional hooks?
2. **Built-in Harness Scope & Prefix-Cache Invariance (Ticket #7 / #8)**:
   - How thin should our **Built-in Harness** stay (Anthropic's assumption-pruning principle), and what minimal invariants must be built in from day one? Specifically: immutable prefix ordering for prompt caching, tool-result clearing, optional compaction vs. hard **Phase** boundaries, and deterministic budget/tool policy enforcement outside the LLM.
3. **Adversarial Verification & Budget Economics (Ticket #8 / Workflow & Gate Design)**:
   - Anthropic's GAN Evaluator and Warp's cross-harness reviewer prove that independent verification dramatically improves quality—but can 10x–20x token cost ($9 → $100–$200+). How should **Workflow** definitions express **risk-tiered verification** (e.g., lightweight deterministic lint/test **Gate** for low-risk tasks vs. fresh-context cross-**Executor** adversarial review + browser/proof **Artifact** **Gate** for high-risk tasks) with hard per-**Phase** and per-**Run** budget caps?
4. **Sandbox Coverage Gap for Built-in Tools & MCP Servers (Ticket #9 / Security & Runner Design)**:
   - Anthropic explicitly notes that OS-level bash sandboxes do *not* confine file tools, web tools, hooks, or local MCP servers. For our local-first **Runner** tiers, how do we close that gap on macOS/Linux without breaking local host toolchains (OpenAI's Xcode/simulator argument)—e.g., wrapping the *entire* **Executor** + local MCP subprocess tree in a sandbox profile or container, vs. tiered local-worktree vs. container **Runners**?
5. **Human Alignment UX & Anti-Fatigue Gate Design (Ticket #8 / #9)**:
   - Given Anthropic's 93% rubber-stamping data and Warp's proof-**Artifact** model, what is the exact **Artifact** contract surfaced at a human **Gate** (e.g., concise diff summary, automated verification results, merge-risk score, visual/runtime proof, batched inline feedback) so human review remains high-signal and low-friction?
6. **Entropy Control & Self-Improvement Loops (Future / Post-MVP Grilling)**:
   - Both OpenAI (background GC & doc-gardening agents) and Warp (Factory Benchmarks scoring historical runs to refine skills/routing) treat harness maintenance as a continuous loop. Should `plinth` capture structured **Run State** / OpenTelemetry traces from v1 specifically to enable offline evals (e.g., Inspect AI) and cost/quality routing benchmarks across **Executors**?

---

## 8. Primary Source Index

### Warp
- [Introducing Warp 2.0: Reimagining coding with the Agentic Development Environment](https://www.warp.dev/blog/introducing-warp-2-0-reimagining-coding-with-the-agentic-development-environment)
- [How Warp Works](https://www.warp.dev/blog/how-warp-works)
- [How we scored #1 on Terminal-Bench (52%)](https://www.warp.dev/blog/how-we-scored-1-on-terminal-bench-52)
- [Warp scores 71% on SWE-bench Verified](https://www.warp.dev/blog/warp-scores-71-on-swe-bench-verified)
- [Introducing Oz: the orchestration platform for cloud agents](https://www.warp.dev/blog/introducing-oz-the-orchestration-platform-for-cloud-agents)
- [A single pane of glass for managing all of your cloud agents](https://www.warp.dev/blog/a-single-pane-of-glass-for-managing-all-of-your-cloud-agents)
- [Introducing Warp Factories](https://www.warp.dev/blog/introducing-warp-factories)
- [Addressing the code review bottleneck](https://www.warp.dev/blog/addressing-the-code-review-bottleneck)
- [How to build a cloud software factory - self-improving code review](https://www.warp.dev/blog/how-to-build-a-cloud-software-factory-self-improving-code-review)
- [Warp Documentation (Rules, Autonomy, Oz, Factories, Sandboxes)](https://docs.warp.dev)

### Anthropic
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [Claude Code: Best practices for agentic coding](https://www.anthropic.com/research/claude-code-best-practices)
- [Building a multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Building agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [Making Claude Code safer with sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)
- [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [How We Built Claude Code Auto Mode: A Safer Way to Skip Permissions](https://www.anthropic.com/engineering/claude-code-auto-mode)
- [Claude Code Docs — Subagents](https://code.claude.com/docs/en/sub-agents), [Hooks Reference](https://code.claude.com/docs/en/hooks-reference), [Permissions](https://code.claude.com/docs/en/permissions), [Sandbox](https://code.claude.com/docs/en/sandbox), [Sandboxing](https://code.claude.com/docs/en/sandboxing), [Headless / Programmatic](https://code.claude.com/docs/en/headless), [Agent Teams](https://code.claude.com/docs/en/agent-teams)

### OpenAI
- [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop)
- [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness)
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [OpenAI Codex Developer Documentation (Sandbox, Security, Multi-Agent, AGENTS.md)](https://developers.openai.com/codex/)
