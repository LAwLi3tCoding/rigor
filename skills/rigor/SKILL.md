---
name: rigor
description: >-
  Run a model-agnostic two-gate engineering delivery workflow: coordinator drafts the plan,
  acceptance checklist, and horizontal impact, a cold-start read-only auditor on the strongest
  available reasoning model audits the plan before edits, the coordinator (optionally with parallel
  swarm workers) implements and runs serialized post-merge verification, and a fresh cold-start
  strongest-model auditor verifies requirement completeness, anti-laziness/anti-hallucination, and
  final diff quality. Use when the user invokes /rigor or requests a two-gate plan-and-diff audited
  delivery loop.
---

# Rigor: Two-Gate Engineering Delivery Workflow

This skill orchestrates a closed-loop engineering delivery workflow on Antigravity without binding
to any specific model family or local environment. The active main session remains the coordinator;
independent audits run as cold-start, read-only swarm workers on the strongest deep-reasoning model
and highest effort tier currently available in the user's environment.

This skill explicitly authorizes using the `swarm` tool to discover models, spawn read-only auditor
workers (and optional parallel execution workers), coordinate fixes, and clean up completed workers.

## Mode Routing

Inspect the user's request right after `/rigor`:
- **`/rigor plan ...`** or request is solely to audit a plan before coding -> run **Gate 1 (Plan Audit)** only, then return control to the coordinator.
- **`/rigor diff ...`** or request is solely to audit existing changes -> run **Gate 2 (Diff Audit)** only, then return control to the coordinator.
- **Otherwise** (default) -> run the full **5-phase workflow** below.

If the user passes an explicit model override (e.g., `model=<id>`), use that model for the auditor.
Otherwise resolve the auditor model dynamically via the **Strongest-Model Selection** rules.

## Strongest-Model Selection (Model-Agnostic)

Never hardcode or guess a specific model version or codename. Before spawning the first auditor in a run:
1. Call `swarm` `action: "models", all: true` (in parallel with `swarm` `action: "status"` to save a turn) to inspect live models and remaining quotas.
2. Select the auditor model in this exact priority order:
   - **Exclude composite orchestrators**: ignore wrapper/orchestrator presets (e.g., `*orchestrator*`); the auditor must be a single direct model.
   - **Capability tier before effort label**: pick the **heaviest, highest-capability deep-reasoning flagship tier** over balanced, fast, lightweight, mini, or flash tiers—even if a lighter tier offers a higher effort label.
   - **Tie-breaker across and within flagship families**: when top-tier flagship deep-reasoning models from multiple families are available with remaining quota, prefer the **Gemini family** flagship first; otherwise fall back to the strongest available flagship deep-reasoning model from another family. If the chosen family offers multiple top-tier deep-reasoning flagships with remaining quota, pick the primary flagship listed first by `swarm` `models` (and among co-equal top-tier flagships, prefer the one offering a higher maximum reasoning effort tier such as `xhigh` over `high`).
   - **Highest effort on the chosen flagship**: within that chosen flagship model, select its highest available reasoning/thinking effort tier (e.g., `xhigh` > `high` > `medium` > `low`).
   - Always pass the exact model name returned by `swarm` `models`.
3. State the exact selected auditor model to the user when launching the audit.
4. **Reuse within the same run**: reuse the resolved auditor model across Gate 1, Gate 2, and re-audits in the same `/rigor` run without redundant `swarm` `models` lookups unless quota or capacity forces a switch.
5. If the selected model hits quota or capacity mid-run, use `swarm` `action: "model"` to switch that worker to the next strongest available flagship model and inform the user. Never silently fall back to coordinator self-review.

## Swarm Coexistence Rules

Check `swarm` `action: "status"` first:
- **No active swarm yet**: set a concise swarm title (`action: "title"`), then add workers as needed.
- **Active swarm already exists**: reuse it cleanly—never disrupt or kill unrelated existing workers. Before a Diff Audit, ensure all implementation workers have merged/landed their edits into the unified working copy (or pass the exact branch/commit range to audit).

## Full 5-Phase Workflow

