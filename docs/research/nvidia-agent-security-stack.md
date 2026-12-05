# NVIDIA Open-Source-First Agent Security, Sandboxing, and Guardrails Stack

**Imported Research Baseline:** prior ticket #15 (`wayfinder:research`)  
**Scope:** Primary-source investigation of NVIDIA's open-source-first agentic security, sandboxing, guardrails, orchestration, evaluation, and open-weight model ecosystem, evaluated against `plinth` constraints (local-first, low-latency, budget-conscious, zero third-party telemetry, macOS Apple Silicon + Linux without datacenter GPUs).

---

## Executive Summary

NVIDIA's 2025–2026 open-source agent stack has converged on a clear architectural thesis: **move security enforcement out of the LLM and into OS/kernel and out-of-process proxy boundaries, keep model-based guardrails optional and decoupled, and decompose monolithic agent frameworks into composable, multi-language primitives.** Three late-2026 shifts are critical to capture before making architectural bets:

1. **Sandboxing & Policy Runtime (`OpenShell` vs. `NemoClaw`):** **OpenShell** (Apache-2.0, Rust core, donated to CNCF Sandbox under `ai-openshell/openshell`) is a credible, production-oriented **Runner** substrate combining dual-container isolation (`openshell-sandbox` + `openshell-supervisor`), Linux Landlock LSM + seccomp-BPF + `netns`, declarative `version: 1` YAML policies (migrating from OPA/Rego toward formally verifiable **Cedar**), and an out-of-process `https://inference.local` privacy/credential-brokering proxy. **NemoClaw** (`NVIDIA/NemoClaw`) is an alpha-stage reference wrapper around OpenShell tuned for OpenClaw-style onboarding—useful as a policy blueprint reference, not a v1 dependency.
2. **Guardrails & Security Testing (`NeMo Guardrails` & `Garak`):** Starting in `v0.25.0`, **NeMo Guardrails** (`NVIDIA-NeMo/Guardrails`) **deprecated `LLMRails`, Colang 1.0, and Colang 2.x** (planned removal `v0.27.0+`) in favor of the lightweight, non-Colang **`IORails`** engine with `tool_call`/`tool_result` rails and a local **`hooks_server`**. On developer laptops without datacenter GPUs, **deterministic policy enforcement + regex/entropy secret scrubbing + optional tiny classifiers** (`NemoGuard-JailbreakDetect` Random Forest or `gliner-PII`) are viable; 4B–8B generative safety models add prohibitive latency/RAM contention on the hot path. **Garak** (`NVIDIA/garak`) complements (does not replace) our repo-template **Inspect AI** evals as an offline/CI adversarial red-teaming scanner.
3. **Orchestration & Local Models (`NeMo Agent Toolkit` EOL -> `Relay`/`Fabric`/`Helix`, plus `Nemotron-3`):** **NeMo Agent Toolkit** (`NVIDIA/NeMo-Agent-Toolkit`, formerly AgentIQ) was **officially deprecated in October 2026** (EOL end of 2026) and split into three Apache-2.0 successors: **`NeMo-Relay`** (Rust-core LLM/tool interception & telemetry), **`NeMo-Fabric`** (unified adapter layer for coding harnesses like Claude Code and OpenHands), and **`nemo-helix`** (evaluation/hardening control plane + NeMo Studio UI). For local/budget inference, **Nemotron-3** hybrid Mamba-2 + Transformer MoE models (`Nano-4B`, `Nano-30B-A3B`, `Super-120B-A12B`) run cleanly via GGUF (`Ollama`/`llama.cpp`) or cheap API aggregators (`OpenRouter`), whereas **NVIDIA NIM** containers are CUDA/datacenter-bound and should be skipped in v1.

---

## 1. Agent Sandboxing & Runtime Policy Enforcement

### 1.1 NVIDIA AI Red Team Threat Model & Mandatory Controls

NVIDIA's AI Red Team published prescriptive baseline guidance in [*Practical Security Guidance for Sandboxing Agentic Workflows and Managing Execution Risk*](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/). Its threat model centers on **indirect prompt injection** embedded in untrusted codebases, PRs, git histories, config files (`.cursorrules`, `CLAUDE.md`, `AGENTS.md`), and MCP tool responses—combined with **approval habituation**, where developers reflexively approve risky agent actions.

NVIDIA separates OS-enforced **Mandatory Controls** from defense-in-depth **Recommended Controls**:

