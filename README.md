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
  <img src="https://img.shields.io/badge/version-0.2.0-06B6D4.svg" alt="Version 0.2.0" />
  <img src="https://img.shields.io/badge/model%20lock--in-none-22C55E.svg" alt="Zero Model Lock-in" />
</p>

<p align="center">
  <a href="#why-rigor">Why Rigor</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#model-strategy--tie-breaker-logic">Model Strategy</a> ·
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
    A["Phase 1: Coordinator<br/>(Active Session Model)<br/>Scope, Checklist & Plan"] --> B["Phase 2: Gate 1<br/>Plan Audit<br/>(Cold-Start Read-Only Flagship)"]
    B -->|P0 / P1 findings| A
    B -->|PASS| C["Phase 3: Implementation<br/>(Coordinator or Parallel Workers)<br/>Post-Merge Serial Verify & Pre-Flight"]
    C --> D["Phase 4: Gate 2<br/>Diff & Completeness Audit<br/>(Fresh Cold-Start Flagship / Sharded)"]
    D -->|P0 / P1 findings| C
    D -->|PASS| E["Phase 5: Teardown<br/>Kill Auditors & Report"]
```

### Swarm Coexistence

Rigor is built directly on Antigravity's native `swarm` coordination model:

- **In a fresh conversation**: `/rigor` or `/audit` initializes a swarm automatically, runs the cold-start read-only auditor with `workspace: "inherit"` (zero clone/merge cost), and tears down finished temporary auditors when done.
- **In an active `/swarm` session**: Rigor detects and reuses the existing swarm board without disturbing active workers. During `/rigor`, large separable edits can fan out to parallel execution workers (inheriting the coordinator's active model with `workspace: "share"` for safe concurrent edits); all worker edits are landed into the unified working copy and verified **sequentially** before Gate 2 audits the unified diff.

---

## Model Strategy & Tie-Breaker Logic

Rigor contains **zero hardcoded model versions or codenames** in its skills. It separates the coordinator role from the auditor role so your workflow automatically improves as new models launch.

### Recommended Coordinator Model (Active Session)

Keep your active Antigravity session on a **fast, balanced frontier coding model**—for example, **Gemini 4 Neon (High)** or an equivalent high-speed coding model available in your account.

- Fast enough for high-frequency back-and-forth clarification, repository exploration, and parallel worker coordination.
- Strong enough to execute multi-file changes cleanly without triggering constant rework.
- Rigor never mutates or overrides your active session model setting.

### Automatic Auditor Selection & Tie-Breaker Rules

Before launching any auditor worker (unless you explicitly pass `model=<model-id>`), Rigor calls `swarm` (`action: "models", all: true`) to inspect your live model catalog and remaining quotas, then picks the auditor in this exact deterministic order:

1. **Exclude composite orchestrators**: Filter out wrapper presets (such as `*orchestrator*`). An auditor must be a single direct reasoning model.
2. **Rank by flagship capability tier before effort label**: Always select the **heaviest, highest-capability deep-reasoning flagship tier** over balanced, fast, lightweight, mini, or flash tiers—even if a lighter model exposes a higher effort label (e.g., a lighter tier with `xhigh` never outranks a heavier flagship whose top tier is `high`).
3. **Tie-breaker across top-tier flagship families**: When multiple top-tier flagship deep-reasoning models are available with remaining quota, **prefer the Gemini-family flagship first**; if no Gemini flagship is available or it hits quota/capacity, automatically fall back to the strongest available flagship deep-reasoning model from another provider.
4. **Pick the highest available effort tier**: On the chosen flagship model, select its maximum available reasoning effort tier (`xhigh` > `high` > `medium` > `low`).

> **Example in a typical Antigravity environment:** With *Gemini 4 Neon (High)* as your active coordinator, Rigor's dynamic selection resolves to *Gemini 4 Carbon (High)* for Gate 1 and Gate 2 audits (skipping composite orchestrators and lighter `xhigh` tiers), and transparently steps down to the next strongest flagship if quota runs out mid-audit.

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
| `/rigor <task>` | Full 5-phase loop | Scope & plan -> Gate 1 plan audit -> implement & verify -> Gate 2 diff audit -> cleanup & report. |
| `/rigor plan [target]` | Gate 1 only | Run only the independent pre-implementation plan audit. |
| `/rigor diff [range]` | Gate 2 only | Run only the independent post-implementation diff audit. |
| `/audit [target]` | Standalone (auto) | Auto-detects plan vs. diff from workspace state and runs a single cold-start read-only audit. |
| `/audit plan [target]` | Standalone plan | Independent read-only audit of a plan, RFC, or architecture design. |
| `/audit diff [range]` | Standalone diff | Independent read-only audit of uncommitted changes or a git range (`merge-base..HEAD`). |

### Examples

```text
/rigor Refactor the auth token refresh pipeline to support concurrent callers
/rigor plan Evaluate the proposed database migration before touching code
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
- **Delta-focused re-audits (`r2`)**: Follow-up re-audits target R1's `P0`/`P1` closure, incremental fix diff, regression blast radius, and Acceptance Checklist integrity without re-exploring untouched files from scratch.
- **Optional sharded diff audits**: For very large multi-domain diffs (e.g., 15+ files across cleanly separable subsystems), Gate 2 can fan out to 2–3 parallel cold-start read-only auditors by domain slice to cut wall-clock wait time and prevent long-context attention decay.
- **Run-scoped model reuse & call batching**: Resolves the strongest auditor model once per `/rigor` run (reused across Gate 1, Gate 2, and re-audits unless quota switches) and batches independent `swarm`/git checks.

---

## Boundaries & Guardrails

- **No silent model switching**: Rigor never changes your active session model and never silently downgrades an unavailable auditor to coordinator self-review.
- **No silent `P0`/`P1` dismissal**: Coordinators cannot quietly override a flagship auditor's `P0`/`P1` finding. Any disputed item must be backed by hard repository/runtime evidence and disclosed verbatim in the final report (or escalated to the user when a real trade-off exists).
- **Serialized post-merge verification**: Parallel execution workers never self-certify final readiness; all edits merge into the unified working copy and pass sequential verification before Gate 2.
- **Bounded iteration**: Automated fix-and-reaudit loops are capped at **2 rounds** (3 max for minor verification residuals) to prevent runaway quota burn; unresolved trade-offs escalate back to you.
- **Read-only by default on `/audit`**: `/audit` reports triaged findings without modifying files unless you explicitly ask to fix them (e.g., `/audit diff and fix`).
- **Clean worker lifecycle**: Temporary read-only auditors are terminated once their gate closes; execution workers are only terminated after their edits are safely merged into the working copy.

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