### Phase 1: Scope, Impact, Acceptance Checklist, and Plan (Coordinator)
1. Inspect only the relevant code, contracts, callers, and tests to understand the real end-to-end flow.
2. Map **horizontal impact**: identify shared owners, callers, consumers, schemas, configs, and sibling entrypoints affected by the change.
3. Produce a concise, concrete implementation plan covering:
   - **Numbered Acceptance Checklist**: every core deliverable, hard constraint, and concrete verifiable criterion (exact thresholds, states, schemas, outputs, or boundaries—never vague "works properly"). This checklist becomes the binding contract for Gate 2.
   - Goal and behavior boundaries (what changes and what stays unchanged)
   - Root cause / architectural approach and canonical owner(s)
   - Concrete files to modify, add, or delete
   - Verification plan (exact commands/tests to run)
4. If a requirement or product trade-off can only be decided by the user, clarify it before locking the plan.

### Phase 2: Gate 1 — Independent Plan Audit (Cold-Start Read-Only Auditor)
1. Resolve the strongest available reasoning model + highest effort via `swarm` `models`.
2. Spawn a read-only auditor worker (`plan-auditor-r1`) via `swarm` `add`:
   - `model`: resolved strongest model + highest effort
   - `workspace`: `"inherit"` (read-only view of the workspace; no clone overhead)
   - **Omit `fork`** (cold start—never pass coordinator reasoning history, to avoid anchor bias)
3. Write a strictly **neutral, factual `brief`** (no coordinator self-justifications, persuasion, or leading conclusions) containing:
   - Verbatim user requirements and constraints
   - The proposed plan and numbered Acceptance Checklist
   - **Factual Context Index** (to save flagship search turns): exact target file paths, key symbols, and already-located caller paths/lines—explicitly instructing the auditor to treat it only as a starting map, verify directly on disk, and inspect beyond it for missed callers
   - Strict read-only rule: inspect files and git state freely, but **do not** edit files or mutate repo state
   - The **Findings-First Audit Bar** (below)
4. Triage every finding against actual code and requirements:
   - Accept confirmed `P0`/`P1` findings and revise the plan and Acceptance Checklist.
   - **No silent `P0`/`P1` dismissal**: if you dispute a `P0`/`P1` as a false positive or out-of-scope, you must verify it with hard code/requirement evidence and record both the auditor's original finding and your evidence for the final report; if a genuine trade-off remains, escalate to the user instead of overriding.
   - If the plan changed substantially, run at most one follow-up audit round (`plan-auditor-r2`).
5. Once Gate 1 clears, `kill` the finished plan auditor worker(s).

