<p align="center">
  <img src="./assets/logo.svg" width="76" height="76" alt="Rigor Logo" />
</p>

<h1 align="center">Rigor</h1>

<p align="center">
  <strong>Model-agnostic two-gate engineering delivery (<code>/rigor</code>) and standalone strongest-model audits (<code>/audit</code>) for Antigravity.</strong>
</p>

<p align="center">
  <a href="https://github.com/LAwLi3tCoding/rigor/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/platform-Antigravity-0EA5E9.svg" alt="Antigravity Plugin" />
  <img src="https://img.shields.io/badge/version-0.4.1-06B6D4.svg" alt="Version 0.4.1" />
  <img src="https://img.shields.io/badge/model%20lock--in-none-22C55E.svg" alt="Zero Model Lock-in" />
</p>

<p align="center">
  <a href="#why-rigor">Why Rigor</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#model-strategy--three-tier-routing">Model Strategy</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#commands--usage">Commands</a> ·
  <a href="#audit-quality-bar">Audit Bar</a>
</p>

---

**Rigor** is a lightweight, universal Antigravity plugin that separates **fast day-to-day execution** from **independent, cold-start deep-reasoning audits**.

Your main session stays on a fast, balanced frontier coding model for interactive planning, multi-turn clarification, and parallel implementation. At the two highest-leverage checkpoints—**before writing code** (Gate 1: Plan Audit) and **before shipping changes** (Gate 2: Diff Audit)—Rigor dynamically discovers the strongest deep-reasoning flagship model available in your Antigravity account and spawns a fresh, read-only `swarm` auditor with zero history bias.

---

## Why Rigor

Most engineering sessions fall into one of two extremes: running a single fast model all the way through, or locking the entire session into a heavy multi-model Orchestrator loop. Rigor occupies the practical sweet spot in between.

| Dimension | Single Balanced Model (e.g., Neon High alone) | Orchestrator Mode (Heavy Planner + Executor) | **Rigor (`/rigor` & `/audit`)** |
|---|---|---|---|
| **Everyday latency** | Fast | Slow (every plan/replan/handoff waits on heavy planner) | **Fast** (heavy model only runs at explicit gates) |
| **Quota / token efficiency** | Best | Heavy drain in long multi-turn sessions | **Balanced** (flagship quota spent strictly on high-leverage reviews) |
| **Independence & bias control** | Weak (self-review inherits coordinator assumptions) | Moderate (shared continuous orchestrator context) | **Strong** (cold-start read-only auditor, never forked from coordinator history) |
| **Pre-code design protection** | Depends on coordinator | Strong | **Strong** (Gate 1 blocks flawed abstractions before edits spread) |
| **Swarm compatibility** | Native | Overlaps with manual `/swarm` coordination | **Native** (reuses active `/swarm` board without nested orchestration) |
| **Idle overhead** | None | Always active while selected | **Zero** (progressive-disclosure skills only; no always-on rules) |

### Rigor vs. Orchestrator Mode

Orchestrator mode pairs a heavy planner with a lighter executor on every loop. That works well for unattended, single-shot planning runs, but creates real friction in interactive, multi-hour engineering work:

1. **Avoids paying heavy-model latency on routine turns**: Long engineering threads are full of naming confirmations, targeted file lookups, git operations, and test runs. Keeping a heavyweight planner in the critical path of every turn slows down iteration and burns rolling quota across huge growing contexts.
2. **Avoids executor downgrade loops**: Stepping the executor down to a medium-effort model on tightly coupled cross-file refactors often introduces missed callers or partial patches, causing frequent bounce-backs to the planner.
3. **No orchestration-on-orchestration**: When you already coordinate parallel workers via `/swarm`, Rigor integrates directly into the same swarm board instead of wrapping an extra orchestrator layer on top.

### Rigor vs. Running a Single Balanced Model (e.g., Neon High alone)

A fast frontier coding model (such as *Gemini 4 Neon (High)*) handles 90% of day-to-day implementation smoothly, yet hits predictable failure modes on large refactors, architecture merges, and strict contract changes:

