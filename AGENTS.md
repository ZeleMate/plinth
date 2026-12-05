# Agent Instructions

## Vocabulary

Read [GLOSSARY.md](./GLOSSARY.md) before designing, writing specs, or naming concepts. Use canonical terms consistently and challenge fuzzy synonyms.

## Issue Tracker

This repository uses **GitHub Issues** as its issue tracker (`ZeleMate/plinth`) via the `gh` CLI.

- **Wayfinder map**: labelled `wayfinder:map`.
- **Wayfinder child tickets**: linked as GitHub sub-issues of the map, labelled with `wayfinder:research`, `wayfinder:grilling`, `wayfinder:prototype`, or `wayfinder:task`.
- **Blocking dependencies**: use GitHub's native issue dependencies (`blocked_by`).
- **Research outputs**: saved in `docs/research/<topic>.md` on throwaway `research/<name>` branches (pushed, no PR) unless explicitly promoted to `main`.
- **ADRs**: saved in `docs/adr/NNNN-<slug>.md` only for hard-to-reverse, non-obvious trade-offs.

## Standing Constraints

- **Public-from-day-1 hygiene**: Never commit API keys, tokens, credentials, private URLs, personal filesystem paths, or private operational context to commits, branches, or issues.
- **No-Alpha Stability Policy**: Depend only on GA/stable or actively maintained **Beta** components behind clean interfaces. **Zero Alpha, Preview, or Demo runtime dependencies** (design patterns may be studied without taking alpha packages as dependencies).
- **Repo template baseline (`ZeleMate/repo-template`)**: Once the implementation stack (working hypothesis: Rust core + TypeScript UI/SDK) is decided, retrofit this repository using `ZeleMate/repo-template` (`repo-adopt` / Copier with `Agentic app: yes`) to apply CI, SHA-pinned security scanning, OWASP LLM/Agentic Top 10 threat model, `docs/agent-policy.md`, and Inspect AI evals before production implementation begins.
- **Cloud-first, small-budget, local-capable**: Target a ~$5–$25/month always-on **Control Plane** + scale-to-zero cloud **Runners** (zero idle token burn), with a pluggable outbound-connecting local **Runner** for BYOS subscriptions and local models.
- **Minimal-by-default harness + SIM seams**: Keep the **Built-in Harness** Freehand-minimal by default, layer structured affordances via opt-in **Capability Profiles**, and emit structured traces compatible with **Self-Improvement Memory (SIM)** from v0.1.
- **Unified BYOK + strictly sanctioned BYOS**: Support open-weight/direct APIs (BYOK) via the **Built-in Harness** + **Inference Gateway**, and **Subscription Harness Adapters** (Claude Code, Codex, ACP, etc.) strictly via official sanctioned interfaces—never unofficial token extraction or ToS workarounds.
- **Deterministic security, privacy, and budgets**: Enforce **Runner** isolation, deny-by-default egress, credential brokering, **Artifact** visibility boundaries, and hard token/cost/time/quota caps deterministically outside the LLM.