| Tier | Control | Direct Mapping to `plinth` |
| :--- | :--- | :--- |
| **Mandatory** | **Deny-by-default outbound network egress** (tight proxy/IP/port allowlist + trusted DNS) | Enforced by **Runner** per **Phase**; blocks `.env`/SSH exfiltration and reverse shells |
| **Mandatory** | **Block file writes outside the active workspace** (especially `~/.zshrc`, `~/.gitconfig`, `~/.local/bin`) | Enforced by **Runner** (worktree/container mount + OS sandbox) |
| **Mandatory** | **Unconditionally protect agent configuration & hook files** (`.cursorrules`, `CLAUDE.md`, MCP configs, harness policies) | **Orchestrator** mounts policy, **Workflow**, and **Run State** files read-only inside the **Runner** |
| **Recommended** | **Block reads outside the workspace** | Prevents opportunistic credential/key harvesting (`~/.ssh`, `~/.aws`, `~/.claude`) |
| **Recommended** | **Strong kernel/VM isolation** (microVMs or hardened containers, not shared host process) | Tiered **Runner** ladder: OS sandbox (Seatbelt/Landlock) -> container -> OpenShell/microVM |
| **Recommended** | **Out-of-process secret injection & short-lived scoped tokens** | **Orchestrator** / gateway holds API keys; never injected as raw env vars inside untrusted **Runner** |
| **Recommended** | **Human-in-the-loop approval on policy violations** | Maps directly to **Gate** transitions when an **Executor** hits a policy boundary |

### 1.2 NVIDIA OpenShell (`ai-openshell/openshell`)

