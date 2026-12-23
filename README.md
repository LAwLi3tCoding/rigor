<p align="center">
  <img src="./assets/logo.svg" width="76" height="76" alt="Rigor Logo" />
</p>

<h1 align="center">Rigor</h1>

<p align="center">
  <strong>Model-agnostic engineering delivery (<code>/rigor</code>) and standalone Flagship audits (<code>/audit</code>) for Antigravity — three-tier model routing, risk-adaptive gates, native swarm parallelization, and warm-cache re-audits.</strong>
</p>

<p align="center">
  <a href="https://github.com/LAwLi3tCoding/rigor/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/platform-Antigravity-0EA5E9.svg" alt="Antigravity Plugin" />
  <img src="https://img.shields.io/badge/version-0.4.1-06B6D4.svg" alt="Version 0.4.1" />
  <img src="https://img.shields.io/badge/model%20lock--in-none-22C55E.svg" alt="Zero Model Lock-in" />
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#why-rigor">Why Rigor</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#three-tier-model-routing">Model Routing</a> ·
  <a href="#audit-bar--guardrails">Audit Bar</a> ·
  <a href="#performance--cache-hygiene">Performance</a> ·
  <a href="#commands--usage">Commands</a>
</p>

---

**Rigor** is a lightweight Antigravity plugin that pairs fast everyday coding with independent, disk-first Flagship audits — without locking you into a heavy Orchestrator loop or letting parallel `/swarm` workers rubber-stamp incomplete code.

- **Upfront three-tier model routing**: Dynamically resolves and announces **Current** (coordinator & core edits), **Flagship** (independent read-only audits), and **Lightweight** (high-effort Flash tier for mechanical/detailed parallel slices).
- **Risk-adaptive Gate 1 + mandatory Gate 2**: Runs pre-code Gate 1 on architectural, contract, or multi-slice changes; fast-paths focused clear-direction edits straight to implementation + mandatory cold-start Gate 2.
- **Cold-start R1, warm R2**: R1 always starts cold (zero history bias) to catch author blind spots on disk; R2 reuses the waiting R1 auditor with delta-only updates to hit warm KV cache instead of re-reading the repo from scratch.
- **Completeness & anti-laziness verification**: Gate 2 grades every numbered Acceptance Checklist item directly against files on disk (`IMPLEMENTED` / `PARTIAL` / `MISSING` / `STUBBED`) and blocks stubs, mock-only tests, hallucinations, and silent `P0`/`P1` dismissals.

---

## Quick Start

### Install

```bash
# Option 1: Antigravity CLI (Recommended)
git clone https://github.com/LAwLi3tCoding/rigor.git
agy plugin install ./rigor

# Option 2: Direct global install
git clone https://github.com/LAwLi3tCoding/rigor.git ~/.gemini/config/plugins/rigor
```

The plugin activates on your next turn and exposes `/rigor` and `/audit` (zero always-on rules; zero idle overhead). Manage or update anytime:

```bash
agy plugin enable rigor
agy plugin disable rigor
cd rigor && git pull && agy plugin install .
```

### Everyday Usage

```text
/rigor Refactor the auth token refresh pipeline to handle concurrent callers
/rigor full Redesign the storage schema and migrate all service adapters
/audit diff
```

---

## Why Rigor

| Dimension | Single Balanced Model | Raw `/swarm` | Orchestrator Mode | **Rigor (`/rigor` & `/audit`)** |
|---|---|---|---|---|
| **Everyday latency** | Fast | Fast | Slow (heavy planner on every turn) | **Fast** (Flagship only at explicit gates; focused tasks skip Gate 1) |
| **Quota & cache efficiency** | Best | Variable | Heavy drain | **High** (warm R2 reuse, Flash-tier parallel slices, prefix-stable briefs) |
| **Independence & bias control** | Weak (self-review) | Weak (same-tier workers self-certify) | Moderate (shared context) | **Strong** (cold-start read-only Flagship R1; no silent `P0`/`P1` dismissal) |
| **Completeness & anti-laziness** | Unchecked | Prone to partial merges & test collisions | Depends on planner | **Enforced** (Acceptance Matrix on disk + serialized post-merge verification) |
| **Parallel execution** | Manual | Native, unguarded | Overlaps with `/swarm` | **Native `/swarm`** (shared contract -> disjoint `share` fan-out -> serial verify) |
| **Idle overhead** | None | None | Always active | **Zero** (progressive-disclosure skills only) |

---

## How It Works

