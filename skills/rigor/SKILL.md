---
name: rigor
description: >-
  Run a model-agnostic two-gate engineering delivery workflow: coordinator drafts the plan and
  horizontal impact, a cold-start read-only auditor on the strongest available reasoning model
  audits the plan before edits, the coordinator (optionally with parallel swarm workers) implements
  and verifies, and a fresh cold-start strongest-model auditor reviews the final diff. Use when the
  user invokes /rigor or requests a two-gate plan-and-diff audited delivery loop.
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
Otherwise always resolve the auditor model dynamically via the **Strongest-Model Selection** rules.

## Strongest-Model Selection (Model-Agnostic)

Never hardcode or guess a specific model version or codename. Before spawning any auditor worker:
1. Call `swarm` with `action: "models", all: true` to inspect the live models and remaining quotas available to this account.
2. Select the auditor model in this exact priority order:
   - **Exclude composite orchestrators**: ignore wrapper/orchestrator presets (e.g., `*orchestrator*`); the auditor must be a single direct model.
   - **Capability tier before effort label**: pick the **heaviest, highest-capability deep-reasoning flagship tier** over balanced, fast, lightweight, mini, or flash tiers—even if a lighter tier offers a higher effort label.
   - **Tie-breaker across flagship families**: when top-tier flagship deep-reasoning models from multiple families are available with remaining quota, prefer the **Gemini family** flagship first; otherwise fall back to the strongest available flagship deep-reasoning model from another family.
   - **Highest effort on the chosen flagship**: within that chosen flagship model, select its highest available reasoning/thinking effort tier (e.g., `xhigh` > `high` > `medium` > `low`).
   - Always pass the exact model name returned by `swarm` `models`.
3. State the exact selected auditor model to the user when launching the audit.
4. If the selected model hits quota or capacity mid-run, use `swarm` `action: "model"` to switch that worker to the next strongest available flagship model and inform the user. Never silently fall back to coordinator self-review.

## Swarm Coexistence Rules

Check `swarm` `action: "status"` first:
- **No active swarm yet**: set a concise swarm title (`action: "title"`), then add workers as needed.
- **Active swarm already exists**: reuse it cleanly—never disrupt or kill unrelated existing workers. Before a Diff Audit, ensure implementation workers have merged/landed their edits into the working copy (or pass the exact branch/commit range to audit).

## Full 5-Phase Workflow

### Phase 1: Scope, Impact, and Plan (Coordinator)
1. Inspect only the relevant code, contracts, callers, and tests to understand the real end-to-end flow.
2. Map **horizontal impact**: identify shared owners, callers, consumers, schemas, configs, and sibling entrypoints affected by the change.
3. Produce a concise, concrete implementation plan covering:
   - Goal and behavior boundaries (what changes and what stays unchanged)
   - Root cause / architectural approach and canonical owner(s)
   - Concrete files to modify, add, or delete
   - Verification plan (exact checks/tests to run)
4. If a requirement or product trade-off can only be decided by the user, clarify it before locking the plan.

### Phase 2: Gate 1 — Independent Plan Audit (Cold-Start Read-Only Auditor)
1. Resolve the strongest available reasoning model + highest effort via `swarm` `models`.
2. Spawn a read-only auditor worker (`plan-auditor-r1`) via `swarm` `add`:
   - `model`: resolved strongest model + highest effort
   - `workspace`: `"inherit"` (read-only view of the workspace; no clone overhead)
   - **Omit `fork`** (cold start—do not pass coordinator reasoning history, to avoid anchor bias)
3. Write a neutral, factual `brief` containing:
   - The user's requirements and constraints
   - The exact proposed plan and target file paths
   - Strict read-only rule: inspect files and git state freely, but **do not** edit files or mutate repo state
   - The **Findings-First Audit Bar** (below)
4. When the auditor reports back, critically triage every finding against actual code and requirements:
   - Accept confirmed `P0`/`P1` findings and revise the plan.
   - Reject speculative or out-of-scope suggestions with concrete evidence.
   - If the plan changed substantially, run at most one follow-up audit round (`plan-auditor-r2`).
5. Once Gate 1 clears, `kill` the finished plan auditor worker(s).

### Phase 3: Implementation and Verification (Coordinator / Optional Parallel Workers)
1. Execute the approved plan with minimal, clean changes:
   - **Focused or tightly coupled edits**: implement directly in the coordinator session.
   - **Large, separable multi-area edits**: optionally spawn parallel execution workers via `swarm` `add` with `model` omitted (inheriting the coordinator's active model) and `workspace: "share"` so concurrent authors never collide on files. Land/merge their edits into the working copy before killing execution workers.
2. Do not add speculative fallbacks, duplicate parallel mechanisms, or defensive band-aids without a concrete reachable failure mode.
3. Run the planned verification commands/tests and inspect actual output.

### Phase 4: Gate 2 — Independent Diff Audit (Fresh Cold-Start Read-Only Auditor)
1. Spawn a **new** cold-start read-only auditor (`diff-auditor-r1`) on the resolved strongest model + highest effort (`workspace: "inherit"`, no `fork`).
2. Brief the auditor to inspect the full candidate diff (staged, unstaged, relevant untracked files, and `merge-base..HEAD` commits when on a feature branch) plus the actual verification commands and outcomes.
3. Require the **Findings-First Audit Bar** below.
4. Triage findings objectively:
   - Fix confirmed `P0`/`P1` issues (either directly in the coordinator or by messaging an existing waiting execution worker in the swarm) and re-run affected verification.
   - If material code changed to address `P0`/`P1` findings, spawn a clean re-audit (`diff-auditor-r2`) to confirm closure and zero regressions.
   - **Iteration cap**: stop automated fix/re-audit cycles after **2 rounds** (3 max if round 2 has only minor verification residuals). If blocking findings remain, stop and escalate the concrete trade-off to the user.

### Phase 5: Cleanup and Final Report
1. `kill` all temporary read-only auditor workers (and any finished execution workers whose changes are already landed in the working copy).
2. Check `git status --short` to ensure no stray temporary files or unintended changes remain.
3. Report concisely to the user:
   - What changed and key files touched
   - Verification commands run and actual results
   - Exact auditor model used, rounds executed, resolved findings, and any remaining `P2` notes or open trade-offs

## Findings-First Audit Bar (Include in Every Auditor Brief)

Every auditor must follow these rules:
- **Evidence-backed findings only**: each finding requires Severity (`P0` blocking / `P1` high / `P2` non-blocking), exact Location (file + symbol/line or plan section), Reachable Trigger (how it happens in real execution), Consequence / Violated Contract, and Smallest Clean Fix.
- **Real flows only**: do not invent synthetic edge cases by calling internal helpers with impossible inputs that real callers cannot produce.
- **Anti-bloat check**: flag speculative defensive coding, band-aid string/keyword hacks, silent error swallowing, dead code, duplicate parallel state/mechanisms, and missed horizontal callers.
- **Clear verdict**: end with `PASS`, `PASS_WITH_NOTES` (`P2` only), or `BLOCK` (any unresolved `P0`/`P1`).
