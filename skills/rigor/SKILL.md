---
name: rigor
description: >-
  Run a model-agnostic engineering delivery workflow with upfront three-tier model selection
  (Current / Flagship / Lightweight), risk-adaptive Gate 1 plan audit, native swarm parallel
  execution, and mandatory cold-start Flagship Gate 2 diff & completeness audit (reusing the warm
  R1 auditor for fast delta re-audits instead of re-reading from scratch). Use when the user
  invokes /rigor or requests an audited engineering delivery loop.
---

# Rigor: Two-Gate Engineering Delivery Workflow

This skill orchestrates a closed-loop engineering delivery workflow on Antigravity without binding
to any specific model family or local environment. Before work begins, Rigor resolves and announces
a three-tier model roster (**Current**, **Flagship**, and **Lightweight**): the active main session
stays the coordinator, independent audits run as cold-start read-only swarm workers on the Flagship
model, and multi-slice parallel execution leverages native `swarm` fan-out with Lightweight workers
for mechanical or fully specified slices.

This skill explicitly authorizes using the `swarm` tool to discover models, spawn read-only auditor
workers and parallel execution workers, switch models on quota/escalation, and clean up completed
workers.

## Mode Routing

Inspect the user's request right after `/rigor`:
- **`/rigor plan ...`** or request is solely to audit a plan before coding -> run **Phase 0** (mark Lightweight `N/A`) + **Gate 1 (Plan Audit)** (including auditor cleanup), then return control to the coordinator.
- **`/rigor diff ...`** or request is solely to audit existing changes -> run **Phase 0** (mark Lightweight `N/A`) + **Gate 2 (Diff Audit)** + **Phase 5 cleanup & report**, then return control to the coordinator.
- **`/rigor full ...`** -> run the full workflow with **both** Gate 1 and Gate 2 mandatory regardless of task size.
- **Otherwise** (default `/rigor <task>`) -> run **Phase 0 -> Phase 5** with **risk-adaptive Gate 1** (run Gate 1 for architectural, high-risk, or multi-slice parallel work; fast-path focused clear-direction changes straight to Phase 3 + mandatory cold-start Gate 2).

Optional user overrides:
- `model=<id>` or `auditor=<id>`: override the **Flagship** auditor model.
- `light=<id>`: override the **Lightweight** execution model.

## Phase 0: Model Tier Resolution & Upfront Announcement (Model-Agnostic)

Never hardcode or guess a specific model version or codename. At the start of every `/rigor` run:
1. Call `swarm` `action: "models", all: true` in parallel with `swarm` `action: "status"` to inspect live models, remaining quotas, and existing swarm state.
2. Resolve the three model roles dynamically (always using exact model names returned by `swarm` `models`; **never** infer capability tier from alphabetical order or from whether a model exposes `xhigh`):
   - **Tier Classification (metadata-first, heuristics fallback)**:
     - If `swarm` `models` returns explicit tier/capability metadata or descriptions, use those fields first alongside the user's tier boundaries below.
     - Otherwise (when `swarm` `models` returns only bare IDs, display names, and quotas), apply these non-exhaustive tier signals:
       - **Flagship tier**: `carbon`, `astra`, `fable`
       - **Mainline / Workhorse tier**: `neon`, `opus`, `sol`
       - **Flash / Lightweight tier**: `helium`, `flash`, `haiku`, `terra`, `luna` (excluding `*lite*`, `*nano*`)
     - If an unfamiliar codename appears without tier metadata and outside these signals, do **not** guess from alphabetical order or `xhigh` suffix—verify via live model docs or ask the user in one short line.
   - **Current Model** (coordinator, planning, shared contracts, core/complex edits, and single-slice tasks): the active session's current model (never mutated; execution workers inherit it when `model` is omitted).
   - **Flagship Model** (Gate 1 & Gate 2 cold-start read-only audits):
     1. **Exclude composite orchestrators**: ignore wrapper/orchestrator presets (e.g., `*orchestrator*`); must be a single direct model.
     2. **Capability tier before effort label**: pick from the **Flagship tier** (`carbon`, `astra`, `fable`) over Mainline or Flash tiers—even if a lower tier exposes a higher effort label (e.g., `carbon-high` always outranks `neon-xhigh`). Only fall back to the strongest available **Mainline** model (`neon`, `opus`, `sol`) if no Flagship model has remaining quota.
     3. **Family tie-breaker**: when multiple Flagship-tier models have remaining quota, prefer the **Gemini family** Flagship (`carbon`) first; otherwise fall back to the strongest available Flagship from another family (`astra`, `fable`). Among co-equal Flagships in the chosen family, prefer higher maximum reasoning effort (`xhigh` > `high`).
     4. **Highest effort on the chosen flagship**: select its highest available reasoning effort tier (`xhigh` > `high` > `medium` > `low`).
   - **Lightweight Model** (mechanical or detailed-spec slices during parallel Phase 3; mark `N/A (audit-only run)` for `/rigor plan` or `/rigor diff`):
     1. **Strictly lighter than Current**: Lightweight must be strictly lighter/faster than the Current Model—if the active session is already on a Flash/Lightweight tier or lighter, set Lightweight to `same as current model` immediately.
     2. **Exclude composite orchestrators and ultra-minimal text tiers**: ignore `*orchestrator*` as well as ultra-light/minimal tiers (`*lite*`, `*nano*`) that lack reliable multi-file editing accuracy.
     3. **Prefer Flash / Lightweight tier at high effort (`>= high`)**: match live models in the **Flash / Lightweight tier** (`helium`, `flash`, `haiku`, `terra`, `luna`) that have remaining quota at **`xhigh` or `high`** (`xhigh` > `high`; never select `medium` or `low`).
     4. **Family tie-breaker**: when multiple Flash/Lightweight models have remaining quota at `high` or `xhigh`, prefer the **Gemini family** Flash/Lightweight tier (`helium`, `flash`) first; otherwise pick the strongest available Flash/Lightweight tier at `high`/`xhigh` from another family (`haiku`, `terra`, `luna`).
     5. **Safe fallback**: if no Flash/Lightweight tier model has remaining quota at `high` or `xhigh`, set Lightweight to `same as current model` without downgrading to `medium`/`low`.