1. **Eliminates confirmation bias**: Asking the same session that just wrote the plan or code to "review its own work" inherits the exact assumptions and shortcuts that caused the blind spot. Rigor spawns a **cold-start** auditor that reads only the requirements, plan, or real `git diff`.
2. **Catches top-level design mistakes before code spreads**: Gate 1 puts flagship reasoning *in front* of implementation—stopping broken abstractions, missing horizontal callers, or parallel duplicate state before 20+ files are edited.
3. **Keeps the main context clean**: Deep file inspection and multi-hypothesis reasoning happen inside the temporary auditor's own context window; only the distilled findings return to your coordinator thread.

---

## How It Works

```mermaid
flowchart LR
    P0["Phase 0: Model Roster<br/>Resolve & Announce<br/>Current / Flagship / Lightweight"] --> A["Phase 1: Coordinator<br/>(Current Model)<br/>Checklist, Plan & Gate Decision"]
    A -->|High-risk / Arch / Multi-slice| B["Phase 2: Gate 1<br/>Plan & Routing Audit<br/>(Cold-Start R1 / Warm R2 Flagship)"]
    A -->|Focused clear-direction fast path| C
    B -->|P0 / P1 -> Warm R2| A
    B -->|PASS| C["Phase 3: Implementation<br/>Single Slice Direct or Native Swarm<br/>(Current + Lightweight Parallel)<br/>Post-Merge Serial Verify & Pre-Flight"]
    C --> D["Phase 4: Gate 2 (Mandatory)<br/>Diff & Completeness Audit<br/>(Cold-Start R1 / Warm R2 Flagship)"]
    D -->|P0 / P1 -> Warm R2| C
    D -->|PASS| E["Phase 5: Teardown<br/>Kill Workers & Report"]
```

### Swarm Coexistence & Native Parallel Development

Rigor is built directly on Antigravity's native `swarm` coordination model:

- **In a fresh conversation**: `/rigor` or `/audit` initializes a swarm automatically, runs cold-start read-only auditors with `workspace: "inherit"` (zero clone/merge cost), and tears down finished temporary workers when done.
- **In an active `/swarm` session**: Rigor detects and reuses the existing swarm board without disturbing unrelated active workers.
- **Single slice vs. multi-slice parallel execution**:
  - **Single small slice or tightly coupled edits**: implemented directly in the coordinator session (no worker startup/merge overhead).
  - **Multi-slice parallelizable work**: shared contracts land serially first on the Current model, then independent slices fan out via native `swarm` `add` (`tasks: [...]` for homogeneous sharded slices or parallel named workers for heterogeneous domains) with `workspace: "share"` and disjoint file ownership. Mechanical or fully specified slices route to the **Lightweight** model, while core/complex slices inherit the **Current** model. All worker edits land into the unified working copy and pass **sequential** verification before Gate 2.

---

## Model Strategy & Three-Tier Routing

Rigor never hardcodes specific model versions. During **Phase 0**, Rigor inspects any explicit tier/capability metadata returned by `swarm` `models` first; when the catalog returns only alphabetically sorted IDs, display names, and quotas, Rigor applies **non-exhaustive tier classification signals** (never guessing capability from alphabetical order or `xhigh` labels; verifying unknown codenames via live docs or a 1-line check) and announces the exact three-tier roster in chat:

| Role | Responsibility | Tier Signals & Selection Rule |
|---|---|---|
| **Current Model** | Coordinator, planning, shared contracts, core/complex implementation, single-slice edits | Your active session model (typically Mainline tier: `neon`, `opus`, `sol`; never mutated; complex workers inherit it when `model` is omitted) |
| **Flagship Model** | Gate 1 Plan/Routing Audit & Gate 2 Diff/Completeness Audit | Flagship tier (`carbon`, `astra`, `fable`, excluding `*orchestrator*`) -> Gemini-family tie-breaker (`carbon` first) -> highest available effort (`xhigh` > `high` > `medium` > `low`); falls back to Mainline only if no Flagship has quota |
| **Lightweight Model** | Mechanical/templated edits and Gate-1-approved detailed-spec parallel slices (`N/A` in audit-only modes) | Strictly lighter than Current: Flash/Lightweight tier (`helium`, `flash`, `haiku`, `terra`, `luna`, excluding `*orchestrator*`, `*lite*`, `*nano*`) at **at least `high` effort** (`xhigh` > `high`, never `medium`/`low`) -> Gemini-family tie-breaker (`helium`/`flash` first) -> safe fallback to Current model |

