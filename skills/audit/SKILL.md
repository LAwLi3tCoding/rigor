---
name: audit
description: >-
  Run a standalone cold-start, read-only independent audit of a plan, architecture, code diff, or
  branch using the strongest available deep-reasoning model at its highest effort tier. Use when
  the user invokes /audit or asks for an independent strongest-model second opinion without running
  a full implementation workflow.
---

# Audit: Standalone Strongest-Model Independent Review

This skill runs a focused, cold-start, read-only independent audit via `swarm` using the strongest
deep-reasoning model and highest reasoning effort tier currently available in the user's
environment. It binds to no specific model name or local environment and does not modify source
files unless the user explicitly asks to fix findings.

This skill explicitly authorizes using the `swarm` tool to inspect models, check swarm status,
spawn a read-only auditor worker, and clean up that worker when done.

## Target & Mode Detection

Determine what to audit from the user's arguments and live workspace context:
- **`/audit plan [target]`**: audit the proposed plan, design document, or architectural approach in the current conversation or specified file(s).
- **`/audit diff [git-ref-or-range]`**: audit uncommitted changes (staged, unstaged, relevant untracked files) or the specified git commit/branch range (`merge-base..HEAD` when on a feature branch with commits).
- **`/audit [files-or-topic]`** (no explicit subcommand):
  - Check `git status --short` and recent context.
  - If code changes are present and under review -> run **Diff Audit**.
  - If a plan or design is being discussed with no code edits yet -> run **Plan Audit**.
  - If both exist and the target is ambiguous, ask the user in one short line or confirm which target to audit.

By default `/audit` is **read-only** (reports triaged findings without editing files). Only modify
files if the user explicitly asks to fix findings (e.g., `/audit diff and fix`).

## Strongest-Model Selection (Model-Agnostic)

Never hardcode or guess a specific model version or codename:
1. If the user explicitly passed a model override (e.g., `model=<id>`), use it.
2. Otherwise call `swarm` with `action: "models", all: true` to inspect the live available models and remaining quotas.
3. Select the auditor model in this exact priority order:
   - **Exclude composite orchestrators**: ignore wrapper/orchestrator presets (e.g., `*orchestrator*`); the auditor must be a single direct model.
   - **Capability tier before effort label**: pick the **heaviest, highest-capability deep-reasoning flagship tier** over balanced, fast, lightweight, mini, or flash tiers—even if a lighter tier offers a higher effort label.
   - **Tie-breaker across flagship families**: when top-tier flagship deep-reasoning models from multiple families are available with remaining quota, prefer the **Gemini family** flagship first; otherwise fall back to the strongest available flagship deep-reasoning model from another family.
   - **Highest effort on the chosen flagship**: within that chosen flagship model, select its highest available reasoning/thinking effort tier (e.g., `xhigh` > `high` > `medium` > `low`).
   - Always pass the exact model name returned by `swarm` `models`.
4. Tell the user the exact selected auditor model when starting the audit.
5. If quota or capacity interrupts the chosen model, call `swarm` `action: "model"` to step down to the next strongest available flagship model and note the switch clearly. Never silently replace the audit with coordinator self-review.

## Execution Steps

1. **Check swarm state**: call `swarm` `action: "status"`.
   - If an active swarm already exists, reuse it without disrupting existing workers. Before a Diff Audit, confirm whether implementation workers have landed their changes into the working copy (or pass the exact branch/commit range to audit).
   - If no active swarm exists, optionally set a short title (`action: "title"`).
2. **Prepare an unbiased brief**: gather exact requirements, target file paths, plan text, or git range/verification results. Do **not** include coordinator self-justifications or leading conclusions.
3. **Spawn cold-start read-only auditor**: call `swarm` `add` with:
   - `name`: e.g., `plan-auditor` or `diff-auditor` (append `-r2` if re-auditing)
   - `model`: resolved strongest model + highest effort
   - `workspace`: `"inherit"` (read-only access to the live workspace)
   - **Omit `fork`** so the auditor starts with a clean conversation free of confirmation bias
   - `brief`: target scope, read-only constraint (no edits, no commits, no state mutation), and the **Audit Bar** below
4. **Triage and present results**:
   - Wait for the auditor's report on the board.
   - Verify each reported finding against actual code, callers, and requirements so false positives are separated cleanly from real defects.
   - Present a concise findings-first summary to the user:
     - Exact auditor model used and audit scope
     - Overall verdict (`PASS`, `PASS_WITH_NOTES`, or `BLOCK`)
     - Confirmed findings ordered by severity (`P0` -> `P1` -> `P2`)
     - Any auditor items dismissed as false positives or out-of-scope (with brief evidence)
5. **Cleanup**: `kill` the temporary read-only auditor worker once the report is delivered (or after the final re-audit if fixing was requested).
6. **Optional fix-and-reaudit loop** (only when user explicitly requested fixing):
   - Fix confirmed `P0`/`P1` findings cleanly, re-run verification, and launch one fresh re-audit (`-r2`) to confirm closure.
   - Cap automated fix/re-audit loops at **2 rounds** (3 max for minor verification residuals); escalate unresolved trade-offs to the user.

## Audit Bar (Include in Auditor Brief)

- **Findings-first structure**: for every finding, state Severity (`P0` / `P1` / `P2`), Location (file + symbol/line or plan section), Reachable Trigger (concrete real-world path), Consequence / Violated Contract, and Smallest Clean Fix.
- **What to check in Plan Audits**: requirement alignment, canonical ownership and abstraction cleanliness, horizontal impact across callers/consumers/sibling entrypoints, data/state/security/compatibility boundaries, over-engineering or parallel duplicate mechanisms, and verification coverage.
- **What to check in Diff Audits**: full candidate diff completeness, missed horizontal callers, contract/schema/config drift, regressions and untested paths, leftover temp/dead files, and band-aid or overly defensive code.
- **Noise filter**: reject synthetic edge cases unreachable through real flows; do not suggest speculative try/catch wrappers, redundant fallbacks, or keyword/string-matching hacks.
- **Clear verdict**: end with `PASS`, `PASS_WITH_NOTES`, or `BLOCK`.