3. **Announce the resolved roster in chat before entering Phase 1**:
   - Current Model (Coordinator / Core Implementation): `<current-model>` (use the exact ID returned by `swarm` when exposed; otherwise state `active session model`—never guess a codename)
   - Flagship Model (Gate 1 & Gate 2 Independent Audit): `<flagship-model>`
   - Lightweight Model (Mechanical / Detailed-Spec Parallel Slices): `<lightweight-model>` (or `N/A (audit-only run)`)
4. **Reuse within the run**: reuse these exact resolved models across all phases without redundant `swarm` `models` calls. If quota or capacity interrupts a worker mid-run, use `swarm` `action: "model"` to step to the next best model in that role's tier and inform the user. Never silently fall back from Flagship audit to coordinator self-review.

## Swarm Coexistence Rules

Using the `swarm` `action: "status"` result from Phase 0:
- **No active swarm yet**: set a concise swarm title (`action: "title"`) before adding the first worker.
- **Active swarm already exists**: reuse it cleanly—never disrupt or kill unrelated existing workers. Before a Diff Audit, ensure all implementation workers have merged/landed their edits into the unified working copy (or pass the exact branch/commit range to audit).

## Full Workflow (Phase 1 -> Phase 5)

### Phase 1: Scope, Impact, Acceptance Checklist, and Execution Routing (Coordinator)
1. Inspect only the relevant code, contracts, callers, and tests to understand the real end-to-end flow.
2. Map **horizontal impact**: identify shared owners, callers, consumers, schemas, configs, and sibling entrypoints affected by the change.
3. Produce a concise, concrete implementation plan covering:
   - **Numbered Acceptance Checklist**: every core deliverable, hard constraint, and concrete verifiable criterion (exact thresholds, states, schemas, outputs, or boundaries—never vague "works properly"). This checklist becomes the binding contract for Gate 2.
   - Goal and behavior boundaries (what changes and what stays unchanged)
   - Root cause / architectural approach and canonical owner(s)
   - Concrete files to modify, add, or delete
   - **Execution & Model Routing Plan** (for multi-slice work): table listing `Slice | Owned Files (disjoint) | Stage (Serial Contract / Parallel Fan-out) | Model Tier (Current / Lightweight) | Reason`. For a single small slice or tightly coupled edit, explicitly note `Single slice — direct coordinator execution (no worker)`.
   - Verification plan (exact commands/tests to run)
