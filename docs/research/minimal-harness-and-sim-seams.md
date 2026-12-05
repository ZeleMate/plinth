# Minimal Harness Design, Open-Weight Capability Profiles, and SIM Seams

> **Wayfinder Research Ticket #4** (`ZeleMate/plinth`)  
> **Scope:** Designing Plinth's **Freehand**-minimal **Built-in Harness**, opt-in **Capability Profiles** for open-weight models, prefix-cache-safe MCP/Skills discovery, and v0.1 **Self-Improvement Memory (SIM)** trace seams for post-v0.1 *Harness²*-style offline improvement.  
> **Canonical Vocabulary:** Uses terms defined in [GLOSSARY.md](../../GLOSSARY.md).

---

## Executive Summary

Primary research from late 2026 converges on a clear architectural split for Plinth's **Built-in Harness**:

1. **Minimal Default ("Crutch vs. Cage"):** *Freehand* (`arXiv:2612.02442`) demonstrates that frontier models outperform heavy first-party harnesses when given only a ~200-word environment prompt, a single `bash` tool with self-chosen timeouts, model-editable transcript pruning, and a per-turn resource meter (+5.1 points average accuracy, −49% cost across 11 settings). Below the frontier boundary, however, weaker or smaller open-weight models still depend on structured scaffolding.
2. **Model-Scoped Opt-In Capability Profiles:** Open-weight model families (**Qwen**, **DeepSeek**, **Llama**, **Nemotron-3**, **GLM**, **Kimi**) fail in distinct mechanical ways under raw shell-only loops—most visibly in code-edit syntax (`apply_patch` vs. `str_replace` vs. `hashline`), reasoning-token boundary leakage (`<think>` inside tool JSON), parameter type coercion, and shell detour inflation. Plinth should keep the **Built-in Harness** minimal by default and inject structured edit tools, boundary sanitizers, and reasoning/step guardrails strictly via opt-in **Capability Profiles**.
3. **Cache-Preserving Progressive Discovery:** Eagerly registering large MCP toolsets bloats context (30k–70k+ tokens) and degrades selection accuracy, while dynamically mutating the top-level tool array breaks byte-exact KV prefix caching. Plinth should freeze the system prompt, core tool array, and Stage-1 `.agents/skills` frontmatter index at **Run** start, loading `SKILL.md` bodies via shell/read and MCP tools via either a static meta-tool gateway or inline post-breakpoint `tool_reference` expansion.
4. **v0.1 SIM Provenance Seams:** Google's *Harness²* (`arXiv:2610.14224`), *Self-Harness* (`arXiv:2606.09498`), and *SIM* (`arXiv:2611.18856`) show that offline recursive harness improvement requires modular editable surfaces (Context, Control, Action, Verification) plus a provenance-tagged ledger (`problem`, `rationale`, `predicted`, `observed`, `model_id`, `profile_version`, `cost`) so optimizations transfer across models without overfitting.

---

## 1. Freehand (`arXiv:2612.02442`) Minimal Harness Breakdown

