# Plinth

An open-source, cloud-first (local-capable), general-purpose always-on agent factory, declarative workflow orchestrator, and minimal coding/execution harness supporting BYOK open-weight/frontier model APIs and sanctioned BYOS subscriptions with deterministic security, privacy, and budget controls.

## Language

**Control Plane**:
The durable, cloud-first always-on coordination service that hosts the **Event Inbox**, **Timers**, **Memory**, **Deferred Approvals**, **Outbox**, and **Orchestrator**, dispatching work to **Runners** while sleeping **Agents** consume zero tokens.
_Avoid_: Server, monolith, master bot

**Agent**:
A persistent, sleeping-by-default autonomous entity configured with triggers, **Memory**, **Capability Profiles**, and policy bounds that wakes into discrete **Runs** upon receiving an event or **Timer**.
_Avoid_: Session, chat thread, worker

**Event Inbox**:
The durable queue of inbound webhooks, **Timer** firings, manual triggers, and system notifications waiting to wake an **Agent** or resume a **Run**.
_Avoid_: Webhook listener, message bus

**Timer**:
A durable one-shot deadline or recurring schedule registered by an **Agent** or **Workflow** that enqueues a wake event into the **Event Inbox**.
_Avoid_: Sleep loop, polling cron

**Memory**:
Persistent structured state and knowledge files retained across wake-and-sleep cycles outside individual execution transcripts.
_Avoid_: Context window, transcript

**Deferred Approval**:
A policy-triggered pause that serializes a pending sensitive action and **Run State**, emits a notification via the **Outbox**, and suspends execution at zero token cost until a human resolves the **Gate**.
_Avoid_: Blocking prompt, modal dialog

**Outbox**:
The durable, rate-paced outbound channel that bundles updates, **Artifacts**, and **Deferred Approval** requests to the Control Plane UI, CLI, or pluggable notifier integrations.
_Avoid_: Streaming log, raw stdout

**Orchestrator**:
The declarative outer-loop engine that executes a **Workflow**, persists **Run State**, enforces policies and budgets, and dispatches **Phases** to configured **Executors**.
_Avoid_: Master prompt, chat loop

**Workflow**:
A version-controlled declarative specification (YAML or JSON) defining **Phases**, explicit **Artifact** visibility, **Gates**, **Executor** routing, and forward/backward transition rules.
_Avoid_: Prompt chain, script

**Phase**:
A bounded stage within a **Workflow** executed by an **Executor** in a fresh (or explicitly resumed) context window with a minimal instruction budget.
_Avoid_: Chat, mega-prompt

**Artifact**:
A versioned file (Markdown or structured JSON) produced by a **Phase** or **Run** and selectively passed into downstream **Phases** or surfaced at a **Gate**.
_Avoid_: Transcript, chat log

**Gate**:
A checkpoint between **Phases** (or around a **Deferred Approval**) that pauses a **Run** for human alignment/approval or deterministic verification before advancing.
_Avoid_: Blocker, manual step

**Run**:
A single bounded execution of an **Agent** wake or **Workflow**, tracked by its **Run State** and scoped **Artifacts**.
_Avoid_: Session, thread

**Run State**:
The crash-resilient, machine-readable record of a **Run**'s active **Phase**, phase statuses, session references, feedback history, and budget usage.
_Avoid_: Memory, context window

**Executor**:
A pluggable backend capable of running a single **Phase** or **Agent** turn—either a **Subscription Harness Adapter** or the **Built-in Harness** backed by direct model APIs.
_Avoid_: Provider, model, runner

**Subscription Harness Adapter**:
An **Executor** that drives a user's existing, officially authenticated coding-agent subscription/CLI (such as Claude Code, Codex, or ACP agents) via strictly sanctioned interfaces inside an isolated session.
_Avoid_: Scraper, token wrapper

**Built-in Harness**:
Plinth's own Freehand-minimal inner-loop runtime (minimal tool loop, agent-managed memory, performance meter, policy hooks, and cost accounting) used as an **Executor** for BYOK and open-weight model APIs.
_Avoid_: Orchestrator, raw API call

**Capability Profile**:
An opt-in, model-scoped declaration of tools, skills, MCP servers, and structured guardrails layered onto the **Built-in Harness** when a task or weaker model needs explicit affordances beyond the minimal default.
_Avoid_: Hard-coded scaffolding, system mega-prompt

**Inference Gateway**:
The provider-neutral model-routing boundary carrying stage, task, budget, and privacy metadata so **Built-in Harness** calls can route dynamically across open-weight endpoints, OpenRouter, or Switchyard-compatible routers.
_Avoid_: Raw SDK call, hardcoded model string

**Runner**:
The pluggable execution sandbox (scale-to-zero cloud microVM/container, OS-native local sandbox, or remote host) in which an **Executor** executes tools with deny-by-default egress and credential proxying.
_Avoid_: Host, machine

**Self-Improvement Memory (SIM)**:
The provenance-tagged ledger of execution traces, failure diagnoses, and candidate harness/profile adjustments recorded across **Runs** so offline self-improvement loops can evaluate and promote changes safely without overfitting to a single model.
_Avoid_: Unaudited auto-mutation, prompt drift