> **Example in a typical Antigravity environment:** With *Gemini 4 Neon (High)* as your active coordinator, Phase 0 resolves and displays:
> - **Current**: *Gemini 4 Neon (High)*
> - **Flagship**: *Gemini 4 Carbon (High)*
> - **Lightweight**: *Gemini 4 Helium (XHigh / High)*
>
> You can override the Flagship auditor via `model=<id>` (or `auditor=<id>`) and the Lightweight executor via `light=<id>`. If a Lightweight worker drifts or hits a non-trivial logic `P0`/`P1`, Rigor automatically escalates that slice back to the Current model.

---

## Installation

### Option 1: Antigravity CLI (Recommended)

```bash
git clone https://github.com/LAwLi3tCoding/rigor.git
agy plugin install ./rigor
```

### Option 2: Manual Global Install

```bash
git clone https://github.com/LAwLi3tCoding/rigor.git ~/.gemini/config/plugins/rigor
```

The plugin activates automatically on your next turn and exposes `/rigor` and `/audit`. Manage it anytime from Antigravity's **Customizations** panel or via CLI:

```bash
agy plugin enable rigor
agy plugin disable rigor
```

### Updating

```bash
cd rigor && git pull && agy plugin install .
```

---

## Commands & Usage

| Command | Mode | Description |
|---|---|---|
| `/rigor <task>` | Adaptive Phase 0–5 | Announce 3-tier models -> plan & checklist -> Gate 1 (auto-triggered for arch/high-risk/multi-slice, skipped on focused clear tasks) -> implement & verify -> mandatory cold-start Gate 2 (warm R2) -> report. |
| `/rigor full <task>` | Full two-gate loop | Force both Gate 1 plan audit and Gate 2 diff audit regardless of task size. |
| `/rigor plan [target]` | Gate 1 only | Run only the independent pre-implementation plan audit. |
| `/rigor diff [range]` | Gate 2 only | Run only the independent post-implementation diff audit (single cold-start gate). |
| `/audit [target]` | Standalone (auto) | Auto-detects plan vs. diff from workspace state and runs a single cold-start read-only audit. |
| `/audit plan [target]` | Standalone plan | Independent read-only audit of a plan, RFC, or architecture design. |
| `/audit diff [range]` | Standalone diff | Independent read-only audit of uncommitted changes or a git range (`merge-base..HEAD`). |

### Examples

```text
/rigor Refactor the auth token refresh pipeline to support concurrent callers
/rigor plan Evaluate the proposed database migration before touching code
/rigor light=<fast-model-id> Migrate all 12 service configs to the new v2 schema
/audit diff
/audit diff origin/main..HEAD and fix
/audit plan model=<explicit-model-id>
```

---

## Audit Quality Bar

Both `/rigor` and `/audit` embed a strict **Findings-First Audit Bar** into every auditor brief to keep signal high, prevent silent shortcuts, and avoid noise:

- **Requirement completeness matrix**: Phase 1 locks a numbered Acceptance Checklist with concrete verifiable criteria; Gate 2 verifies every item on disk (`IMPLEMENTED` / `PARTIAL` / `MISSING` / `STUBBED`) with file/line citations. Missing, partial, stubbed, or silently downgraded core items are blocking `P0` defects.
- **Anti-laziness, anti-hallucination & verification integrity**: Audits directly against files on disk, actual `git diff`, and raw command outputs—flagging new `TODO`/`FIXME`/stubs, hardcoded mock returns, happy-path-only patches, weakened/skipped assertions, mock-only tests bypassing real code paths, or unverified API/config/test claims.
- **Evidence required**: Every finding must cite Severity (`P0` blocking / `P1` high / `P2` note), exact Location, Reachable Trigger, Consequence / Violated Contract, and Smallest Clean Fix—reporting all `P0`/`P1` issues in a single pass.
- **Horizontal impact & real flows**: Checks missed callers, sibling entrypoints, schema/config drift, and contract mismatches while rejecting synthetic edge cases unreachable through real callers.
- **Anti-bloat & concise output**: Flags speculative defensive coding, band-aid string/keyword hacks, silent error swallowing, dead code, and redundant parallel state; caps `P2` notes to 5 high-signal items and skips pure style nits.
- **Clear verdict**: Every audit concludes with `PASS`, `PASS_WITH_NOTES`, or `BLOCK`.

---

## Performance & Token Efficiency