4. If a requirement or product trade-off can only be decided by the user, clarify it before locking the plan.
5. **Gate 1 Routing Decision** (for default `/rigor <task>`):
   - **Run Gate 1 (Phase 2)** if **any** of the following holds: (a) architectural/multi-module design change or public API, schema, persistence, protocol, security/auth, or concurrency contract change; (b) multi-slice parallel swarm execution (Gate 1 locks shared contracts, disjoint file ownership, and Lightweight routing before fan-out); (c) ambiguous or wide-blast-radius refactor across many callers; or (d) user invoked `/rigor full` or asked for a pre-code plan audit.
   - **Skip Gate 1 (Single-Gate Fast Path -> Phase 3 + mandatory cold-start Gate 2)** when the change is focused, single-slice, and directionally clear with bounded local impact. Lock the numbered Acceptance Checklist in Phase 1, state in one line that Gate 1 is skipped for this focused change, and enforce the full cold-start Gate 2 diff & completeness audit after implementation.

### Phase 2: Gate 1 — Independent Plan Audit (Conditional, Cold-Start R1 / Warm R2)
1. Spawn a cold-start read-only auditor worker (`plan-auditor`) via `swarm` `add` using the **Flagship Model** from Phase 0:
   - `workspace`: `"inherit"` (read-only view of the workspace; no clone overhead)
   - **Omit `fork`** (cold start on R1—never pass coordinator reasoning history, to avoid anchor bias)
2. Write a strictly **neutral, factual `brief`** (no coordinator self-justifications, persuasion, or leading conclusions) containing:
   - Verbatim user requirements and constraints
   - The proposed plan, numbered Acceptance Checklist, and Execution & Model Routing Plan
   - **Factual Context Index** (to save flagship search turns): exact target file paths, key symbols, and already-located caller paths/lines—explicitly instructing the auditor to treat it only as a starting map, verify directly on disk, and inspect beyond it for missed callers
   - Audit scope reminder: verify both technical correctness AND whether parallel file boundaries have hidden coupling or any `Lightweight`-routed slice has hidden complexity that should stay on `Current`
   - Strict read-only rule: inspect files and git state freely, but **do not** edit files or mutate repo state
   - The **Findings-First Audit Bar** (below)
3. Triage every finding against actual code and requirements (keep `plan-auditor` alive in `waiting` state while triaging—it costs nothing while idle):
   - Accept confirmed `P0`/`P1` findings and revise the plan, Acceptance Checklist, and routing table (including upgrading any risky `Lightweight` slice back to `Current`).
   - **No silent `P0`/`P1` dismissal**: if you dispute a `P0`/`P1` as a false positive or out-of-scope, verify it with hard code/requirement evidence and record both the auditor's original finding and your evidence for the final report; if a genuine trade-off remains, escalate to the user instead of overriding.
   - **Warm R2 reuse (delta-only, single batched wakeup)**: if the plan changed substantially, resolve all confirmed R1 `P0`/`P1` items first, then run at most one follow-up round by **reusing the same waiting `plan-auditor`** promptly (keeping its KV cache hot). Send only R1's `P0`/`P1` checklist and the exact revised sections/deltas—do **not** re-paste unchanged plan sections already in R1's warm context—and instruct it to verify any newly referenced files on disk. Do **not** cold-start a brand-new auditor from scratch unless `plan-auditor` was killed/unavailable; if it hits quota, switch its model via `swarm` `action: "model"` to preserve its warm context.
4. Once Gate 1 clears (or escalates), `kill` `plan-auditor`.

### Phase 3: Native Swarm Parallel Implementation, Verification, and Pre-Flight
1. Execute the approved plan with minimal, clean changes:
   - **Single small slice or tightly coupled edits**: implement directly in the coordinator session on the Current Model—do **not** spawn an execution worker (avoids startup/merge overhead exceeding the gain).
   - **Multi-slice parallelizable work (native `swarm` fan-out / fan-in)**:
     - **Stage A — Shared contracts first (serial, Current Model)**: if parallel slices depend on shared interfaces, schemas, or types, land those shared contracts in the coordinator first and ensure they are visible in Stage B workers' `workspace: "share"` base (sync/verify on disk in worker briefs—never assume uncommitted edits automatically appear in a fresh worktree).
     - **Stage B — Native `swarm` parallel execution (`workspace: "share"`)**:
       - **Avoid micro-sharding (cache hygiene)**: merge tiny 1–2 turn mechanical edits into 2–4 thicker multi-turn slices instead of spawning many short-lived workers (maximizing intra-worker KV cache hits and minimizing cold prefill overhead).
       - **Homogeneous sharded slices** (same modification rule applied across multiple independent modules/directories/files): call `swarm` `add` once with native `tasks: [...]` + shared `brief` + `workspace: "share"` to spawn `<name>-1`..`<name>-<k>`. Put all shared rules, contracts, examples, and checklist items at the **front** of the shared `brief` unchanged and keep per-slice targets at the **tail** (`tasks`) to maximize shared-prefix cache hits across same-model workers.
       - **Heterogeneous domain slices** (distinct responsibilities such as backend, frontend, docs, tests): spawn named workers in parallel via `swarm` `add` (`workspace: "share"`).
       - **Strict file ownership**: every execution worker's `brief` must list its exact **Owned Files**, forbid editing unowned/shared files, and include the relevant Acceptance Checklist items and detailed spec from Phase 1.
       - **Tiered model routing**:
         - Omit `model` (inheriting **Current Model**) for core architecture, concurrency/state machines, auth/security, data consistency, root-cause debugging, or complex cross-cutting logic.
         - Pass `model: <lightweight-model>` (when distinct from Current Model) for Gate-1-approved **mechanical/templated edits** (cross-file renames, config/schema migrations, boilerplate/DTO/doc/i18n sync, standard unit tests from explicit cases) or **high-control detailed-spec slices** where target files, logic branches, and contracts are completely specified with zero architectural ambiguity.
       - **Auto-escalation**: if a Lightweight worker drifts off spec or repeatedly fails local checks, escalate that slice back to the Current Model (via `swarm` `action: "model"` or direct coordinator takeover) instead of letting it loop.
