# Cloud Sandbox Providers, NVIDIA OpenShell Maturity, and Hybrid Local BYOS Runner Tunneling

**Status:** Research complete (Wayfinder Ticket #3)  
**Scope:** Evaluating **GA / Beta** scale-to-zero cloud **Runner** providers, **NVIDIA OpenShell** (`ai-openshell/openshell`) maturity, credential-injecting egress proxy patterns, and outbound-only local **BYOS Runner** tunneling under Plinth's ~$5–$25/month budget and strict **No-Alpha Stability Policy**.

---

## Executive Summary

1. **Primary Cloud Runner Recommendation (`GA` / `$5–$25/mo` fit):** Target **Cloudflare Containers & Sandboxes** (`GA`, April 2026; `$5/mo` Workers Paid base) and **Modal Sandboxes** (`GA`; `$0/mo` Starter with `$30/mo` free monthly credits) behind Plinth's pluggable **Runner** interface, with **Fly.io Machines** (`GA`; `$0` platform fee) as the fallback when static egress IPs or full KVM microVMs are required. **E2B** (`$150/mo` Pro floor for >1h continuous runtime and 100 concurrency) breaches Plinth's budget ceiling once Hobby credits end, and **Daytona Cloud** (`GA`, April 29, 2025) restricts per-sandbox `domainAllowList` overrides to **Tier 3+** organizations.
2. **NVIDIA OpenShell (`ai-openshell/openshell`) is Disqualified as a Runtime Dependency (`Disqualified-Alpha`):** Despite active `0.1.x` releases (`v0.1.0`, `v0.1.7`–`v0.1.9`) and CNCF Sandbox status, the upstream repository README explicitly classifies OpenShell as **Alpha software** ("single-player mode"), with Kubernetes Helm charts and Windows WSL 2 marked **experimental**. Plinth must **not** ship OpenShell as a runtime dependency, but **should mine** its `policy.yaml` and `Provider` credential-injection design.
3. **Zero-Trust Egress & Credential Isolation:** Untrusted tool code inside a **Runner** must never read raw API keys from environment variables or memory. Outbound traffic should be denied by default (`enableInternet: false` on Cloudflare; `OutboundPolicy` on Modal; `0.0.0.0/0` deny on E2B) and routed through an outer L7 proxy (**Cloudflare Outbound Worker**, **Modal `OutboundRoute.https()`**, or **Envoy / Stripe Smokescreen**) that injects authorization headers only for allowlisted hosts—paired with immutable read-only mounts for agent configs and sanitized `.git/hooks` / `core.hooksPath` handling.
4. **Local BYOS Runner Tunneling:** To let users attach an optional local **Runner** (for **Subscription Harness Adapters** such as Claude Code / Codex and local open-weight models) with zero open inbound firewall ports, use an **outbound-initiated gRPC bidirectional stream (or WSS) over mTLS** on port `443`—with optional **Tailscale `tsnet`** support for CGNAT traversal—paired with decoupled local **Executor** lifecycles, `10s` application heartbeats, and an explicit **Lease TTL** reconnection window.

---

## 1. Maturity Audit Table (No-Alpha Stability Policy)

Plinth's standing constraint permits **GA** or actively maintained **Beta** components behind clean interfaces and forbids **Alpha, Preview, or Demo** runtime dependencies.

| Candidate | Maturity Tier | Policy Verdict | Isolation Primitive | Baseline Monthly Floor | Compute / Idle Billing | Egress Filtering / Secret Injection | Key Caveat for Plinth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Cloudflare Containers & Sandboxes** | **GA** (Apr 2026); Filesystem Snapshots **Public Beta** | **Approved (Primary)** | MicroVM-backed Linux containers + Durable Objects | **$5/mo** (Workers Paid) | Active CPU only (`$0.000020`/vCPU-s); allocated RAM (`$0.0000025`/GiB-s) & disk (`$0.00000007`/GB-s) | `enableInternet: false` default; Outbound Worker acts as L7 proxy & header injector | Snapshots are Public Beta (pricing post-beta TBD); RAM/disk bill while alive unless stopped |
| **Modal Sandboxes** | **GA** (Sandboxes & `OutboundPolicy`); Secret Injection & Exit Snapshots **Beta** | **Approved (Primary)** | **gVisor** user-space kernel | **$0/mo** Starter (`$30/mo` credits); Team `$250/mo` | 3x non-preemptible rate (`~$0.00003942`/core-s, `~$0.00000667`/GiB-s); `$0` idle | `OutboundPolicy` + `OutboundRoute` (GA); TLS-decrypting Secret Injection (Beta) | Enabling `allow_tls_decryption=True` for secret injection **disables memory snapshots** |
| **Fly.io Machines** | **GA** | **Approved (Fallback)** | Firecracker microVMs | **$0/mo** (PAYG; no permanent free tier) | Per-second when started (`~$2.19–$6.70/mo` if 24/7 `shared-cpu-1x`); `$0` CPU/RAM when `stop`/`suspend`; `$0.15/GB-mo` rootfs/volumes | L3/L4 Network Policies + static egress IPs; needs proxy/sidecar for L7 domain filtering | Resumed `suspend` apps hit `ECONNRESET` on open sockets; requires reconnect logic |
| **Daytona Cloud** | **GA** (Apr 29, 2025) | **Conditional** | Linux containers (default) or Linux/Windows VMs | **$0/mo** PAYG (`$200` starter credit) | `$0.0504`/vCPU-hr, `$0.0162`/GiB-hr, `$0.000108`/GiB-hr disk; `<90ms` warm-pool start | `domainAllowList`, `networkAllowList`, `networkBlockAll`, `outboundProxyUrl` | **Tier 1 & 2** orgs cannot set per-sandbox allowlists (requires Tier 3+); containers clear RAM on stop |
| **E2B** | **GA** (core); Pause/Resume **Beta** lineage | **Budget Misfit** | Firecracker microVMs | `$0` Hobby (`$100` 1x credit); **$150/mo** Pro | `$0.000014`/vCPU-s (`$0.0504`/hr), `$0.0000045`/GiB-s (`$0.0162`/hr); `$0` when paused | `allowOut` / `denyOut` (`0.0.0.0/0` deny) with auto-allowed DNS (`8.8.8.8`); no static egress IPs | Hobby caps runtime at **1 hr** (20 concurrent); Pro's **$150/mo** floor breaks `$5–$25/mo` budget |
| **Fly.io Sprites** (`sprites.dev`) | **Sprites 1:** Baseline; **Sprites 2:** **Beta Preview** (`beta-2026-12-01`) | **Sprites 2 Disqualified**; Sprites 1 cautious | Hardware-isolated microVMs + persistent `ext4` | PAYG or `$20/mo` Adventurer (`$30` trial credit) | `$0.0385`/CPU-hr & `$0.021875`/GB-hr actual use; `$0.50/GB-mo` hot / `$0.02/GB-mo` cold disk | External DNS allowlist policy unreachable from inside Sprite | Sprites 2 Beta (`iad`-only, SSH control plane, forking) is **excluded from Fly SOC 2 / EU DPA** |
| **Self-Hosted Rootless Podman (5.x)** | **GA** | **Approved (Self-Host / Local)** | Rootless namespaces, cgroups, **Pasta** networking | `~$5–$10/mo` generic Linux VPS | Fixed VPS cost; no KVM required | Custom `iptables`/nftables + outer HTTP proxy sidecar | Shares host kernel; weaker multi-tenant isolation than microVMs |
| **Self-Hosted Firecracker (1.x) / Kata Containers (4.0)** | **GA** (Kata 4.0 Jul 2026 Rust `runtime-rs`) | **Deferred (Ops Overhead)** | Hardware KVM microVMs | Bare-metal / nested-KVM VPS (`>$15–$25/mo` typical) | Fixed host cost; `~28–100ms` snapshot restore | Custom `virtio-net` + netns + outer L7 egress proxy | High orchestration complexity (KVM + snapshot/egress control plane) for v0.1 |
| **NVIDIA OpenShell (`ai-openshell/openshell`)** | **Alpha** (`0.1.x` / `v0.1.7–0.1.9`; K8s & WSL2 experimental) | **Disqualified-Alpha** | Linux Landlock + seccomp + netns; macOS arm64 | Open-source (CNCF Sandbox) | Self-hosted | Supervisor + gateway `Provider` credential injection + `policy.yaml` | Explicitly labeled **Alpha ("single-player mode")** in README; pattern mining only |

---

## 2. Scale-to-Zero Cloud Sandbox Providers & Budget Analysis

Plinth targets **$5–$25/month** total infrastructure cost for a solo operator or small team: an always-on **Control Plane** plus scale-to-zero **Runners** that incur **zero compute or token burn** while an **Agent** sleeps or a **Run** pauses at a **Deferred Approval** **Gate**.

### A. Cold Start, Persistence, and Deferred Approval Semantics
A **Deferred Approval** suspends a **Run** for minutes, hours, or days until a human resolves the **Gate**. Across the audited **GA/Beta** providers, two suspension models emerge:

1. **MicroVM Memory + Filesystem Pause (`E2B`, `Fly Machines suspend`, `Daytona VM`, `Sprites`):**
   * **E2B:** Pauses memory + disk indefinitely at `$0` compute (`~4s/GiB` pause overhead, `~1s` resume); cold starts take `300–800ms`. Continuous active runtime resets across pause/resume cycles.
   * **Fly Machines:** `auto_stop_machines = "suspend"` snapshots CPU/RAM to persistent rootfs (`$0` compute, `$0.15/GB-month` disk) for fast resume, falling back to full `stop` cold boot if the snapshot is evicted during deployments. Resumed processes receive `ECONNRESET` on prior network sockets and must reconnect cleanly.
   * **Sprites (`sprites.dev`):** Enters a warm memory-frozen state after `~30s` of inactivity (`100–500ms` wake) and later drops to cold disk (`1–2s` wake, `$0.02/GB-month` cold storage). Note that **Sprites 2** (`beta-2026-12-01`) adds checkpoint forking and plain SSH control planes, but remains a `iad`-only Beta Preview outside Fly's SOC 2 / EU DPA coverage.
2. **Filesystem Persistence + Clean Process Restart (`Cloudflare`, `Modal`, `Daytona Containers`):**
   * **Cloudflare Containers (`GA`) & Sandbox SDK (`1.0` / `this.ctx.container`):** Spins up in milliseconds (`Container` instances driven by Durable Objects). Filesystem snapshots (`containerSnapshot`) entered Public Beta in 2026 for fast warm restores.
   * **Modal Sandboxes (`GA`):** Sub-second starts from cached images or filesystem/memory snapshots; **Exit Snapshots** (Beta) automatically persist disk state on `terminate()`, idle timeout, lifetime expiry, or OOM.
   * **Architectural Takeaway for Plinth:** Because Plinth's **Orchestrator** serializes **Run State** in the **Control Plane** and executes each **Phase** in a fresh or explicitly checkpointed context window, **filesystem-level persistence (git diff / Artifact snapshot + clean container stop) is safer and cheaper** across multi-day **Deferred Approvals** than maintaining volatile RAM snapshots.

### B. Budget Math ($5–$25/Month Envelope)
* **Cloudflare Containers & Sandboxes (`$5/mo` floor):** Workers Paid (`$5/mo`) includes `375 vCPU-minutes` (`6.25 vCPU-hours`), `25 GiB-hours` memory, `200 GB-hours` disk, and `1 TB` NA/EU egress (`$0.025/GB` after). Because CPU meters strictly on **active CPU cycles** (`$0.000020/vCPU-s` overage, `~$0.072/vCPU-hr`) rather than wall-clock wait time during LLM streaming, a **Built-in Harness** **Runner** idling on model API responses accrues minimal CPU cost (memory `$0.0000025/GiB-s` and disk `$0.00000007/GB-s` continue while the container is alive, so Plinth should stop containers on **Deferred Approval**).
* **Modal Sandboxes (`$0/mo` Starter floor):** Starter includes `$30/mo` in free compute credits and `1 TiB` egress (`$0.04/GiB` overage). At Modal's 3x non-preemptible rate (`~$0.00003942/core-s` or `~$0.1419/core-hr`, plus `~$0.00000667/GiB-s` or `~$0.024/GiB-hr`), `$30/mo` covers roughly `~150–180` hours of a `1-core / 1-GiB` burst **Runner** at zero base fee—ideal for solo operators, provided scale never forces an abrupt jump to the `$250/mo` Team floor.
* **E2B & Daytona Caveats:** E2B's `$0.0504/vCPU-hr` + `$0.0162/GiB-hr` usage rates are competitive, but Hobby's `1-hour` max session cap and Pro's **`$150/mo` non-credit subscription** disqualify E2B as a default small-budget backend. Daytona (`$0.0504/vCPU-hr`, `$0.0162/GiB-hr`, `$200` starter credit) is cost-viable for PAYG, but **Tier 1 & Tier 2** organizations cannot override org-level network rules with per-sandbox `domainAllowList` parameters.
* **Self-Hosted Linux VPS (`$5–$10/mo`):** **Rootless Podman 5.x** (`GA`, `pasta` rootless networking, no KVM required) runs cleanly on a single `$5–$10/mo` VPS for solo-tenant workloads, whereas self-hosted **Firecracker 1.x** or **Kata Containers 4.0** (`GA`, July 2026 Rust `runtime-rs`) require KVM/bare-metal hosts plus bespoke snapshot/egress control planes—deferrable until multi-tenant scale demands it.

### C. Provider-to-Executor Mapping Matrix
Plinth supports two distinct **Executor** classes whose **Runner** requirements differ:

| Executor Class | Best Primary Cloud Runner | Why It Fits | Main Constraint |
| :--- | :--- | :--- | :--- |
| **Built-in Harness** (BYOK / open-weight APIs via **Inference Gateway**) | **Cloudflare Containers & Sandboxes** (`GA`) or **Modal Sandboxes** (`GA`) | Active-CPU billing (Cloudflare) or `$0` idle + `$30/mo` Starter credits (Modal) minimize cost while waiting on LLM streaming; outer proxy keeps model/API keys outside the sandbox | Cloudflare snapshots are Public Beta; Modal `allow_tls_decryption=True` disables memory snapshots |
| **Subscription Harness Adapter** (Claude Code, Codex, ACP CLIs) | **Fly.io Machines** (`GA`) or **Local BYOS Runner** (outbound mTLS tunnel) | Full Linux microVM (Fly) or user's own workstation avoids gVisor edge cases and respects official CLI auth boundaries without extracting tokens | Fly requires an egress proxy sidecar for L7 domain allowlisting; local **Runners** require lease/reconnect handling |

### D. Reference Sandbox Configuration Patterns (From Primary Docs)
To ensure Plinth's **Runner** adapter interface maps cleanly onto **GA** provider primitives:

```typescript
// Cloudflare Containers / Sandbox SDK 1.0 (GA Apr 2026; Snapshots Public Beta)
const snapshotId = await this.ctx.storage.get<string>("snapshotId");
container.start({
  ...(snapshotId ? { containerSnapshot: { id: snapshotId } } : { image: "cloudflare/debian-trixie" }),
  entrypoint: ["sleep", "infinity"],
  enableInternet: false, // Deny-by-default; route approved calls via Outbound Worker proxy
});
```

```python
# E2B (GA core; Pause/Resume lifecycle) — clean interface, but $150/mo Pro floor limits budget fit
sandbox = Sandbox.create(
    timeout=1800,
    lifecycle={"on_timeout": "pause", "auto_resume": True},
    network={
        "deny_out": ["0.0.0.0/0"],
        "allow_out": ["api.github.com", "registry.npmjs.org"],
    },
)
```

---

## 3. NVIDIA OpenShell Maturity Audit & Policy Mining

**Verdict: Disqualified as a runtime dependency under Plinth's No-Alpha Stability Policy.**

### A. Maturity & Platform Facts (`ai-openshell/openshell`)
* **Project Lineage & Status:** Originally developed by NVIDIA and transitioned to the CNCF Sandbox under **`ai-openshell/openshell`** (Helm charts at `oci://quay.io/ai-openshell/charts/openshell`).
* **Release Cadence:** Active `0.1.x` tags (`v0.1.0`, `v0.1.7`, `v0.1.8`, `v0.1.9`) moving past earlier `v0.0.x` releases.
* **Explicit Alpha Classification:** The repository `README` classifies OpenShell as **Alpha software** limited to **"single-player mode"** (one developer, one environment, one gateway), explicitly warns that **Kubernetes Helm deployments** (minimum tested K8s `1.33`) are **experimental**, and marks **Windows WSL 2** support as **experimental**.
* **Platform Matrix:** Linux (Debian/RPM/Snap with Landlock LSM, seccomp, network namespaces), **macOS Apple Silicon (`arm64`)**, and experimental Windows WSL 2.

### B. Three Declarative Shapes to Mine for Plinth
While `openshell` itself cannot be a Plinth dependency, its `policy.yaml` and `Provider` specifications offer three battle-tested patterns for Plinth's **Runner** security boundary:

1. **Static Kernel Bounds vs. Hot-Reloadable Network Policy:** OpenShell locks `filesystem_policy`, `landlock` (`compatibility: best_effort`), and `process` (`run_as_user`/`run_as_group`) at sandbox creation, while keeping `network_policies` dynamically reloadable by an external trusted **Supervisor** process. Plinth can apply this exact split so a **Deferred Approval** can temporarily grant a single domain (`api.github.com`) without relaxing filesystem immutability.
2. **Binary-Attributed Egress Rules:** Rather than trusting any binary inside a sandbox that can hit an allowlisted domain, OpenShell binds `endpoints` to explicit executable paths (`binaries: [/usr/bin/curl, /usr/bin/node]`) verified out-of-band via `procfs`.
3. **External `Provider` Credential Profiles:** OpenShell models external services as `Provider` objects residing in the outer **Gateway/Supervisor** rather than inside the sandbox:

```yaml
# Conceptual pattern mined from ai-openshell/openshell Provider + policy.yaml
# (For Plinth policy design reference only — do not take alpha runtime dependency)
provider:
  id: github
  credentials:
    - name: api_token
      env_vars: [GITHUB_TOKEN]
      auth_style: bearer
      header_name: Authorization
  endpoints:
    - host: api.github.com
      port: 443
      protocol: rest
      access: read-only
      enforcement: enforce
  binaries: [/usr/bin/curl]
```

---

## 4. Credential-Injecting Egress Proxy & Workspace Immutability

### A. Isolating Credentials Outside the Runner
Prompt injection via untrusted repo files, issues, or fetched web pages can trick an **Executor** into exfiltrating any secret readable in `env` or `/proc/self/environ`. Plinth must enforce **zero raw credentials inside the Runner**:

* **Cloudflare Outbound Worker Pattern:** Launch containers with `enableInternet: false`. Route all permitted outbound HTTP/HTTPS calls through a companion **Outbound Worker** binding that verifies destination hostnames against the active **Phase** policy and injects real API tokens from Worker Secrets at the edge.
* **Modal `OutboundPolicy` + `Secret` Injection:** Configure `OutboundPolicy` with `OutboundRoute` rules ending in a default-deny (which also filters DNS queries to block DNS-tunneling exfiltration). For credentialed APIs, `OutboundRoute.https()` with `allow_tls_decryption=True` injects Modal `Secret` headers outside the gVisor boundary—noting that enabling TLS decryption disables memory snapshots on that sandbox.
* **Self-Hosted / Local Runners (Envoy / Stripe Smokescreen):** Place an outer HTTP `CONNECT` + L7 TLS-terminating proxy on the host side of the sandbox network namespace (e.g., **Stripe Smokescreen** to enforce domain ACLs and block SSRF to `169.254.169.254` / RFC1918 CIDRs, paired with an Envoy/forward proxy substituting dummy placeholder tokens for real secrets).

### B. Workspace Poisoning & Deferred Escape Defenses
Security research on AI coding agents shows that perimeter sandboxes alone fail against **deferred execution**, where an untrusted **Executor** writes payloads into writable workspace files that execute later in an unsandboxed host shell or CI pipeline:

* **Git Hook & Config Neutralization:** A compromised repo or prompt-injected tool call can write malicious scripts into `.git/hooks/*` or modify `.git/config` (`core.hooksPath`, `core.fsmonitor`, `attr.tree`) so that running `git status` or `git commit` outside the **Runner** executes attacker code.
  * *Defense:* Mount `.git/hooks` and `.git/config` read-only inside the **Runner** (or exclude `.git/` from promoted diffs), force `git config core.hooksPath /dev/null` and `core.fsmonitor false` on host/CI checkouts, and reject workspace **Artifacts** that touch `.git/` metadata.
* **Harness & MCP Config Immutability:** Native CLI sandboxes (e.g., Claude Code or Codex shell sandboxes) often confine spawned shell commands while built-in file tools or MCP servers run outside the child sandbox—and shells may still read `~/.ssh` or `~/.aws` unless explicitly denied.
  * *Defense:* Always run **Subscription Harness Adapters** inside a full OS/container/microVM **Runner**, mount `.claude/settings.json`, `.mcp.json`, and policy files read-only (`chmod 444` / RO bind mount), enable managed hook restrictions (`allowManagedHooksOnly` / `disableAllHooks` where supported), and separate read-only repo/config mounts from an ephemeral writable scratchpad.

---

## 5. Outbound Local BYOS Runner Tunneling Architecture

An optional user-hosted local **Runner** lets users execute **Subscription Harness Adapters** (Claude Code, Codex, ACP) or local models on a laptop or workstation without opening inbound firewall ports or configuring port forwarding behind CGNAT.

### A. Transport Selection: Outbound gRPC/WSS over mTLS (Primary) + Optional `tsnet`
* **Default Transport — Outbound gRPC Bidirectional Stream (or WSS) over mTLS (`443`):**
  * The local **Runner** initiates an outbound TLS connection to the cloud **Control Plane** on port `443`, multiplexing control commands (**Phase** dispatch, cancellation, **Gate** updates) and telemetry/log streams over HTTP/2 gRPC or WebSockets (`wstransport`), which traverse corporate proxies cleanly.
  * **mTLS** cryptographically binds each enrolled local **Runner** to a revocable client certificate issued during CLI enrollment, preventing unauthorized tunnel registration.
* **Optional Private-Mesh Transport — Tailscale `tsnet`:**
  * Embedding `tsnet` (Go) automates STUN NAT hole-punching and DERP relay fallback without managing manual keys (whereas raw WireGuard requires manual key distribution and `PersistentKeepalive = 25` behind NAT). Keep **mTLS gRPC/WSS** as the dependency-free default so users are not forced onto a Tailscale account.

### B. Mid-Run Disconnect/Reconnect, Heartbeats, and Leases
Workstations sleep, roam across Wi-Fi networks, or hit transient proxy drops mid-**Run**. To avoid losing work or creating zombie **Runs**:

```text
Local Runner                        Cloud Control Plane
     |--- Outbound gRPC/WSS (mTLS) -------->|  (Zero inbound firewall ports)
     |<== Dispatch Phase / Stream Logs ====>|
     |--- Heartbeat (10s: RunID, Seq) ----->|  Renew Lease TTL
     |                                      |
     x   [Wi-Fi Drop / Laptop Sleep]        |  Enter Grace Window (30-60s);
  (Local Executor keeps running!)           |  do NOT immediately fail Run
     |                                      |
     |--- Backoff + ReconnectSession ------>|  Check Lease TTL for RunID:
     |    (RunnerID, RunID, LastAckSeq)     |   - Valid  -> Rebind & replay
     |<== Rebind Stream / or CmdAbort ======|   - Expired -> CmdAbort orphan
```

1. **Decouple Local Process Lifespan from Socket Lifespan:** On stream `io.EOF` or `Unavailable`, the local **Runner** must **not** kill its active **Executor** subprocess; it keeps running while reconnecting with exponential backoff + jitter.
2. **Application Heartbeats & Lease TTL:** TCP keepalives miss deadlocked processes. The **Runner** sends explicit heartbeats (e.g., every `10s`) to renew a server-side **Lease TTL**. Missing heartbeats trigger a **Graceful Reconnection Window** (`30–60s` for active tool turns, or extended for **Deferred Approvals**) before the **Control Plane** marks the **Runner** lost.
3. **Idempotent Reconnect Handshake:** On reconnect, `ReconnectSessionRequest(RunnerID, ActiveRunID, LastAcknowledgedSeq)` lets the **Control Plane** rebind the stream without duplicating **Run State** transitions—or issue `CmdAbort` if the lease expired and the **Run** was already aborted or reassigned.
4. **Offline Persistence Across Deferred Approvals:** Because **Run State**, **Memory**, and the **Outbox** reside durably in the **Control Plane**, a local **Runner** can checkpoint workspace diffs before hitting a **Deferred Approval** **Gate** and disconnect cleanly; when the human approves hours later, the **Event Inbox** holds the resume event until the local **Runner** next connects.

---

## 6. Open Architectural Questions for Downstream Grilling (#9, #11)

1. **Snapshot Dependency vs. Clean Re-Hydration:** Since Cloudflare container filesystem snapshots remain **Public Beta** and Modal's `allow_tls_decryption=True` disables memory snapshots, should Plinth v0.1 standardize exclusively on **git-diff / Artifact re-hydration** across **Deferred Approvals** rather than provider-specific VM memory snapshots?
2. **Subscription Harness Adapter Execution Boundary:** Can **Subscription Harness Adapters** (Claude Code, Codex, ACP) run reliably under Cloudflare's container/Worker model and Modal's gVisor kernel, or should v0.1 route all **Subscription Harness Adapters** exclusively to **Fly.io Machines** or local **BYOS Runners**?
3. **Egress Proxy Ownership:** For **Built-in Harness** tool loops that need authenticated `git` or REST access (e.g., GitHub API), should Plinth build a single self-hosted **Envoy / Smokescreen** proxy sidecar shared across Fly/Podman/local **Runners**, or delegate L7 header injection natively to Cloudflare Outbound Workers and Modal `OutboundPolicy`?
4. **Local BYOS Runner Lease Timeout During Laptop Sleep:** What default **Graceful Reconnection Window** balances fast failure detection (`30–60s` for hung processes) against normal developer laptop lid-close/sleep (`5–30 minutes`) without creating orphaned **Runs**?
5. **Immutable Repo Verification Before Artifact Promotion:** Should the **Control Plane** enforce a deterministic diff/policy filter rejecting any **Runner** output touching `.git/`, `.claude/settings.json`, `.mcp.json`, or shell rc files even when the **Runner** itself uses read-only bind mounts?

---

## Sources
* Cloudflare Containers & Sandboxes GA (Apr 2026), Workers Paid pricing, `enableInternet`, Outbound Handlers, & Beta Snapshots: `https://developers.cloudflare.com/containers/`, `https://developers.cloudflare.com/sandbox/`, `https://blog.cloudflare.com/`
* Modal Sandboxes GA, Pricing, `OutboundPolicy`, Secret Injection (Beta), & Exit Snapshots (Beta): `https://modal.com/docs/guide/sandboxes`, `https://modal.com/pricing`
* Daytona Cloud GA (Apr 29, 2025), Pricing, Tier 1–4 Network Restrictions, & `domainAllowList`: `https://www.daytona.io/docs/`, `https://www.daytona.io/pricing`
* E2B Pricing, Pause/Resume Lifecycle, & `allowOut`/`denyOut` Network Config: `https://e2b.dev/pricing`, `https://e2b.dev/docs/`
* Fly.io Machines Pricing, `stop` vs. `suspend`, Network Policies, & Static Egress IPs: `https://fly.io/docs/machines/`, `https://fly.io/docs/about/pricing/`
* Fly.io Sprites (`sprites.dev`) & Sprites 2 Beta (`beta-2026-12-01` OpenAPI & SOC 2 scope): `https://sprites.dev/`, `https://fly.io/docs/sprites/`, `https://api.sprites.dev/openapi.json?version=beta-2026-12-01`
* NVIDIA OpenShell (`ai-openshell/openshell`) Alpha Status, Releases (`v0.1.x`), Policy YAML, & Provider Spec: `https://github.com/ai-openshell/openshell`, `https://github.com/ai-openshell/openshell/releases`
* Kata Containers 4.0 (Jul 2026 `runtime-rs`), Firecracker, & Rootless Podman 5.x (`pasta`): `https://katacontainers.io/`, `https://rootlesscontaine.rs/`
* Egress Credential Proxying, Git Hook Poisoning, & Outbound Worker Lease/Heartbeat Patterns: `https://github.com/stripe/smokescreen`, `https://tailscale.com/kb/1244/tsnet`, Temporal / distributed runner lease patterns