### Phase 3: Implementation, Post-Merge Verification, and Pre-Flight (Coordinator / Optional Parallel Workers)
1. Execute the approved plan with minimal, clean changes:
   - **Focused or tightly coupled edits**: implement directly in the coordinator session.
   - **Large, separable multi-area edits**: optionally spawn parallel execution workers via `swarm` `add` with `model` omitted (inheriting the coordinator's active model) and `workspace: "share"` so concurrent authors never collide on files.
2. Do not add speculative fallbacks, duplicate parallel mechanisms, or defensive band-aids without a concrete reachable failure mode.
3. **Unified landing & serialized verification**:
   - Never treat an execution worker's isolated self-report ("done / tests pass") as final verification.
   - Land/merge all parallel execution workers' edits into the main working copy first, then run the full planned verification commands **sequentially** on the unified working copy (preventing concurrent stateful test collisions and catching cross-worker integration breaks). Inspect actual raw output.
4. **Fast Pre-Flight Check before Gate 2** (prevents avoidable flagship re-audit rounds):
   - Check `git status --short` and `git diff --stat` for stray temporary files, debug leftovers, or unintended edits.
   - Quickly cross-check every item on the Acceptance Checklist and scan new changes for leftover `TODO`/`FIXME`, stubs, or unrun verification commands. Fix obvious gaps immediately before launching Gate 2.

### Phase 4: Gate 2 — Independent Diff Audit (Fresh Cold-Start Read-Only Auditor)
1. Spawn a **new** cold-start read-only auditor (`diff-auditor-r1`) on the resolved strongest model + highest effort (`workspace: "inherit"`, no `fork`).
   - **Large multi-domain diffs (optional sharding)**: keep a single auditor for small/medium diffs to conserve quota. When a unified diff spans many files across cleanly separable domains (e.g., 15+ files across distinct subsystems), you may spawn 2–3 parallel cold-start read-only auditors sliced by domain (each auditing its slice, cross-boundary contracts, and relevant Acceptance Checklist items) to reduce wall-clock latency and long-context decay.
2. Write a strictly **neutral, factual `brief`** (no coordinator self-justifications, leading narratives, or worker summaries) containing:
   - Verbatim user requirements and the Gate 1-approved **numbered Acceptance Checklist**
   - **Factual Context Index**: exact unified diff scope (staged, unstaged, relevant untracked files, and `merge-base..HEAD` when on a feature branch), `git diff --stat`, changed file list, and key caller paths—instructing the auditor to inspect real files and `git diff` directly on disk and never trust verbal claims
   - **Raw verification evidence**: exact commands executed on the unified working copy, exit codes, and key raw output (never paraphrased "all tests passed" summaries)
   - Strict read-only rule and the **Findings-First Audit Bar** below
3. Triage findings objectively:
   - Fix confirmed `P0`/`P1` issues cleanly (either directly in the coordinator or by routing back to the responsible waiting execution worker, then re-landing into the unified working copy) and re-run affected verification sequentially.
   - **No silent `P0`/`P1` dismissal**: never quietly drop a `P0`/`P1`. Either verify it false with hard repo/runtime evidence and disclose both the auditor's original finding and your rebuttal evidence in the Phase 5 report, or escalate unresolved trade-offs to the user.
   - **Delta-focused re-audit (`diff-auditor-r2`)**: if material code changed to address `P0`/`P1` findings, spawn a fresh cold-start re-audit (`diff-auditor-r2`) with: (a) R1's `P0`/`P1` checklist, (b) the incremental fix diff since R1 + raw re-verification output, and (c) the original Acceptance Checklist. Instruct R2 to verify closure of every R1 finding, inspect regression blast radius of the fixes, and confirm zero regressions on the Acceptance Checklist without re-exploring untouched areas from scratch.
   - **Iteration cap**: stop automated fix/re-audit cycles after **2 rounds** (3 max if round 2 has only minor verification residuals). If blocking findings remain, stop and escalate the concrete trade-off to the user.

### Phase 5: Cleanup and Final Report
1. Run cleanup in parallel: `kill` all temporary read-only auditor workers (and any finished execution workers whose changes are already landed in the working copy) alongside `git status --short` to confirm no stray temporary files or unintended changes remain.
2. Report concisely to the user:
   - What changed and key files touched
   - Acceptance Checklist status summary
   - Verification commands run and actual results
   - Exact auditor model used, rounds executed, resolved findings, any disputed/dismissed `P0`/`P1` items (with auditor original finding + concrete rebuttal evidence), and any remaining `P2` notes or open trade-offs

## Findings-First Audit Bar (Include in Every Auditor Brief)

Every auditor must follow these rules:
- **Disk-first truth (anti-hallucination)**: verify every claim directly against files on disk, actual `git diff`, and raw command output. Never accept brief summaries at face value. Flag any unverified API, config key, compatibility claim, or unsupported verification claim as `P0`/`P1`.
- **Requirement completeness check (Diff Audits)**: return a compact Acceptance Matrix (`ID | Status | Evidence`, one line per item, no prose praise for passing items) marking each checklist item `IMPLEMENTED`, `PARTIAL`, `MISSING`, or `STUBBED` with exact file/line citations. Any core requirement that is `MISSING`, `PARTIAL`, `STUBBED`, or silently downgraded without user approval is a blocking `P0`.
- **Anti-laziness & verification integrity**: flag new `TODO`/`FIXME`/empty handlers, hardcoded placeholder or mock returns in production paths, happy-path-only patches that skip sibling branches/callers, weakened or deleted assertions, newly skipped tests, mock-only tests bypassing the real modified path, or claims of full verification when only lint or a narrow subset ran.
- **Evidence-backed findings only**: each finding requires Severity (`P0` blocking / `P1` high / `P2` non-blocking), exact Location (file + symbol/line or plan section), Reachable Trigger (how it happens in real execution), Consequence / Violated Contract, and Smallest Clean Fix. Report all `P0`/`P1` findings in a single pass rather than stopping at the first issue.
- **Real flows & anti-bloat**: do not invent synthetic edge cases unreachable through real callers; flag speculative defensive coding, band-aid string/keyword hacks, silent error swallowing, dead code, duplicate parallel state/mechanisms, and missed horizontal callers.
- **Concise output**: cap non-blocking `P2` notes to at most 5 high-signal items and skip pure stylistic/formatting nits.
- **Clear verdict**: end with `PASS`, `PASS_WITH_NOTES` (`P2` only), or `BLOCK` (any unresolved `P0`/`P1`).