2. Do not add speculative fallbacks, duplicate parallel mechanisms, or defensive band-aids without a concrete reachable failure mode.
3. **Stage C — Unified landing, worker teardown & serialized verification**:
   - Never treat an execution worker's isolated self-report ("done / tests pass") as final verification.
   - Land/merge all parallel execution workers' edits into the main working copy first, then immediately `kill` the finished Phase 3 execution workers (avoiding stale `share` worktrees later).
   - Run the full planned verification commands **sequentially** on the unified working copy (preventing concurrent stateful test collisions and catching cross-worker integration breaks). Inspect actual raw output; for huge verbose logs (thousands of lines), redirect full logs to a temporary file (cleaned up before Phase 5) and keep only the exact command, exit code, summary lines, and failing snippets in the coordinator context to protect its hot cache from bloat.
4. **Fast Pre-Flight Check before Gate 2** (prevents avoidable flagship re-audit rounds):
   - Check `git status --short` and `git diff --stat` for stray temporary files, debug leftovers, or unintended edits.
   - Quickly cross-check every item on the Acceptance Checklist and scan new changes for leftover `TODO`/`FIXME`, stubs, or unrun verification commands. Fix obvious gaps immediately before launching Gate 2.

### Phase 4: Gate 2 — Independent Diff Audit (Mandatory, Cold-Start R1 / Warm R2)
1. Spawn a **fresh cold-start** read-only auditor (`diff-auditor`) on the **Flagship Model** from Phase 0 (`workspace: "inherit"`, no `fork`). Keep it alive in `waiting` state until Gate 2 passes or escalates.
   - **Large multi-domain diffs (optional sharding)**: keep a single auditor for small/medium diffs to conserve quota. When a unified diff spans many files across cleanly separable domains (e.g., 15+ files across distinct subsystems), you may spawn 2–3 parallel cold-start read-only auditors sliced by domain (preferring `tasks` with shared rules, Audit Bar, and requirements fixed at the **front** of `brief` and per-shard slice/files at the **tail** to maximize shared-prefix cache hits) to reduce wall-clock latency and long-context decay. Every Acceptance Checklist item and cross-domain contract boundary must be explicitly assigned to at least one shard, and overall Gate 2 verdict is strict logical AND (if any shard returns `BLOCK`, Gate 2 is `BLOCK`).