Published in December 2026 by Microsoft Research and academic collaborators (*"Freehand: The Bitter Lesson Comes to Agent Harnesses"*, [`arXiv:2612.02442`](https://arxiv.org/abs/2612.02442), reference repo `microsoft/FreeHand`), Freehand tests whether rigid harness heuristics hold back capable models.

### 1.1 Exact Four-Component Architecture

Freehand replaces prescriptive workflows, multi-tool menus, fixed command timeouts, and threshold-driven auto-compaction with four minimal primitives:

| Freehand Primitive | Mechanism in Freehand | Mapping to Plinth **Built-in Harness** |
| :--- | :--- | :--- |
| **1. ~200-word runtime prompt** | Describes environment/sandbox facts only; zero behavioral rules or prescribed workflows. | Frozen **Phase** system preamble + deterministic **Runner** environment manifest. |
| **2. Single `bash` tool** | Model executes shell commands and specifies per-command timeouts and background tasks itself. | Default `exec` / `bash` tool inside isolated **Runner** (bounded by hard outer **Run** wall-clock/budget caps). |
| **3. Model-editable transcript** | Conversation history acts as an editable memory/context file pruned directly by the model at subtask boundaries, replacing fixed-threshold compaction. | **Clarification:** Freehand's "editable memory" is *intra-Run* context pruning; Plinth distinguishes this from cross-wake **Memory** (files persisted on the **Control Plane** across sleep cycles). |
| **4. Per-turn resource meter** | Appends current context size, token usage (including cached share), cost, and elapsed time after each turn. | Deterministic **Built-in Harness** meter footer derived from **Inference Gateway** accounting + **Run State** budget remaining. |

### 1.2 Benchmark Behavior & Model-Strength Boundary

Across five domains (*Terminal-Bench 4*, *Terminal-Bench Science*, *Agents' Last Exam*, *OSWorld 2.1*, *AutomationBench*) and three frontier families (*GPT-6-astra*, *Claude Opus 5.5*, *Gemini 4 Carbon*), Freehand outperformed first-party harnesses (*Codex*, *Claude Code*, *Gemini CLI*) in **all 11 evaluation settings**, achieving **+5.1 points** average score gain at **49% lower cost**, while alternative harnesses took **17%–62% longer** in side-by-side runs.

Controlled ablations in `arXiv:2612.02442` localize the gains:
- **Accuracy gains** stem from removing prescribed workflows and rigid specialized tool suites, letting frontier models write task-specific scripts and adapt dynamically.
- **Cost/latency gains** stem from model-directed context pruning at natural subtask boundaries rather than arbitrary fixed-threshold compaction.
- **The Model-Strength Boundary ("Crutch vs. Cage"):** Lower-tier and smaller models still performed *better* under first-party harnesses with rigid scaffolding. Once a model crosses frontier reasoning and terminal fluency, scaffolding flips from a helpful **crutch** into a performance-degrading **cage**.

**Design Implication for Plinth:** The default **Built-in Harness** MUST implement Freehand's four primitives cleanly—and MUST NOT bake model-specific crutches into the default loop. Deterministic safety (egress deny-by-default, credential brokering, **Deferred Approval** gates, hard token/cost/wall-clock ceilings) lives outside the prompt in the **Runner** and **Orchestrator**.

---

## 2. Open-Weight Model Capabilities & Opt-in Capability Profiles

### 2.1 Empirical Behavior: Shell-Only vs. Structured Edit Tools

Empirical harness studies in 2026 show that below the absolute frontier—or when optimizing cost/latency on open-weight models—tool interface shape dominates failure rates:

- **Edit Format Sensitivity (*"The Harness Problem"*, Can Bölük, Feb 2026; `pi-mono` / `oh-my-pi`):** Requiring models to reproduce exact whitespace (`str_replace`) or strict unified diffs (`apply_patch`) causes high mechanical failure rates (40%–50%+ on non-tuned models). Replacing brittle string matching with content-hashed line anchors (`hashline`, e.g., `11:a3| ...`) lifted weak/open coding models sharply (e.g., Grok Code Fast from single digits to ~68%) and cut output tokens ~20% by eliminating retry loops. Follow-up micro-benchmarks (e.g., Qwen 3.6 35B) note a nuance: `hashline` maximizes multi-line edit reliability for models lacking native patch fluency, whereas models explicitly post-trained on `apply_patch` can still achieve lower token cost with native patch format.
- **Shell-Only vs. Restricted File Tools:** An empirical program-repair study across *Claude Code*, *Codex*, and *OpenCode* found that prohibiting arbitrary shell execution vs. unrestricted shell access changed final frontier resolve rates by **<1–2 percentage points**, while cutting token usage by **56%–62%** and wall-clock time by **48%–54%**. Conversely, for general-purpose non-code tasks (Terminal-Bench / OSWorld), `bash` remains indispensable.

### 2.2 Open-Weight Family Behavioral Matrix (Late 2026)

| Model Family | Shell-Only vs. Structured Edits | Schema Adherence & Reasoning Quirks | Failure Recovery & Budget Profile |
| :--- | :--- | :--- | :--- |
| **Qwen** (Qwen3 / 3.5 / 3.8 / Coder) | High versatility across `bash`, `apply_patch`, and line-range edits; smaller dense/MoE checkpoints (e.g., 27B, 35B-A3B) benefit from `hashline` on multi-file edits. | Top-tier open-weight native JSON function-calling accuracy and strong zero-shot tool restraint. | Reliable first-pass schema compliance; `Self-Harness` (`arXiv:2606.09498`) showed strong gains on Qwen3.5-35B-A3B via targeted artifact/patch checks. |
| **DeepSeek** (V3 / V4 / Pro / Flash) | Natively fluent in shell utilities (`rg`, `sed`, Python scripts); prone to verbose multi-step CLI detours if unrestricted. | Tight programmatic compliance; max reasoning effort can trigger over-thinking loops in deterministic tool chains. | Relies on iterative generate-run-revise loops; line-addressed file tools curb token sprawl. |
| **GLM** (GLM-4.7 / GLM-5 / 5.3) | Excels with deliberate `edit` / `str_replace` tools rather than raw shell mutation; low malformed-patch rate. | Historically vulnerable to reasoning-boundary token leakage (`<think>` / `<|observation|>` spilling into tool JSON—>11% pre-patch leakage in harness evals, eliminated by parser isolation). | Deliberate, slower wall-clock execution; benefits from strict parser-level tag stripping and explicit output templates. |
| **Kimi** (Kimi K2 / K2.5 / K3) | Strong architectural deliberation with `str_replace` / MCP tool calling; tends to over-explore or over-engineer in unrestricted `bash` loops. | Handles ultra-long context well; small-task loops risk context/cost inflation from "max effort" exploration. | Needs tight step/cost meter nudges and scoped edit tools on routine single-file **Phases**. |
| **Llama** (Llama 3.3 / Llama 4) | Benefits from explicit `read` / `edit` / `hashline` tools over freeform `sed`/`awk` scripts. | Llama 4 improved tool boundary restraint over Llama 3.x ("Always-Call" bias), but remains sensitive to strict JSON type coercion (e.g., string `"42"` vs. integer `42`). | Requires explicit JSON Schema validation errors returned inline for post-retry convergence. |
| **Nemotron-3** (Nano, Super 120B/12B, Ultra 550B/55B) | Mamba-Transformer 1M-context backbone; Super reaches ~60.47% SWE-bench Verified under OpenHands structured tools. | Trained with multi-environment RL (NeMo Gym) for strict OpenAI-compatible JSON schemas (`temperature=1.0`, `top_p=0.95` recommended). | Sensitive to `enable_thinking` and `reasoning_budget` controls; degrades if schemas omit explicit types. |

### 2.3 What an Opt-in Capability Profile Must Layer (Without Polluting the Default)

A Plinth **Capability Profile** is a versioned, model-family- or task-scoped overlay merged at **Run** initialization. It MUST remain strictly additive and inspectable:

1. **Tool Adapter Layer (opt-in):** Selectively adds `read` + `hashline_edit` / `str_replace` / `apply_patch` alongside (or, in code-only restricted **Phases**, instead of) raw `bash`, matching the model's post-training distribution.
2. **Parser & Sanitizer Hooks:** Configures **Inference Gateway** / runtime parser rules (e.g., stripping `<think>...</think>` boundary tokens before JSON schema validation; strict type-error feedback formatting).
3. **Reasoning & Compaction Policy:** Sets `reasoning_budget` / `enable_thinking` defaults per **Phase**, plus optional fallback threshold compaction for models that fail to self-prune context via Freehand's editable-transcript primitive.
4. **Sampling & Tool-Restraint Hints:** Applies model-recommended inference parameters (e.g., Nemotron-3 `temperature=1.0, top_p=0.95`) and concise tool-usage guardrails (<150 tokens) only when empirically needed.

### 2.4 Capability Profile Resolution & Fallback Rules

At **Run** initialization, the **Orchestrator** resolves the active **Executor** configuration cleanly without mutating the core **Built-in Harness** binary:

1. **Frontier Default (`profile: null`):** Uses the 4 Freehand primitives only (`bash` + model-editable transcript + ~200-word prompt + per-turn meter).
2. **Model-Scoped Profile (`profile: "<family>-<variant>"`):** Looked up by exact `(model_id, task_domain)` match via the **Inference Gateway** route. Adds only the minimal verified affordances (e.g., `hashline_edit` + `<think>` parser stripping for GLM/DeepSeek, or strict JSON type-error echo for Llama).
3. **Code-Only Restricted Phase (`profile: "patch-only"`):** Optional **Workflow** **Phase** flag that removes `bash` when only deterministic file edits are needed (saving ~56%–62% tokens and ~48%–54% wall-clock time per empirical program-repair findings).

---

## 3. Progressive MCP / Skills Discovery & Prefix-Cache Preservation

### 3.1 The Prefix-Cache Conflict

Prompt caching across Anthropic, OpenAI, and self-hosted vLLM/SGLang KV-cache engines requires a **100% byte-for-byte identical prefix** (system prompt + tool declarations + earliest messages). Two common patterns break this invariant:
- **Eager MCP registration:** Loading 50–200+ MCP tool schemas upfront consumes 30k–70k+ tokens per turn and degrades tool-selection accuracy.
- **Naive dynamic tool-array mutation:** Rewriting or re-sorting the top-level `tools` array when an MCP server emits `notifications/tools/list_changed` (MCP spec `2025-11-25`) or when a client queries `tools/list` mid-run **invalidates the entire KV prefix cache**, often costing more than eager loading.

### 3.2 Plinth's Cache-Safe Three-Tier Discovery Architecture

Plinth should align with the **Agent Skills** open standard ([`agentskills.io`](https://agentskills.io)) for procedural knowledge and combine it with frozen-prefix MCP invocation:

1. **Frozen Session-Start Prefix (Cache Breakpoint 1):**
   - **Built-in Harness** runtime prompt (~200 words) + active **Capability Profile** overlay (if any).
   - **Static Tool Array:** Either `bash` alone (Freehand default) or a fixed **Capability Profile** toolset (`bash`, `edit`, and at most one static `mcp_call` / `tool_search` meta-tool). Never mutated mid-**Run**.
   - **Stage-1 `.agents/skills` Index:** Only `name` and `description` (~30–100 tokens/skill) from YAML frontmatter in `.agents/skills/<skill>/SKILL.md`, sorted deterministically by name. Optional `compatibility` (≤500 chars) filters inapplicable skills *before* **Run** start; experimental `allowed-tools` is mapped deterministically to **Runner** policy.
2. **Lazy Activation & Execution (Post-Breakpoint Conversation Turns):**
   - **Skills (Stages 2 & 3):** When a skill matches, the **Executor** reads `.agents/skills/<skill>/SKILL.md` (<5,000 tokens recommended) and any `references/`, `scripts/`, or `assets/` via `bash` or `read`. The frozen prefix never changes.
   - **MCP Tools (Dual Adapter Strategy):**
     - *Provider-native deferred loading* (when **Inference Gateway** routes to Anthropic `defer_loading: true` + `tool_reference` blocks or OpenAI Responses `tool_search` with namespaces): schemas stay out of the frozen prefix and expand inline inside `tool_result` blocks.
     - *Provider-neutral static gateway* (for open-weight endpoints such as vLLM/OpenRouter): expose **one immutable meta-tool** (e.g., `mcp_bridge(server, action="list"|"help"|"call", tool?, args?)`) or a `Runner`-local CLI wrapper invoked via `bash`. When a **Run**'s total enabled MCP catalog fits below a configurable `stable_tool_list_tokens` threshold, Plinth may bypass search and freeze the small static list directly.

### 3.3 Prompt Prefix Layout (Cache Breakpoint Isolation)

```text
┌──────────────────────────────────────────────────────────────────────┐
│ FROZEN PREFIX (Byte-identical across all turns in a Run)             │
│  1. Built-in Harness ~200-word environment prompt                    │
│  2. Opt-in Capability Profile overlay (if configured)                │
│  3. Static tool array (bash OR fixed profile tools + 1 mcp_bridge)   │
│  4. Deterministic Stage-1 .agents/skills YAML frontmatter index      │
├────────────────────────── CACHE BREAKPOINT ──────────────────────────┤
│ TRANSIENT / APPEND-ONLY SUFFIX                                       │
│  5. Phase task input + scoped Artifact references                    │
│  6. Tool calls & results (lazy SKILL.md bodies, tool_reference hits) │
│  7. Model-pruned transcript edits (intra-Run)                        │
│  8. Per-turn deterministic resource meter (tokens, cached %, $, ms)  │
└──────────────────────────────────────────────────────────────────────┘
```

By isolating all variable skill bodies, MCP parameter schemas, and per-turn meter telemetry *after* the cache breakpoint—and avoiding `tools/list` mutations mid-**Run**—Plinth preserves high KV-cache hit rates across both cloud providers and self-hosted vLLM/SGLang endpoints.

---

## 4. Google Self-Improving Harness Line & v0.1 SIM Seams

### 4.1 Synthesis of *Self-Harness*, *Harness²*, and *SIM*

| Work | Primary Focus | Core Loop & Editable Surfaces | Key Empirical Result |
| :--- | :--- | :--- | :--- |
| **Self-Harness** (`arXiv:2606.09498`, June 2026) | Model-specific self-tuning without stronger teacher models | *Weakness Mining → Harness Proposal → Proposal Validation* (held-in/held-out regression checks) | Up to +132% relative pass-rate gains across MiniMax M2.5, Qwen3.5-35B-A3B, and GLM-5 on Terminal-Bench-2.0, SWE-bench Verified, AppWorld. |
| **Harness²** (`arXiv:2610.14224`, Oct 2026; `google-research/harness2`) | Open-world recursive harnessing without test-time ground-truth verifiers | **Task-level:** contrastive *Propose–Probe–Compose* (parallel or sequential). **Harnessing-level:** continual improvement bank. **8 editable surfaces** across 4 categories: *Context* (Memory, Skills), *Control* (System Prompt, Subagents), *Action* (Tool Guidance, Scripts, Plugins), *Verification* (Guardrails). | Plug-and-play improvement across open-world benchmarks (JobBench, LAB, WorkBuddy-Bench) while keeping base weights and external evaluation verifiers immutable. |
| **SIM** (`arXiv:2611.18856`, Nov 2026) | Continual Recursive Self-Improvement (CRSI) across shifting models/tasks | **Self-Improvement Memory** ledger recording *why* edits worked or failed so proposers can transfer, revise, or reject past edits instead of overfitting or cold-starting. | Statistically significant gains over harness-only continuation when migrating across Terminal-Bench 2.1 → Terminal-Bench 4 and across policy models. |

### 4.2 Mapping Harness² Editable Surfaces to Plinth

To allow post-v0.1 offline *Propose–Probe–Compose* loops to plug in without rewriting the **Built-in Harness**, Plinth must cleanly separate **immutable runtime invariants** from **versioned editable surfaces**:

- **Immutable (Non-Editable by SIM):** **Runner** isolation, egress deny-list, credential broker, **Deferred Approval** enforcement, hard budget/wall-clock caps, and external benchmark/Inspect AI verifiers (prevents reward hacking).
- **Editable Surfaces (Versioned by `harness_version` / `profile_version`):**
  1. **Context:** Compaction/pruning heuristics, **Memory** retrieval format, `.agents/skills` descriptions.
  2. **Control:** **Workflow** / **Phase** transition prompts, retry/loop-break thresholds, subagent delegation rules.
  3. **Action:** **Capability Profile** tool selection (`bash` vs. `hashline` vs. `apply_patch`), parser sanitizers, tool-usage guidance snippets.
  4. **Verification:** Pre-**Gate** self-check scripts, lint/test assertions, error-diagnosis templates.

### 4.3 Required v0.1 Execution Trace + SIM Provenance Ledger Schema

From v0.1 day 1, every completed **Run** (or **Phase**) must emit an append-only structured record into Plinth's **Self-Improvement Memory (SIM)** store, combining `arXiv:2611.18856` provenance fields with `Built-in Harness` meter telemetry:

```json
{
  "trace_id": "uuidv7",
  "run_id": "run_...",
  "phase_id": "phase_...",
  "timestamp_utc": "2026-12-05T20:00:00Z",
  "provenance": {
    "model_id": "qwen/qwen3.5-35b-a3b",
    "inference_provider": "openrouter",
    "executor_type": "built_in_harness",
    "harness_version": "0.1.0",
    "capability_profile_id": "qwen3-hashline-v1",
    "capability_profile_version": "1.0.0",
    "domain": "coding_repair",
    "task_fingerprint": "sha256:...",
    "eval_round": 0
  },
  "outcome": {
    "status": "success | failed_task | failed_budget | failed_policy | aborted",
    "verifier_source": "gate_deterministic | human_approval | none",
    "failure_taxonomy": "none | schema_violation | boundary_leakage | edit_mismatch | tool_loop | context_overflow | timeout | policy_denied",
    "retry_count": 1,
    "first_pass_tool_parse_rate": 0.94
  },
  "meter": {
    "turns": 12,
    "input_tokens": 48200,
    "cached_input_tokens": 39100,
    "output_tokens": 3150,
    "cost_usd": 0.0184,
    "wall_clock_ms": 24300
  },
  "sim_delta": {
    "problem": "string | null (recurring harness bottleneck key, populated by offline miner)",
    "surface": "context | control | action | verification | null",
    "rationale": "string | null (why a candidate Harness/Capability Profile edit was proposed)",
    "predicted": "object | null (expected metric/failure shift prior to Probe)",
    "observed": "object | null (measured baseline vs. candidate delta post-Probe)",
    "disposition": "baseline | candidate | promoted | rejected | superseded"
  }
}
```

**Why this prevents single-model overfitting:** By indexing every trace and `sim_delta` against `(model_id, capability_profile_version, harness_version, failure_taxonomy)` and separating **Context/Control/Action/Verification** surfaces, post-v0.1 offline optimizers can distinguish *model-specific* patches (promoted into a scoped **Capability Profile**) from *universal* improvements (promoted into the **Built-in Harness**).

---

## 5. No-Alpha Stability Policy & Dependency Audit

Under Plinth's standing **No-Alpha Stability Policy** (GA/stable or actively maintained Beta only; zero Alpha, Preview, or Demo runtime dependencies):

| Referenced Artifact / Spec | Current Maturity (Late 2026) | Plinth Policy Decision |
| :--- | :--- | :--- |
| **`microsoft/FreeHand`** (`arXiv:2612.02442`, MIT) | Research reference implementation (Dec 2026). | **Study pattern only — do NOT depend on package.** Implement the 4 primitives natively in Plinth's Rust/TS **Built-in Harness**. |
| **`google-research/harness2`** (`arXiv:2610.14224`, Apache 2.0) | Experimental research framework (Oct 2026). | **Study pattern only — do NOT ship in v0.1 runtime.** Expose clean editable-surface seams and the v0.1 SIM trace schema for post-v0.1 offline integration. |
| **Self-Harness** (`arXiv:2606.09498`) & **SIM** (`arXiv:2611.18856`) | Academic research papers (June & Nov 2026). | **Pattern-only reference.** Adopt the SIM ledger schema fields in v0.1 telemetry; defer automated *Propose–Probe–Compose* loops to post-v0.1 offline jobs. |
| **MCP Spec `2025-11-25`** (`tools/list`, `list_changed`) | Published open protocol specification. | **Allowed behind clean adapter interface.** Prefer frozen static toolsets or meta-tool bridge to avoid mid-run cache invalidation. |
| **Agent Skills (`agentskills.io`)** | Open standard; core `SKILL.md` frontmatter (`name`, `description`, `compatibility`, `metadata`) is stable; `allowed-tools` marked *Experimental*. | **Adopt core progressive-disclosure spec** (`SKILL.md` + `.agents/skills`); gate `allowed-tools` behind deterministic **Runner** policy rather than relying on host-specific experimental semantics. |
| **Anthropic `defer_loading` / Beta headers** | Provider-specific beta/advanced feature. | **Optional adapter enhancement only** inside **Inference Gateway**; never required for open-weight or baseline **Runs**. |

---

## 6. Open Architectural Questions for Downstream Grilling

1. **Intra-Run Transcript Editing vs. KV Prefix Cache:** Freehand lets the model edit/prune its own conversation history mid-**Run**, which saves tokens on long trajectories but invalidates the KV cache *after* the pruned turn. Should Plinth restrict transcript pruning to explicit subtask boundaries (or **Phase** handoffs into fresh contexts) rather than arbitrary mid-turn rewrites?
2. **Edit Primitive Selection in Capability Profiles:** Should Plinth standardize on a single `hashline`-style anchor editor for all non-frontier **Capability Profiles**, or maintain per-family adapters (`apply_patch` vs. `str_replace` vs. `hashline`) keyed by `model_id`?
3. **MCP `list_changed` Handling Mid-Run:** When an external MCP server emits `notifications/tools/list_changed` mid-**Run**, should the **Built-in Harness** queue the delta strictly behind `mcp_bridge` (preserving the frozen prefix) and block newly added tools behind a **Deferred Approval** / **Runner** policy check?
4. **SIM Promotion & Rollback Gate:** Post-v0.1 offline *Propose–Probe–Compose* runs will generate candidate **Capability Profile** or **Built-in Harness** patches. What minimum multi-model regression suite (e.g., Inspect AI eval matrix across >=2 open-weight families) must pass before promoting a SIM `candidate` to `promoted`?

---

## References

1. Zeng, Z., et al. (2026). *Freehand: The Bitter Lesson Comes to Agent Harnesses*. [`arXiv:2612.02442`](https://arxiv.org/abs/2612.02442) · [`microsoft/FreeHand`](https://github.com/microsoft/FreeHand)
2. Xu, R., et al. (2026). *Harness²: Recursive Agent Harnessing for an Open World*. [`arXiv:2610.14224`](https://arxiv.org/abs/2610.14224) · [`google-research/harness2`](https://github.com/google-research/harness2)
3. Yu, X., et al. (2026). *Self-Improvement Memory Enables Continual Recursive Self-Improvement*. [`arXiv:2611.18856`](https://arxiv.org/abs/2611.18856)
4. Zhang, H., et al. (2026). *Self-Harness: Harnesses That Improve Themselves*. [`arXiv:2606.09498`](https://arxiv.org/abs/2606.09498)
5. Agent Skills Open Specification. [`agentskills.io`](https://agentskills.io)
6. Model Context Protocol Specification (`2025-11-25`). [`modelcontextprotocol.io`](https://modelcontextprotocol.io)
7. Bölük, C. (2026). *The Harness Problem* (hashline vs. `str_replace` / `apply_patch` edit-format evaluations across open-weight and frontier models).
8. NVIDIA Nemotron-3 Technical Documentation & NeMo Gym / OpenHands SWE-bench Verified evaluations (2026).