```mermaid
flowchart TD
    P0["Phase 0: Model Roster — Resolve & announce Current / Flagship / Lightweight"]
    P1["Phase 1: Coordinator — Scope, numbered Acceptance Checklist & Gate 1 decision"]
    G1["Phase 2 (Gate 1): Cold-Start Flagship Plan & Routing Audit — Warm R2 on P0/P1"]
    P3["Phase 3: Implementation — Single slice direct, or native Swarm parallel (Current + Lightweight)<br/>Post-merge teardown -> Serial verification -> Fast Pre-Flight"]
    G2["Phase 4 (Gate 2, Mandatory): Cold-Start Flagship Diff & Completeness Audit — Warm R2 on P0/P1"]
    P5["Phase 5: Cleanup & Report — Final diff, Acceptance Matrix, verification & any disputed P0/P1"]

    P0 --> P1
    P1 -->|"Arch / Contract / Multi-slice / full"| G1
    P1 -->|"Focused clear-direction fast path"| P3
    G1 -->|PASS| P3
    P3 --> G2
    G2 -->|PASS| P5
```

### What a Run Looks Like

```text
Phase 0 Model Roster:
- Current Model (Coordinator / Core Implementation): gemini-4-neon-high
- Flagship Model (Gate 1 & Gate 2 Independent Audit): gemini-4-carbon-high
- Lightweight Model (Mechanical / Detailed Parallel Slices): gemini-helium-xhigh

Gate 2 Acceptance Matrix (Verified on Disk):
| ID | Status      | Evidence                           |
|----|-------------|------------------------------------|
| A1 | IMPLEMENTED | src/auth/refresh.ts:42-89          |
| A2 | IMPLEMENTED | src/auth/lock.ts:15-61             |
| A3 | IMPLEMENTED | tests/auth/refresh.test.ts:104-148 |
Verdict: PASS
```

---

## Three-Tier Model Routing

Rigor never hardcodes model versions. In **Phase 0**, it calls `swarm` (`action: "models", all: true`) in parallel with `swarm` `status`, inspects explicit tier metadata first when available, and otherwise applies non-exhaustive tier classification signals (never guessing capability from alphabetical order or `xhigh` labels; verifying unknown codenames via live docs or a 1-line check):

| Role | Responsibility | Tier Signals & Selection Rule |
|---|---|---|
| **Current Model** | Coordinator, planning, shared contracts, core/complex edits, single-slice work | Your active session model (typically Mainline: `neon`, `opus`, `sol`; never mutated; complex workers inherit it when `model` is omitted) |
| **Flagship Model** | Gate 1 Plan/Routing Audit & Gate 2 Diff/Completeness Audit | Flagship tier (`carbon`, `astra`, `fable`, excluding `*orchestrator*`) -> Gemini-family tie-breaker (`carbon` first) -> highest available effort (`xhigh` > `high` > `medium` > `low`); falls back to Mainline only if no Flagship has quota |
| **Lightweight Model** | Mechanical/templated edits & Gate-1-approved detailed-spec parallel slices (`N/A` in audit-only modes) | Strictly lighter than Current: Flash/Lightweight tier (`helium`, `flash`, `haiku`, `terra`, `luna`, excluding `*orchestrator*`, `*lite*`, `*nano*`) at **at least `high` effort** (`xhigh` > `high`, never `medium`/`low`) -> Gemini-family tie-breaker (`helium`/`flash` first) -> safe fallback to Current |

> **Example:** With *Gemini Neon (High)* active, Phase 0 resolves **Current** = `gemini-4-neon-high`, **Flagship** = `gemini-4-carbon-high`, and **Lightweight** = `gemini-helium-xhigh`. Override anytime via `model=<id>` (or `auditor=<id>`) and `light=<id>`. If a Lightweight worker drifts or triggers a non-trivial logic `P0`/`P1`, Rigor automatically escalates that slice back to Current.

---

## Audit Bar & Guardrails

Both `/rigor` and `/audit` enforce the same disk-first **Findings-First Audit Bar**:

