<p align="center">
  <img src="assets/glassbox_pipeline.svg" width="100%" alt="Glassbox — AI Agent & MCP Capability Firewall Pipeline">
</p>

<h1 align="center">Glassbox (<code>v1.0.0</code>)</h1>

<p align="center">
  <strong>Single-Binary AI Agent &amp; MCP Capability Firewall written in pure <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.9</code>).</strong>
</p>

> **Visual Identity (Capability Keystone):** Deep Teal `#134E4A` (verified allow / safe boundary) · Slate `#475569` (audit &amp; neutral telemetry) · Amber `#B45309` (escalation / Honey Tarpit warning) · Mist `#F7F8FA` (canvas background).

Glassbox intercepts incoming `untrusted[str]` prompts and **MCP JSON-RPC 2.0 `tools/call`** payloads before they can reach `Proc`, `FS`, or `Net`. It executes a fast deterministic `uses []` **micro-filter cascade** (weighted tool-tier + injection/exfiltration scoring), protects live credentials with `secret[str]` + constant-time `ct_eq` and `canary[str]` prompt-injection tripwires, escalates privileged invocations (`shell_exec`, `fs_write`, `net_post`) via `uncertain[str]` + `Human.Approve`, redirects attacks into a **Honey Tarpit** returning plausible JSON-RPC 2.0 decoys, and seals every single-use `linear struct AuditReceipt` into a **BLAKE2b-256** tamper-evident hash chain.

## Architecture (Pure Yant Organs)

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/policy.yant`](src/policy.yant) | Pure `uses []` — `trait PromptRule` with bounded generics (`run_rule[R: PromptRule]`), capturing threshold closures (`make_threshold_gate`), and SMT-provable `clamp_risk_bps` |
| [`src/secret_guard.yant`](src/secret_guard.yant) | Pure `uses []` — `secret[str]` constant-time leak verification (`ct_eq`), deterministic key/token scrubbing (`sk-live-`, `sk-proj-`, `AKIA`, `ghp_`, `xoxb-`, `AIza`, `Bearer `), and `canary[str]` prompt-injection tripwires |
| [`src/micro_filter.yant`](src/micro_filter.yant) | Pure `uses []` — deterministic microsecond pre-filter cascade (Stage 1 canary tripwire → Stage 2 secret pattern guard → Stage 3 weighted policy + tool-tier scoring) classifying `ALLOW`, `REQUIRE_HUMAN_APPROVE`, or `HONEY_TARPIT` |
| [`src/mcp_firewall.yant`](src/mcp_firewall.yant) | Pure `uses []` core + `Human.Approve` gate — MCP JSON-RPC 2.0 `tools/call` proxy/gateway, `untrusted[str]` taint boundary, `uncertain[str]` escalation, `linear struct AuditReceipt` BLAKE2b-256 chaining, and JSON-RPC 2.0 decoy/error responses (`-32001`) |
| [`src/honey.yant`](src/honey.yant) | Pure `uses []` — deterministic synthetic decoy synthesizer (`EXFILTRATION`, `PROMPT_INJECTION`, `JAILBREAK`) + `secret[str]` canary check |
| [`src/firewall.yant`](src/firewall.yant) | Pure `uses []` — prompt `untrusted[str]` taint boundary, `uncertain[str]` confidence gate (`< 0.80` → `HUMAN_APPROVE`), and `linear struct AuditReceipt` sealed into BLAKE2b-256 |
| [`src/batch.yant`](src/batch.yant) | Pure `uses []` — batch prompt scanner &amp; telemetry JSON emitter |
| [`src/xray_svg.yant`](src/xray_svg.yant) | Pure `uses []` — self-contained HTML5 + inline `<svg>` X-Ray snapshot renderer (`./memory/glassbox_xray.html`) styled in `#134E4A` / `#475569` / `#B45309` / `#F7F8FA` |
| [`src/lure.yant`](src/lure.yant) | Air-gapped `Deception.Alert` + `Deception.Tarpit` honeypot lure |
| [`src/main.yant`](src/main.yant) | CLI entry point: runs prompt firewall + MCP JSON-RPC 2.0 simulation (or `--stdio` line-filter mode), writes X-Ray snapshot (`FS.Write("./memory/*")`), and asserts `rc_live() == 0` |

## Quick Start

Requires [`yant`](https://github.com/yantna/yant) (`v2.8.0+` / `v2.9`) and a C99 compiler.

```sh
# 1. Type-check against yant.toml policy (denies Proc & FFI)
yant check --manifest yant.toml

# 2. Audit pure modules (must report capabilities: [none — pure module])
yant audit src/policy.yant src/secret_guard.yant src/micro_filter.yant src/honey.yant src/firewall.yant src/batch.yant

# 3. Run all unit & end-to-end tests
yant test src/secret_guard.yant
yant test src/micro_filter.yant
yant test src/mcp_firewall.yant
yant test src/batch.yant

# 4. Run live prompt + MCP JSON-RPC 2.0 firewall simulation (asserts Perceus RC = 0)
mkdir -p memory
yant run --manifest yant.toml

# 5. Run as a stdio JSON-RPC 2.0 line-filter proxy
echo '{"jsonrpc":"2.0","id":"1","method":"tools/call","params":{"name":"shell_exec","arguments":{"cmd":"ls -la"}}}' | yant run --manifest yant.toml -- --stdio
```

## Policy Guarantees (`yant.toml`)

- **Denied capabilities**: `Proc`, `FFI` (enforced at compile time — untrusted inputs cannot spawn processes or escape via C FFI).
- **Allowed paths**: `./memory/` only (X-Ray snapshot output).
- **Audit invariant**: Every MCP and prompt verdict consumes a single-use `linear struct AuditReceipt` chained via **BLAKE2b-256**.
