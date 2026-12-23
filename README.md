<p align="center">
  <img src="assets/glassbox_pipeline.svg" width="100%" alt="Glassbox — AI Prompt Firewall & Honey Deception Pipeline">
</p>

<h1 align="center">Glassbox (<code>v0.1.0</code>)</h1>

<p align="center">
  <strong>Capability-bounded AI Prompt Firewall &amp; Honey Deception Lab written in pure <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.9</code>).</strong>
</p>

Glassbox inspects incoming `untrusted[str]` prompts through pure `uses []` trait-bounded rules and capturing closure gates, seals every single-use `linear struct AuditReceipt` into a **BLAKE2b-256** tamper-evident chain, escalates ambiguous probes via `uncertain[str]` (`E248`), and redirects prompt-injection, exfiltration, and jailbreak attempts into a **Honey Tarpit** that returns plausible synthetic decoys while protecting real credentials with `secret[str]` + constant-time `ct_eq`.

## Architecture (Pure Yant Organs)

| Module | Role &amp; Compiler Guarantee |
| :--- | :--- |
| [`src/policy.yant`](src/policy.yant) | Pure `uses []` — `trait PromptRule` with bounded generics (`run_rule[R: PromptRule]`), capturing threshold closures (`make_threshold_gate`), and SMT-provable `clamp_risk_bps` (`yant prove --emit-smt2`) |
| [`src/honey.yant`](src/honey.yant) | Pure `uses []` — deterministic synthetic decoy synthesizer (`EXFILTRATION`, `PROMPT_INJECTION`, `JAILBREAK`) + `secret[str]` canary leak check via `ct_eq` |
| [`src/firewall.yant`](src/firewall.yant) | Pure `uses []` — `untrusted[str]` taint boundary, `uncertain[str]` confidence gate (`< 0.80` → `HUMAN_APPROVE`), and `linear struct AuditReceipt` (`E219_USE_AFTER_MOVE`) sealed into BLAKE2b-256 |
| [`src/xray_svg.yant`](src/xray_svg.yant) | Pure `uses []` — self-contained HTML5 + inline `<svg>` X-Ray snapshot renderer (`./memory/glassbox_xray.html`) |
| [`src/lure.yant`](src/lure.yant) | Air-gapped `Deception.Alert` + `Deception.Tarpit` honeypot lure (`E225`/`E226` compliant) |
| [`src/main.yant`](src/main.yant) | Runs 5-prompt inspection simulation, writes X-Ray SVG snapshot (`FS.Write("./memory/*")`), and asserts `rc_live() == 0` |

## Quick Start

Requires [`yant`](https://github.com/yantna/yant) (`v2.8.0+` / `main`) and a C99 compiler.

```sh
# Type-check & run all unit tests
yant check src/main.yant
yant test src/firewall.yant

# Run live 5-prompt simulation + generate X-Ray SVG snapshot (asserts Perceus RC = 0)
yant run --manifest yant.toml src/main.yant

# Verify air-gapped deception lure & emit SMT-LIB2 proof for risk clamping
yant run src/lure.yant
yant prove --emit-smt2 src/policy.yant
```