**OpenShell** (originally `NVIDIA/OpenShell`, contributed to the CNCF as a Sandbox project at [github.com/ai-openshell/openshell](https://github.com/ai-openshell/openshell); official docs at [docs.nvidia.com/openshell/latest/](https://docs.nvidia.com/openshell/latest/)) is an **Apache-2.0**, **Rust-based** secure agent runtime and policy engine built specifically to isolate autonomous coding and shell agents—including unmodified CLIs like Claude Code, Codex, and OpenCode (`openshell sandbox create -- claude`).

#### Architecture & Kernel Isolation
OpenShell enforces security **entirely outside the agent process** using a split control/data plane:

1. **Dual-Container Per-Sandbox Layout** (via Docker/Podman drivers using Rust `bollard`, or Kubernetes SIG Apps `agents.x-k8s.io` Agent Sandbox CRDs):
   - **`openshell-sandbox` (Untrusted Workload Container):** Runs as PID 1 for the agent process tree, non-root, with all Linux capabilities dropped.
   - **`openshell-supervisor` (Trusted Companion Container):** Runs out-of-process beside the sandbox to evaluate L7 policies, broker credentials, mediate TLS/CONNECT traffic, and manage gateway sessions.
   - **Mediated Channel:** Sandbox and supervisor communicate over an authenticated **HTTP/2 + mTLS + scoped JWT** channel carrying multiplexed streams.
2. **Kernel-Level Enforcement (Defense in Depth):**
   - **Landlock LSM:** Enforces granular filesystem read-only / read-write boundaries at the syscall layer inside the kernel, independent of container bind mounts.
   - **seccomp-BPF & seccomp User Notification:** Blocks dangerous syscalls (`ptrace`, `mount`, `bpf`, privilege escalation) and enables dynamic auditing/staging of mediated operations.
   - **Network Namespaces (`netns`) + L7 CONNECT Proxy:** Zero default outbound network connectivity. Outbound sockets are routed through the supervisor's L7 proxy, which attributes requests to specific **calling binaries** (resolved via `/proc/{pid}/exe`) and enforces host, port, protocol, HTTP method, and path rules.
3. **Declarative Policy Schema (`version: 1`) & Policy Engine Evolution:**
   - OpenShell policies split cleanly into **startup-locked (static)** kernel rules and **hot-reloadable (dynamic)** network rules (`openshell policy set` / `openshell policy update`):

```yaml
version: 1

filesystem_policy:          # Static (startup-locked via Landlock LSM)
  include_workdir: true
  read_only: [/usr, /lib, /proc, /app, /etc]
  read_write: [/tmp, /sandbox, /dev/null, /dev/pts]

landlock:                   # Static (e.g., best_effort fallback)
  compatibility: best_effort

process:                    # Static (unprivileged UID/GID)
  user: sandbox
  group: sandbox

network_policies:           # Dynamic (hot-reloadable without restart)
  github_api:
    name: github-api-readonly
    endpoints:
      - host: api.github.com
        port: 443
        protocol: rest
        enforcement: enforce
        access: read-only
    binaries:
      - path: /usr/bin/curl

network_middlewares:        # Dynamic (ordered inspection/transform proxies)
```

   - **OPA/Rego -> Cedar Formal Verification:** OpenShell historically evaluated rules with an embedded **OPA/Rego** engine, and has introduced **Cedar** (`.cedar`) policy support. Because Rego is not fully decidable, migrating toward AWS's Cedar enables automated **SMT-solver formal verification**—allowing OpenShell to mathematically prove whether a proposed dynamic policy change strictly expands privileges (subsumption checks) before applying it.

4. **Out-of-Process Privacy Router & Credential Brokering (`https://inference.local`):**
   - Inside the sandbox, agents hold **zero real API keys** (only opaque placeholders or `openshell:resolve:env:...` markers) and point model calls at `https://inference.local` (port `443`, `/v1`).
   - The host-side **Privacy Router** intercepts requests, **strips caller-supplied `Authorization` headers**, enforces a per-provider **header allowlist** (e.g., `anthropic-version`, `openai-organization`, `x-model-id`), verifies the calling binary and target endpoint, and injects real credentials from the gateway store only on allowed routes.
   - Mismatched attempts return **HTTP 403 (`credential_endpoint_mismatch`)**, defeating prompt-injection exfiltration attacks (e.g., an injected `curl` attempting to ship `ANTHROPIC_API_KEY` to an attacker host).
   - **Zero-Cloud-Egress Mode:** Omitting public LLM hosts from `network_policies` and pointing `inference.local` to a host-side Ollama/vLLM server structurally guarantees prompt data cannot leave the local machine.

#### Critical Caveat for `plinth`: BYOS Subscription OAuth Friction
Primary-source GitHub issues and discussions on `ai-openshell/openshell` expose a **sharp architectural gap directly impacting our Subscription Harness Adapters**:
- OpenShell's credential brokering (`openshell provider`) works seamlessly for **static API keys** (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `OPENROUTER_API_KEY`)—an ideal match for our **Built-in Harness**.
- However, **consumer/team BYOS subscriptions** (Claude Pro/Max using `~/.claude/.credentials.json`, Codex using `~/.codex/auth.json`) rely on **interactive OAuth login flows and rotating refresh tokens** rather than static header-injected keys. Standard `openshell provider` commands have exhibited silent failures (`Credential keys: <none>`) with subscription OAuth tokens, requiring evolving gateway-owned OAuth proposals or custom `claude-code-oauth` token-mapping workarounds.
- **Implication:** For v1, OpenShell's credential-injection pattern is a slam dunk for our **Built-in Harness**, but **Subscription Harness Adapters** running inside OpenShell need an explicit design decision on how OAuth credentials are isolated, refreshed, and kept out of untrusted tool subprocesses.

#### macOS Apple Silicon & Linux Viability
- **Linux (native):** First-class. Docker/Podman runs directly on the host Linux kernel with native Landlock LSM and seccomp-BPF.
- **macOS Apple Silicon:** Officially supported via Linux VM-backed container runtimes (**Docker Desktop, Colima, Lima, OrbStack, Podman**). OpenShell's Rust Docker driver auto-discovers alternate sockets (e.g., `~/.colima/docker.sock`) and configures VM host-gateway routing; Landlock and seccomp enforce identically *inside the Linux guest VM kernel*.
- **Local Overhead Trade-off:** Because OpenShell requires a container daemon + two containers (`sandbox` + `supervisor`) + Gateway per sandboxed **Run** (plus a Linux VM on macOS), it incurs container startup latency and several hundred MB–GB of VM/container RAM overhead compared to native macOS Seatbelt (`sandbox-exec`) or Linux user-namespace sandboxes, while providing far stronger isolation and uniform Linux/macOS policy semantics.

### 1.3 NVIDIA NemoClaw (`NVIDIA/NemoClaw`)

**NemoClaw** ([github.com/NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw), docs at [docs.nvidia.com/nemoclaw/latest/](https://docs.nvidia.com/nemoclaw/latest/), **Apache-2.0**) is an **alpha-stage / early-preview** reference stack built on top of OpenShell.

- **What it adds over OpenShell:** Guided CLI onboarding (`nemoclaw`), pre-built YAML sandbox blueprints (notably `openclaw-sandbox.yaml`), policy presets (`nemoclaw policy add`), and turnkey adapters for OpenClaw, Hermes, and LangChain Deep Agents Code, plus managed inference routing to local NIM/Ollama or NVIDIA cloud endpoints.
- **Fit assessment:** NemoClaw explicitly carries alpha caveats (best-effort maintenance) and optimizes for bootstrapping OpenClaw-style persistent assistant instances. Our **Orchestrator** already owns lifecycle, **Workflow** specs, **Phase** dispatch, and **Run State**. We should **study NemoClaw's `openclaw-sandbox.yaml` blueprints and preset taxonomy**, but integrate directly with **OpenShell** (as an optional **Runner** plugin) rather than taking a dependency on NemoClaw.

---

## 2. Programmable Guardrails & Security Testing

### 2.1 NVIDIA NeMo Guardrails (`NVIDIA-NeMo/Guardrails`)

**NeMo Guardrails** ([github.com/NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails), docs at [docs.nvidia.com/nemo/guardrails/latest/](https://docs.nvidia.com/nemo/guardrails/latest/), **Apache-2.0**) is NVIDIA's programmable guardrails toolkit.

#### Crucial 2026 Architectural Shift: Colang 1.0/2.x Deprecated in Favor of `IORails` & `hooks_server`
According to NeMo Guardrails release notes (`v0.25.0+`) and current official docs:
- **Deprecated:** Both `LLMRails` and the **Colang 1.0 and Colang 2.x runtimes are officially deprecated** (scheduled for removal in `v0.27.0+`). Adopting Colang 2.0 for a greenfield 2026 harness would be adopting a sunset DSL.
- **Current Architecture (`IORails`):** `Guardrails(config)` now defaults to the compiled **`IORails`** engine, which drops the heavy conversational event loop to run high-throughput input, output, retrieval, and **agentic tool rails** concurrently (with streaming and async work queues):
  - **`rails.tool_call`** (`per_tool`): Validates model-emitted tool invocations against allowlists, blocklists, and JSON argument schemas *before* execution.
  - **`rails.tool_result`**: Inspects returned tool payloads *before* re-injection into LLM context to catch malformed responses or indirect prompt injections.
  - **`hooks_server`**: A local HTTP hooks service (`hooks_server` in `config.yml`) that exposes pre-tool-use policy checks directly to external coding harnesses (including Claude Code / Codex hooks and **NeMo Relay** plugins).

#### Guardrail Model Ecosystem (NemoGuard / Nemotron Safety & PII)

| Model (Hugging Face) | Architecture / Size | Purpose | License | Local Mac / Linux CPU Viability |
| :--- | :--- | :--- | :--- | :--- |
| [`nvidia/NemoGuard-JailbreakDetect`](https://huggingface.co/nvidia/NemoGuard-JailbreakDetect) | Snowflake Arctic Embed M Long + Random Forest classifier | Fast prompt-injection / jailbreak detection | NVIDIA Open Model License | **High** — tiny non-generative classifier; tens of ms on Apple Silicon / Linux CPU |
| [`nvidia/gliner-PII`](https://huggingface.co/nvidia/gliner-PII) | `gliner-bi-large-v1.0` token-classification NER (~450M params, non-generative) | Span-level PII/PHI detection & masking across 55+ categories | NVIDIA Open Model License + Apache-2.0 components | **Medium–High** — runnable locally on CPU/MPS without NIM; ~50–250ms per chunk depending on length |
| [`nvidia/Nemotron-Content-Safety-Reasoning-4B`](https://huggingface.co/nvidia/Nemotron-Content-Safety-Reasoning-4B) | `gemma-3-4b-it` fine-tune (4B LLM) with **Reasoning On/Off** toggle | Custom-policy contextual safety classification | NVIDIA Open Model License + Gemma Terms | **Low–Medium** — Q4 (~2.5–3GB RAM) works on Apple Silicon Metal (fast with reasoning off, slow with reasoning on), impractical on CPU-only Linux laptops |
| [`nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3`](https://huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3) | Llama-3.1-8B-Instruct LoRA / checkpoint (8B LLM) | Broad content safety taxonomy (Nemotron Content Safety Dataset V2 / Aegis 2.0) | NVIDIA Open Model License + Llama 3.1 Community License | **Low** — ~5GB+ Q4 RAM; contends with local coding models and adds hundreds of ms to seconds per turn locally |
| [`nvidia/llama-3.1-nemoguard-8b-topic-control`](https://huggingface.co/nvidia/llama-3.1-nemoguard-8b-topic-control) | Llama-3.1-8B-Instruct LoRA / checkpoint (8B LLM) | Conversational topical rail enforcement | NVIDIA Open Model License + Llama 3.1 Community License | **Low** — overkill for deterministic coding **Phases**; targeted at customer-facing chatbots |

#### Deterministic vs. Model-Based Guardrails (Local Developer Machine Reality)
For a local-first coding **Orchestrator** running on Apple Silicon laptops (16–64GB unified memory) or Linux machines without datacenter GPUs:
- **Deterministic controls win on the hot path:** Structural OS sandboxing (OpenShell/Landlock/Seatbelt), explicit per-**Phase** tool allowlists, JSON schema validation of tool arguments, regex + Shannon-entropy secret scanners (e.g., Gitleaks/TruffleHog patterns), and hard deterministic token/dollar/time caps execute in **<1–5 ms**, consume near-zero RAM, and **cannot be prompt-injected**.
- **Model-based guardrails are probabilistic, compute-heavy, and secondary:** Running an 8B generative safety model (`Llama-3.1-Nemotron-Safety-Guard-8B-v3`) on every tool call/result of a 40-step coding **Phase** doubles local memory pressure and adds 10–40+ seconds of cumulative latency per **Phase** unless backed by a dedicated GPU/NIM cluster.
- **Practical hybrid sweet spot:** Use **deterministic policy hooks** on every tool call and egress boundary by default. Keep **lightweight non-generative models** (`gliner-PII` or Microsoft Presidio for optional PII redaction before cloud API calls; `NemoGuard-JailbreakDetect` for scanning untrusted external web/MCP `tool_result` payloads) strictly **opt-in per Workflow/Phase**, never mandatory on local trusted code edits.

### 2.2 NVIDIA Garak (`NVIDIA/garak`)

**Garak** (*Generative AI Red-teaming & Assessment Kit*, [github.com/NVIDIA/garak](https://github.com/NVIDIA/garak), docs at [docs.garak.ai](https://docs.garak.ai), **Apache-2.0**) is an open-source LLM vulnerability scanner ("nmap for AI").

- **Modular Plugin Architecture:** Separates `generators` (OpenAI-compatible/OpenRouter, Ollama, GGUF, Hugging Face, REST, Bedrock), `probes` (adversarial attack suites), `detectors` (pass/fail hit classifiers), `buffs` (encoding/obfuscation/paraphrase mutators), and `harnesses`/`evaluators` (JSONL/HTML scoring reports).
- **Probes Directly Relevant to Coding & Agent Harnesses:**
  - `promptinject` — systematic prompt-injection and instruction-hijack benchmarks.
  - `packagehallucination` — tests whether coding models invent non-existent packages (slopsquatting supply-chain risk).
  - `encoding` — Base64, ROT13, Zalgo, and obfuscated payload evasion tests.
  - `leakreplay` — training/context data extraction and secret-leakage probes.
  - `xss` — markdown/HTML injection payloads (relevant when **Artifacts** or diffs render in UIs).
  - Agentic / MCP coverage: Interacts with indirect-injection suites (e.g., AgentDojo patterns) and community bridges like `Garak-MCP`, though core Garak primarily probes LLM/endpoint surfaces rather than full multi-step OS sandboxes.
- **Local & CI Viability:** Runs completely locally against `ollama` (`python -m garak --model_type ollama --model_name ... --probes promptinject,packagehallucination`) or against our **Built-in Harness** REST/OpenAI-compatible endpoints in GitHub Actions. **Important ToS caveat:** Do *not* run aggressive red-team probe suites blindly against consumer BYOS subscriptions or commercial APIs without reviewing provider Acceptable Use Policies; restrict automated CI Garak scans to local open-weight models or explicitly permitted test endpoints.
- **Relationship to Inspect AI (`ZeleMate/repo-template`):** Our `AGENTS.md` commits to **Inspect AI** evals from `ZeleMate/repo-template`. Inspect AI is best for **end-to-end agentic behavioral/task evals** (multi-step tool loops, policy adherence, coding accuracy), whereas **Garak** is a specialized **adversarial security fuzzer** for model/guardrail regression testing. They are complementary: keep Inspect AI as the primary eval harness, and add a targeted Garak security suite (e.g., `promptinject`, `packagehallucination`, `encoding`) as an optional nightly/release CI job for local models and prompt/guardrail regressions.

---

## 3. Agent Orchestration, Evaluation & Open-Weight Models

### 3.1 NeMo Agent Toolkit Deprecation & Its Three Successors

A major primary-source finding: **`NVIDIA/NeMo-Agent-Toolkit`** ([github.com/NVIDIA/NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit), formerly AgentIQ/AIQ Toolkit, Apache-2.0) was **officially deprecated in October 2026 (EOL end of 2026)**.

Before deprecation, it pioneered YAML-composed multi-agent functions, native MCP client/server + FastMCP publishing, OpenTelemetry + per-tool profiling (token counts, prompt-prefix cache analysis, latency bottlenecks), and `nat eval` (ATIF/RAGAS/trajectory evaluators). One notable friction point relative to our constraints: its CLI included interactive opt-in runtime telemetry (`NAT_TELEMETRY_ENABLED`, persisted to `~/.config/nat/telemetry.toml`, though disabled in non-interactive CI), reinforcing why we must enforce **zero third-party telemetry by default**.

NVIDIA split NeMo Agent Toolkit into **three focused Apache-2.0 repositories** that map remarkably cleanly onto our own architecture:

| Successor Repo | License & Stack | Core Role | Fit for `plinth` |
| :--- | :--- | :--- | :--- |
| [**`NVIDIA/NeMo-Relay`**](https://github.com/NVIDIA/NeMo-Relay) | Apache-2.0; **Rust core** with Python, Node.js, and Rust SDKs | Lightweight interception middleware for LLM & tool calls: execution scopes, lifecycle events, cost tracking, guardrails, and OTel tracing without rewriting agent loops | **Strong Adapt / Evaluate for Adopt:** Directly aligns with our **Built-in Harness** policy hooks, cost accounting, and local structured tracing (especially if we pick Rust, TypeScript, or Python). |
| [**`NVIDIA/NeMo-Fabric`**](https://github.com/NVIDIA/NeMo-Fabric) | Apache-2.0 | Unified configuration and adapter layer to execute heterogeneous external coding harnesses (Claude Code, OpenHands, LangChain Deep Agents, mini-SWE-agent) | **High-Value Architectural Reference:** Directly analogous to our **Executor** / **Subscription Harness Adapter** contract. Study its adapter interface, session handoff, and harness normalization patterns before finalizing our **Executor** trait/schema. |
| [**`NVIDIA-NeMo/nemo-helix`**](https://github.com/NVIDIA-NeMo/nemo-helix) | Apache-2.0 | Control plane + NeMo Studio web UI for repeatable evals, optimization, and hardening (local or Kubernetes) | **Skip in v1:** Overlaps with Inspect AI and adds heavy web control-plane/K8s scope we do not need in a local-first CLI/harness v1. |

### 3.2 Nemotron-3 Open-Weight Models: Local (`Ollama`/`llama.cpp`) vs. `OpenRouter` vs. `NIM`

NVIDIA's **Nemotron-3** family introduces a **hybrid Mamba-2 + Transformer Mixture-of-Experts (MoE)** architecture with native **1M-token context** and an inference-time **reasoning toggle** (`enable_thinking=True/False`) via the chat template—directly addressing agentic context explosion and latency control.

| Model (Hugging Face) | Total / Active Params | Architecture & Key Specs | License | Local Mac (Apple Silicon) / Linux Viability | Cloud / Budget Routing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`NVIDIA-Nemotron-3-Nano-4B`](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B) | 4B dense / pruned hybrid | Hybrid Mamba-Transformer; ultra-low TTFT, tool-use capable | NVIDIA Open Model License | **Excellent** (~2.5–3GB Q4 GGUF via `llama.cpp`/Ollama; runs on 16GB laptops) | Ideal for local **Phase** triage, summarization, commit/diff drafting, or offline runs |
| [`NVIDIA-Nemotron-3-Nano-30B-A3B`](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16) | ~31.6B total / ~3.2–3.6B active | Hybrid Mamba-2 + MoE; reasoning toggle; GGUF available | NVIDIA Nemotron Open Model License | **Good on 32GB+ Mac** (~18–20GB Q4_K_M GGUF; fast decode due to 3.5B active params + Mamba-2 linear state) | Cheap local sub-agent / coding worker; avoids cloud egress for sensitive repos |
| [`NVIDIA-Nemotron-3-Super-120B-A12B`](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4) | 120B total / 12B active | Hybrid Mamba-2 + LatentMoE + MTP; 1M context; ~81.2 LiveCodeBench, ~60.5% SWE-bench (OpenHands) | NVIDIA Nemotron Open Model License | **Niche locally** (requires 96–128GB Apple Silicon for Q4_K_M GGUF + context); **not viable** on 16–32GB laptops | **Strong via OpenRouter / DeepInfra / Nebius** (high tok/s, low cost) as a budget **Built-in Harness** coding tier |
| [`NVIDIA-Nemotron-3-Ultra`](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra) | 550B total / 55B active | Frontier Hybrid Mamba-2 + LatentMoE + MTP | OpenMDW / NVIDIA Open Model License | **Not viable locally** (datacenter-bound) | Cloud API only (OpenRouter / hosted endpoints) |

#### Local Serving Runtimes vs. NVIDIA NIM
- **Ollama & `llama.cpp` (GGUF + Metal/CPU):** The right local serving path for `plinth`. Zero NVIDIA GPU lock-in, works identically on Apple Silicon (Metal unified memory) and Linux, exposes an OpenAI-compatible HTTP endpoint our **Built-in Harness** already speaks, and pairs seamlessly with OpenShell's zero-cloud-egress `inference.local` pattern.
- **OpenRouter / OpenAI-compatible aggregators:** Best budget path for `Nemotron-3-Super-120B-A12B` when local RAM is <96GB, while keeping zero vendor lock-in.
- **NVIDIA NIM (Inference Microservices):** Containerized TensorRT-LLM / vLLM microservices optimized for datacenter and RTX CUDA GPUs, carrying enterprise/NVIDIA AI Enterprise licensing considerations beyond dev/eval use. **Skip NIM in v1**—it violates our non-datacenter macOS Apple Silicon + commodity Linux constraint and adds unnecessary CUDA container complexity.

---

## 4. Concrete Fit Matrix for `plinth`

| Component / Pattern | Verdict | Rationale under Our Constraints (Local-First, Low-Latency, Budget, Mac + Linux) |
| :--- | :--- | :--- |
| **NVIDIA AI Red Team Mandatory Controls** (deny-by-default egress, workspace-only writes, read-only agent/policy configs) | **Adopt directly (v1 baseline)** | Zero runtime compute cost; maps directly into `docs/agent-policy.md`, **Runner** contracts, and **Phase** scoping. |
| **OpenShell Policy Schema & Out-of-Process Proxy Pattern** (`version: 1` static/dynamic split, `https://inference.local`, placeholder secret injection, HTTP 403 mismatch, binary/L7 rules) | **Adopt pattern directly (v1); OpenShell as optional Runner plugin (v1/v1.5)** | Best-in-class structural defense against prompt-injection exfiltration. Adapt its proxy/credential-brokering design natively in our **Orchestrator** for the **Built-in Harness**, and support `ai-openshell/openshell` as a pluggable high-isolation **Runner** (alongside lightweight local worktree/Seatbelt/Landlock **Runners**). |
| **Cedar formal-verification policy model** (from OpenShell) | **Adapt / Track for v2** | Decidable least-privilege subsumption checks for dynamic **Phase** escalation are compelling, but YAML + strict schema validation is simpler for v1. |
| **NeMo Guardrails `IORails` `tool_call`/`tool_result` & `hooks_server` pattern** | **Adapt pattern (deterministic first); skip full Python `nemoguardrails` runtime in v1** | Our **Built-in Harness** and **Orchestrator** should implement deterministic pre-tool / post-tool hooks natively (<5ms, zero Python sidecar dependency). Revisit `hooks_server` only if users want pluggable NeMo Guardrails policies. |
| **Lightweight local PII/injection detectors** (`NemoGuard-JailbreakDetect`, `gliner-PII` / Presidio) | **Optional opt-in plugin (post-v1 or per-Phase)** | Viable on Apple Silicon / Linux CPU for high-sensitivity cloud-routed **Phases** or untrusted MCP/web tool outputs, after deterministic regex/entropy secret scrubbing. |
| **NeMo-Relay & NeMo-Fabric** (replacing deprecated NeMo Agent Toolkit) | **Study/Adapt architecture; evaluate `NeMo-Relay` if language matches** | `NeMo-Fabric` validates our **Subscription Harness Adapter** pattern; `NeMo-Relay`'s Rust-core multi-SDK interception design is worth benchmarking against writing our own thin middleware. |
| **Garak** (`NVIDIA/garak`) | **Adopt as optional offline/CI security fuzzer** | Complements repo-template **Inspect AI** evals (`promptinject`, `packagehallucination`, `encoding`) against local Ollama models and harness endpoints. |
| **Nemotron-3 Nano (4B / 30B-A3B) via Ollama/`llama.cpp` & Super (120B-A12B) via OpenRouter** | **Adopt as supported model targets** | Zero special integration needed—standard OpenAI-compatible provider config in our **Built-in Harness** (`enable_thinking` toggle maps well to per-**Phase** reasoning budgets). |
| **NemoClaw** (`NVIDIA/NemoClaw`) | **Skip in v1 (mine blueprints only)** | Alpha preview, tightly coupled to OpenClaw onboarding; duplicates our **Orchestrator** lifecycle. |
| **NeMo Guardrails `LLMRails` & Colang 1.0 / 2.x** | **Skip (deprecated)** | Officially deprecated in `v0.25.0+` (removal `v0.27.0+`); conversational DSL mismatches deterministic coding **Workflows**. |
| **NeMo Agent Toolkit (`nvidia-nat`)** | **Skip (deprecated / EOL 2026)** | Officially deprecated Oct 2026; superseded by `NeMo-Relay`, `NeMo-Fabric`, and `nemo-helix`. |
| **4B–8B Generative Guardrail Models on hot path** (`Safety-Guard-8B-v3`, `topic-control`, `Safety-Reasoning-4B`) | **Skip in v1** | High RAM/latency overhead on developer laptops; designed for GPU-backed enterprise/NIM deployments and consumer chat moderation rather than local coding loops. |
| **NVIDIA NIM & `nemo-helix` / NeMo Studio / Nemotron-3-Ultra (local)** | **Skip in v1 (datacenter-bound)** | Requires CUDA datacenter GPUs or Kubernetes control planes; violates local-first laptop constraints. |

---

## 5. Newly-Surfaced Architectural Questions & Sharp Trade-Offs (for Tickets #10 & #7)

1. **BYOS Subscription OAuth vs. Zero-Credential Sandboxing (Ticket #7 & #10):**
   OpenShell proves that stripping raw API keys from the **Runner** via a host-side `inference.local` proxy completely kills key-exfiltration prompt injections for our **Built-in Harness**. *However*, **Subscription Harness Adapters** (Claude Code, Codex, Antigravity) authenticate via OAuth credential stores and rotating refresh tokens that break naive static-header injection. **Trade-off to grill:** Do we (a) run **Subscription Harness Adapters** in a separate auth-brokered host process that only delegates *tool execution* into the zero-credential **Runner**, (b) mount scoped/ephemeral OAuth tokens inside an OpenShell **Runner** accepting higher token-theft blast radius, or (c) restrict strict zero-credential proxying to the **Built-in Harness** in v1?
2. **Tiered Runner Architecture: Native Lightweight OS Sandbox vs. Container/OpenShell Default (Ticket #7):**
   On macOS Apple Silicon, OpenShell requires a Linux VM (Colima/Docker Desktop/OrbStack) + dual containers, giving uniform Linux Landlock/seccomp/L7-proxy isolation at the cost of startup time, RAM, and Docker-daemon setup friction. **Trade-off to grill:** Should v1 ship a fast, zero-daemon default **Runner** (git worktree + macOS Seatbelt / Linux Landlock + host egress proxy) with **OpenShell** as a first-class opt-in `--runner openshell` backend for untrusted repos, OR make OpenShell the single canonical sandboxed **Runner**?
3. **Static vs. Hot-Reloadable Policies Across Workflow Phases (Ticket #10):**
   OpenShell's split—**static filesystem mounts** (locked at sandbox creation) vs. **dynamic network policies** (hot-reloadable at runtime)—forces an architectural choice for multi-**Phase** **Runs** (e.g., read-only Research **Phase** -> read-write Implement **Phase** -> network-isolated Test **Phase**). **Trade-off to grill:** Should each **Phase** spin up a fresh, ephemeral **Runner** with exact Landlock/filesystem bounds (stronger isolation, slower startup), or reuse one **Runner** across a **Run** and relax policies dynamically?
4. **Build vs. Adopt for Tool/LLM Interception Middleware (`NeMo-Relay` / `NeMo-Fabric` vs. Custom):**
   Now that NVIDIA split NeMo Agent Toolkit into an Apache-2.0 Rust-core **`NeMo-Relay`** (interception, cost accounting, telemetry, guardrails) and **`NeMo-Fabric`** (multi-harness adapters), **trade-off to grill:** Is our **Orchestrator** / **Built-in Harness** better served by embedding or wrapping `NeMo-Relay` (if our chosen language stack aligns), or keeping a zero-external-framework core that strictly enforces our **Run State**, **Artifact**, and zero-telemetry invariants?
5. **Dual-Layer Security Verification: Inspect AI vs. Garak in CI:**
   Since `ZeleMate/repo-template` already standardizes **Inspect AI** evals, should we reserve **Garak** strictly for periodic/release red-teaming of local open-weight models (`Nemotron-3-Nano`, etc.) and custom prompt templates—while keeping every-PR security gates deterministic (policy unit tests + secret-redaction tests + Inspect AI)?

---

## Primary Sources

- **NVIDIA OpenShell (CNCF Sandbox, Apache-2.0):** [github.com/ai-openshell/openshell](https://github.com/ai-openshell/openshell) · [docs.nvidia.com/openshell/latest/](https://docs.nvidia.com/openshell/latest/)
- **NVIDIA NemoClaw (Alpha Reference Stack, Apache-2.0):** [github.com/NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw) · [docs.nvidia.com/nemoclaw/latest/](https://docs.nvidia.com/nemoclaw/latest/)
- **NVIDIA AI Red Team Sandboxing Guidance:** [Practical Security Guidance for Sandboxing Agentic Workflows and Managing Execution Risk](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/)
- **NVIDIA NeMo Guardrails (Apache-2.0):** [github.com/NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) · [docs.nvidia.com/nemo/guardrails/latest/](https://docs.nvidia.com/nemo/guardrails/latest/)
- **NVIDIA NemoGuard / Nemotron Safety & PII Model Cards:**
  - [huggingface.co/nvidia/NemoGuard-JailbreakDetect](https://huggingface.co/nvidia/NemoGuard-JailbreakDetect)
  - [huggingface.co/nvidia/gliner-PII](https://huggingface.co/nvidia/gliner-PII)
  - [huggingface.co/nvidia/Nemotron-Content-Safety-Reasoning-4B](https://huggingface.co/nvidia/Nemotron-Content-Safety-Reasoning-4B)
  - [huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3](https://huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3)
  - [huggingface.co/nvidia/llama-3.1-nemoguard-8b-topic-control](https://huggingface.co/nvidia/llama-3.1-nemoguard-8b-topic-control)
- **NVIDIA Garak (Apache-2.0):** [github.com/NVIDIA/garak](https://github.com/NVIDIA/garak) · [docs.garak.ai](https://docs.garak.ai)
- **NVIDIA NeMo Agent Toolkit (Deprecated Oct 2026) & Successors (Apache-2.0):**
  - [github.com/NVIDIA/NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
  - [github.com/NVIDIA/NeMo-Relay](https://github.com/NVIDIA/NeMo-Relay)
  - [github.com/NVIDIA/NeMo-Fabric](https://github.com/NVIDIA/NeMo-Fabric)
  - [github.com/NVIDIA-NeMo/nemo-helix](https://github.com/NVIDIA-NeMo/nemo-helix)
- **NVIDIA Nemotron-3 Open-Weight Model Cards:**
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B)
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16)
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-NVFP4)
  - [huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra)