- **Disk-first truth & completeness matrix**: Auditors verify every claim directly against files on disk, `git diff`, and raw command outputs. Missing, partial, stubbed, or silently downgraded core Acceptance Checklist items are blocking `P0` defects.
- **Anti-laziness & verification integrity**: Flags new `TODO`/`FIXME`/empty handlers, hardcoded mock returns in production paths, happy-path-only patches skipping sibling callers, weakened/skipped assertions, mock-only tests bypassing modified code, and unsupported API/config/test claims.
- **High-signal findings & anti-bloat**: Every finding cites Severity (`P0`/`P1`/`P2`), Location, Reachable Trigger, Violated Contract, and Smallest Clean Fix—reporting all `P0`/`P1` issues in one pass, rejecting unreachable synthetic edge cases, flagging defensive band-aids, and capping `P2` notes at 5 items.
- **No silent `P0`/`P1` dismissal**: Coordinators cannot quietly drop a Flagship `P0`/`P1`. Any disputed item must be refuted with hard repo/runtime evidence and disclosed verbatim in the final report (or escalated to the user).
- **Serialized post-merge verification & clean worker lifecycle**: Parallel `workspace: "share"` workers never self-certify readiness; all edits merge into the unified working copy, Phase 3 execution workers are terminated immediately after landing (preventing stale-worktree fix loops), and full verification runs sequentially before Gate 2.
- **Bounded iteration & safe defaults**: Automated fix/re-audit loops cap at **2 rounds** (3 max for minor verification residuals); `/audit` is strictly read-only unless fixing is explicitly requested; Flagship audits never silently fall back to coordinator self-review.

---

## Performance & Cache Hygiene

- **Risk-adaptive Gate 1 & single-slice direct execution**: Focused single-slice changes with a clear direction skip Gate 1 and run directly in the coordinator (zero worker startup/merge tax), relying on mandatory cold-start Gate 2 to cut turnaround in half.
- **Warm R2 delta re-audits**: R1 starts cold and stays `waiting` at zero idle cost. After all confirmed R1 fixes finish, a single batched delta-only wakeup reuses the same R1 auditor—hitting its warm KV cache and re-reading only modified files/diffs on disk (without forcing extra git commits when uncommitted).
- **Prefix-stable native `swarm` parallelization**: Merges tiny 1–2 turn mechanical edits into 2–4 thicker multi-turn slices instead of micro-sharding short-lived workers, and places shared rules/contracts/Audit Bar at the **front** of `brief` with per-slice targets at the **tail** (`tasks`) for cross-worker prefix cache reuse.
- **Low-turn exploration & bounded logs**: Neutral factual context indexes cut cold-start Flagship search turns; fast Pre-Flight checks catch cheap mistakes before Gate 2; optional domain-sharded Gate 2 (2–3 parallel auditors with strict logical-AND verdict) handles 15+ file multi-domain diffs; giant verification logs redirect to temporary files to keep coordinator hot cache lean.

---

## Commands & Usage

| Command | Mode | Description |
|---|---|---|
| `/rigor <task>` | Adaptive Phase 0–5 | Announce 3-tier models -> plan & checklist -> Gate 1 (auto for arch/contract/multi-slice; skipped for focused clear tasks) -> implement & verify -> mandatory Gate 2 (warm R2) -> report. |
| `/rigor full <task>` | Full two-gate loop | Force both Gate 1 plan audit and Gate 2 diff audit regardless of task size. |
| `/rigor plan [target]` | Gate 1 only | Run only the pre-implementation cold-start plan audit. |
| `/rigor diff [range]` | Gate 2 only | Run only the post-implementation cold-start diff & completeness audit. |
| `/audit [target]` | Standalone (auto) | Auto-detects plan vs. diff from workspace state and runs a standalone Flagship read-only audit. |
| `/audit plan [target]` | Standalone plan | Independent read-only audit of a plan, RFC, or architecture design. |
| `/audit diff [range]` | Standalone diff | Independent read-only audit of uncommitted changes or a git range (`merge-base..HEAD`). |

### Examples

```text
/rigor Refactor the auth token refresh pipeline to support concurrent callers
/rigor full Redesign the storage engine and migrate all service adapters
/rigor plan Evaluate the proposed database migration before touching code
/rigor diff origin/main..HEAD
/rigor light=<fast-model-id> Migrate all 12 service configs to the v2 schema
/audit diff
/audit diff origin/main..HEAD and fix
/audit plan model=<explicit-model-id>
```

---

## Repository Structure & Validation

```text
rigor/
├── plugin.json               # Antigravity plugin manifest
├── assets/logo.svg           # Plugin icon (128x128 transparent SVG)
├── skills/
│   ├── rigor/SKILL.md        # /rigor adaptive audited delivery workflow
│   └── audit/SKILL.md        # /audit standalone Flagship independent audit
├── README.md                 # Documentation (English)
├── README.zh-CN.md           # Documentation (简体中文)
└── LICENSE
```

Verify the plugin strictly against Antigravity's loader before publishing changes:

```bash
agy plugin validate --strict .
```

## License

[MIT](./LICENSE)