2. Write a strictly **neutral, factual `brief`** (no coordinator self-justifications, leading narratives, or worker summaries) containing:
   - Verbatim user requirements and the locked **numbered Acceptance Checklist** (in standalone `/rigor diff` mode with no prior Phase 1 checklist, pass the user's stated requirements/spec if available)
   - **Factual Context Index**: exact unified diff scope (staged, unstaged, relevant untracked files, and `merge-base..HEAD` when on a feature branch), `git diff --stat`, changed file list, and key caller paths—instructing the auditor to inspect real files and `git diff` directly on disk and never trust verbal claims
   - **Raw verification evidence**: exact commands executed on the unified working copy, exit codes, and bounded raw output (summary lines + failing snippets; redirect giant multi-thousand-line logs to a temp file rather than flooding context—never paraphrased "all tests passed" summaries)
   - Strict read-only rule and the **Findings-First Audit Bar** below
3. Triage findings objectively:
   - Fix confirmed `P0`/`P1` issues cleanly on the unified working copy (directly in the coordinator on the Current Model; only spawn fresh execution worker(s) from the latest unified state if fixes require large multi-slice rework—never route fixes back into stale pre-merge `share` worktrees) and re-run affected verification sequentially.
   - **No silent `P0`/`P1` dismissal**: never quietly drop a `P0`/`P1`. Either verify it false with hard repo/runtime evidence and disclose both the auditor's original finding and your rebuttal evidence in the Phase 5 report, or escalate unresolved trade-offs to the user.
   - **Warm delta re-audit (reuse `diff-auditor` for R2, single batched wakeup)**: if material code changed to address `P0`/`P1` findings, finish **all** confirmed R1 fixes and re-verification first, then wake the **same waiting `diff-auditor`** once promptly (or only the blocking shard auditor(s), plus any boundary shard if cross-domain contracts changed) instead of cold-starting a new auditor from scratch. Send only: (a) R1's `P0`/`P1` checklist, (b) the fix scope since R1 (exact fix commit range if committed, or exact list of files/hunks modified since R1 plus unified diff scope when uncommitted—do not create extra git commits just for R2) + bounded raw re-verification output, and (c) explicit instruction to **re-read the modified files and `git diff` directly on disk** (never trust claims that fixes worked) to verify R1 closure, regression blast radius, and zero regressions on the Acceptance Checklist—without re-pasting unchanged background already in R1's warm cache. Only spawn a fresh auditor if the existing one was killed/unavailable; if it hits quota, switch its model via `swarm` `action: "model"` to retain its warm context.
   - **Iteration cap**: stop automated fix/re-audit cycles after **2 rounds** (3 max if round 2 has only minor verification residuals). If blocking findings remain, stop and escalate the concrete trade-off to the user.
4. Once Gate 2 clears (or escalates), `kill` all finished diff auditor worker(s) (or batch with Phase 5 cleanup).

### Phase 5: Cleanup and Final Report
1. Run cleanup in parallel: `kill` all temporary read-only auditor workers (and any finished execution workers whose changes are already landed in the working copy) alongside `git status --short` to confirm no stray temporary files or unintended changes remain.
2. Report concisely to the user:
   - What changed and key files touched
   - Acceptance Checklist status summary
   - Verification commands run and actual results
   - Models used (Current, Flagship, and Lightweight if spawned), parallel slices executed, audit rounds completed, resolved findings, any disputed/dismissed `P0`/`P1` items (with auditor original finding + concrete rebuttal evidence), and any remaining `P2` notes or open trade-offs

## Findings-First Audit Bar (Include in Every Auditor Brief)

Every auditor must follow these rules:
- **Disk-first truth (anti-hallucination)**: verify every claim directly against files on disk, actual `git diff`, and raw command output. Never accept brief summaries at face value. Flag any unverified API, config key, compatibility claim, or unsupported verification claim as `P0`/`P1`.
- **Requirement completeness check (Diff Audits)**: return a compact Acceptance Matrix (`ID | Status | Evidence`, one line per item, no prose praise for passing items) marking each checklist item `IMPLEMENTED`, `PARTIAL`, `MISSING`, or `STUBBED` with exact file/line citations. Any core requirement that is `MISSING`, `PARTIAL`, `STUBBED`, or silently downgraded without user approval is a blocking `P0`.
- **Anti-laziness & verification integrity**: flag new `TODO`/`FIXME`/empty handlers, hardcoded placeholder or mock returns in production paths, happy-path-only patches that skip sibling branches/callers, weakened or deleted assertions, newly skipped tests, mock-only tests bypassing the real modified path, or claims of full verification when only lint or a narrow subset ran.
- **Evidence-backed findings only**: each finding requires Severity (`P0` blocking / `P1` high / `P2` non-blocking), exact Location (file + symbol/line or plan section), Reachable Trigger (how it happens in real execution), Consequence / Violated Contract, and Smallest Clean Fix. Report all `P0`/`P1` findings in a single pass rather than stopping at the first issue.
- **Real flows & anti-bloat**: do not invent synthetic edge cases unreachable through real callers; flag speculative defensive coding, band-aid string/keyword hacks, silent error swallowing, dead code, duplicate parallel state/mechanisms, and missed horizontal callers.
- **Concise output**: cap non-blocking `P2` notes to at most 5 high-signal items and skip pure stylistic/formatting nits.
- **Clear verdict**: end with `PASS`, `PASS_WITH_NOTES` (`P2` only), or `BLOCK` (any unresolved `P0`/`P1`).
