# plinth

An open-source, cloud-first (local-capable), general-purpose **Always-On Agent Factory**, declarative **Workflow** **Orchestrator**, and **Freehand**-minimal **Built-in Harness** control plane.

Plinth unifies sleeping-by-default always-on **Agents** (**Event Inbox**, **Timers**, **Memory**, **Deferred Approvals**, **Outbox**) and declarative multi-**Phase** **Workflows** (`Phase` → `Artifact` → `Gate`) across **BYOK** direct model APIs (open-weight/open-source-model-first) and strictly sanctioned **Subscription Harness Adapters** (**BYOS**, such as Claude Code, Codex, and ACP agents), with Switchyard-compatible model routing, MCP/Skills/ACP support, and deterministic security, privacy, and budget controls.

## Status

Currently in **Wayfinding & Research** (`wayfinder:map` in GitHub Issues).

- **Target Cloud Envelope:** Small-budget cloud-first (~$5–$25/month baseline: sleeping **Agents** burn `$0` LLM tokens; scale-to-zero cloud **Runners** spin up per **Run**), plus an optional local **Runner** for BYOS subscriptions and local models.
- **Dependency Stability Policy:** Strict **No-Alpha** gate — GA/stable or actively maintained Beta dependencies only; zero Alpha, Preview, or Demo runtime dependencies.

## Key Documents

- [GLOSSARY.md](./GLOSSARY.md) — Canonical domain vocabulary.
- [AGENTS.md](./AGENTS.md) — Standing rules, tracker conventions, and architectural constraints.
- [SECURITY.md](./SECURITY.md) — Vulnerability disclosure and public-repo hygiene.
- `docs/research/` — Primary-source research syntheses (on `research/*` branches during wayfinding).
- `docs/adr/` — Architecture Decision Records (created lazily as hard-to-reverse trade-offs lock).