Rigor keeps flagship latency and quota focused on genuine reasoning instead of redundant exploration or avoidable re-audits:

- **Factual context index**: Coordinators pre-package a strictly neutral starting map (changed files, `git diff --stat`, key symbols/callers, raw verification output) with zero self-justifications—cutting cold-start flagship search turns while requiring disk-first verification.
- **Fast pre-flight before Gate 2**: Coordinators run a quick deterministic check on the merged working copy (`git status --short`, Acceptance Checklist sanity check, leftover `TODO`/temp files, sequential verification pass) so cheap mistakes do not burn a flagship re-audit round.
- **Risk-adaptive Gate 1 (single-gate fast path)**: Focused, single-slice changes with a clear direction lock their Acceptance Checklist in Phase 1 and skip straight to implementation + mandatory cold-start Gate 2—cutting total turnaround in half while preserving independent verification. Architectural, contract, or multi-slice parallel changes still enforce Gate 1 (and `/rigor full` always runs both gates).
- **Cold-start R1, warm R2 delta re-audits**: R1 always starts cold (zero history bias) to catch author blind spots on disk, then stays `waiting` at zero idle cost. If R1 finds `P0`/`P1` defects, finish all confirmed fixes and wake the **same already-isolated R1 auditor** once promptly with delta-only updates (never re-pasting unchanged background) to verify closure directly on disk—maximizing KV cache hits without forcing extra git commits.
- **Prompt-cache hygiene**: Merges tiny mechanical edits into 2–4 thicker multi-turn slices instead of micro-sharding short-lived workers, orders shared rules/contracts at the **front** of `brief` with per-slice targets at the **tail** (`tasks`) for cross-worker prefix cache reuse, and bounds giant verification logs to protect the coordinator's hot cache.
- **Optional sharded diff audits**: For very large multi-domain diffs (e.g., 15+ files across cleanly separable subsystems), Gate 2 can fan out to 2–3 parallel cold-start read-only auditors by domain slice (every checklist item and cross-domain boundary assigned; strict logical-AND verdict) to cut wall-clock wait time and prevent long-context attention decay.
- **Run-scoped three-tier roster & call batching**: Phase 0 resolves Current / Flagship / Lightweight models once per `/rigor` run (batched with `swarm` `status`) and reuses them across all phases unless quota/escalation switches a worker.
- **Native swarm parallelization & Lightweight routing**: Multi-slice work fans out via native `swarm` `tasks`/domain workers (`workspace: "share"`), routing mechanical or fully specified slices to fast/flash high-effort models while keeping single small slices directly in the coordinator to avoid worker startup overhead.

---

## Boundaries & Guardrails

- **No silent model switching**: Rigor never changes your active session model and never silently downgrades an unavailable auditor to coordinator self-review.
- **No silent `P0`/`P1` dismissal**: Coordinators cannot quietly override a flagship auditor's `P0`/`P1` finding. Any disputed item must be backed by hard repository/runtime evidence and disclosed verbatim in the final report (or escalated to the user when a real trade-off exists).
- **Serialized post-merge verification**: Parallel execution workers never self-certify final readiness; all edits merge into the unified working copy and pass sequential verification before Gate 2.
- **Bounded iteration**: Automated fix-and-reaudit loops are capped at **2 rounds** (3 max for minor verification residuals) to prevent runaway quota burn; unresolved trade-offs escalate back to you.
- **Read-only by default on `/audit`**: `/audit` reports triaged findings without modifying files unless you explicitly ask to fix them (e.g., `/audit diff and fix`).
- **Clean worker lifecycle**: Temporary read-only auditors are terminated once their gate closes (including standalone `/rigor diff` and `/audit` runs); parallel execution workers are terminated right after landing into the unified working copy so Gate 2 fixes never bounce back into stale pre-merge worktrees.

---

## Repository Structure & Validation

```text
rigor/
├── plugin.json               # Antigravity plugin manifest
├── assets/logo.svg           # Plugin icon (128x128 transparent SVG)
├── skills/
│   ├── rigor/SKILL.md        # /rigor two-gate delivery workflow
│   └── audit/SKILL.md        # /audit standalone strongest-model audit
├── README.md
└── LICENSE
```

Verify the plugin strictly against Antigravity's loader before publishing changes:

```bash
agy plugin validate --strict .
```

---

## License

[MIT](./LICENSE)
