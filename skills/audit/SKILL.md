---
name: audit
description: >-
  Run a standalone cold-start, read-only independent audit of a plan, architecture, code diff, or
  branch using the strongest available deep-reasoning model at its highest effort tier—verifying
  requirement completeness, anti-laziness/anti-hallucination, verification integrity, and defect
  risk. Use when the user invokes /audit or asks for an independent strongest-model second opinion
  without running a full implementation workflow.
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
2. Otherwise call `swarm` `action: "models", all: true` (in parallel with `swarm` `action: "status"` to save a turn) to inspect live available models and remaining quotas.
3. Select the auditor model in this exact priority order (**never** infer capability tier from alphabetical order or from whether a model exposes `xhigh`):
   - **Tier Classification (metadata-first, heuristics fallback)**:
     - If `swarm` `models` returns explicit tier/capability metadata or descriptions, use those fields first alongside the tier boundaries below.
     - Otherwise (when `swarm` `models` returns only bare IDs, display names, and quotas), apply these non-exhaustive tier signals:
       - **Flagship tier**: `carbon`, `astra`, `fable`
       - **Mainline / Workhorse tier**: `neon`, `opus`, `sol`
       - **Flash / Lightweight tier**: `helium`, `flash`, `haiku`, `terra`, `luna`
     - If an unfamiliar codename appears without tier metadata and outside these signals, do **not** guess from alphabetical order or `xhigh` suffix—verify via live model docs or ask the user in one short line.
   - **Exclude composite orchestrators**: ignore wrapper/orchestrator presets (e.g., `*orchestrator*`); the auditor must be a single direct model.
   - **Capability tier before effort label**: pick from the **Flagship tier** (`carbon`, `astra`, `fable`) over Mainline or Flash tiers—even if a lower tier offers a higher effort label (e.g., `carbon-high` always outranks `neon-xhigh`). Only fall back to the strongest available **Mainline** model (`neon`, `opus`, `sol`) if no Flagship model has remaining quota.
   - **Family tie-breaker**: when multiple Flagship-tier models are available with remaining quota, prefer the **Gemini family** Flagship (`carbon`) first; otherwise fall back to the strongest available Flagship from another family (`astra`, `fable`). Among co-equal Flagships in the chosen family, prefer higher maximum reasoning effort (`xhigh` > `high`).
   - **Highest effort on the chosen flagship**: within that chosen Flagship model, select its highest available reasoning/thinking effort tier (`xhigh` > `high` > `medium` > `low`).
   - Always pass the exact model name returned by `swarm` `models`.
4. Tell the user the exact selected auditor model when starting the audit.
5. **Reuse within the same run**: if a follow-up re-audit (`-r2`) runs in the same invocation, reuse the resolved model without redundant `swarm` `models` calls unless quota or capacity interrupts it.
6. If quota or capacity interrupts the chosen model, call `swarm` `action: "model"` to step down to the next strongest available flagship model and note the switch clearly. Never silently replace the audit with coordinator self-review.

## Execution Steps

1. **Check swarm state**: call `swarm` `action: "status"` (batched with `models` when resolving dynamically).
   - If an active swarm already exists, reuse it without disrupting existing workers. Before a Diff Audit, confirm whether implementation workers have landed their changes into the unified working copy (or pass the exact branch/commit range to audit).
   - If no active swarm exists, optionally set a short title (`action: "title"`).
2. **Prepare an unbiased, factual brief**:
   - Include verbatim user requirements / acceptance criteria (when present), exact plan text or git diff range, and a compact **Factual Context Index** (changed/target file paths, `git diff --stat`, key symbols/callers already known) to cut flagship search turns.
   - Include **raw verification evidence** (exact commands, exit codes, and bounded raw output—summary lines + failing snippets; redirect huge verbose logs to a temporary file rather than flooding context, and never use paraphrased summaries).
   - Do **not** include coordinator self-justifications, persuasion, or leading conclusions. Explicitly instruct the auditor to treat the index only as a starting map, verify directly against files on disk, and inspect beyond it for missed callers.
3. **Spawn cold-start read-only auditor**: call `swarm` `add` with:
   - `name`: e.g., `plan-auditor` or `diff-auditor` (keep alive in `waiting` state if fixing was requested so R2 can reuse it warm)
   - `model`: resolved strongest model + highest effort
   - `workspace`: `"inherit"` (read-only access to the live workspace)
   - **Omit `fork`** so the R1 auditor starts with a clean conversation free of confirmation bias
   - `brief`: target scope, read-only constraint (no edits, no commits, no state mutation), and the **Audit Bar** below
   - **Large multi-domain diffs (optional sharding)**: for small/medium diffs use a single auditor to save quota. For very large diffs across cleanly separable domains (e.g., 15+ files across distinct subsystems), you may spawn 2–3 parallel cold-start read-only auditors by domain slice (preferring `tasks` with shared rules, Audit Bar, and requirements fixed at the **front** of `brief` and per-shard files at the **tail** to maximize shared-prefix cache hits) to reduce latency and long-context decay. Assign every requirement item and cross-domain boundary to at least one shard; overall verdict is `BLOCK` if any shard blocks.
4. **Triage and present results**:
   - Wait for the auditor's report on the board.
   - Verify each reported finding against actual code, callers, and requirements so false positives are separated cleanly from real defects.
   - **No silent `P0`/`P1` dismissal**: never hide a disputed `P0`/`P1`; always present both the auditor's original finding and concrete rebuttal evidence when dismissing an item.
   - Present a concise findings-first summary to the user:
     - Exact auditor model used and audit scope
     - Overall verdict (`PASS`, `PASS_WITH_NOTES`, or `BLOCK`)
     - Acceptance / Requirement Completeness summary (when requirements were audited)
     - Confirmed findings ordered by severity (`P0` -> `P1` -> `P2`)
     - Any auditor items dismissed as false positives or out-of-scope (original finding + brief hard evidence)
5. **Optional fix-and-reaudit loop** (only when user explicitly requested fixing):
   - Keep the R1 auditor alive in `waiting` state (costs zero while idle) while fixing confirmed `P0`/`P1` findings cleanly and re-running verification sequentially on the unified working copy.
   - **Warm delta re-audit (reuse the same R1 auditor for R2, single batched wakeup)**: finish all confirmed R1 fixes and re-verification first, then wake the waiting R1 auditor once promptly (or only blocking shard auditor(s)) with R1's `P0`/`P1` list, the fix scope since R1 (exact fix commit range if committed, or exact modified files/hunks since R1 plus unified diff scope when uncommitted—without creating extra commits just for R2), and bounded raw re-verification output—without re-pasting unchanged background already in R1's warm cache. Explicitly instruct it to **re-read modified files and `git diff` directly on disk** to confirm closure and zero regressions. Only spawn a fresh auditor if the R1 worker was killed/unavailable; switch via `swarm` `action: "model"` if quota interrupts it.
   - Cap automated fix/re-audit loops at **2 rounds** (3 max for minor verification residuals); escalate unresolved trade-offs to the user.
6. **Cleanup**: `kill` the temporary read-only auditor worker(s) once the report is delivered (or after the final re-audit/escalation if fixing was requested).

## Audit Bar (Include in Auditor Brief)

- **Disk-first truth (anti-hallucination)**: verify every claim directly against files on disk, actual `git diff`, and raw command output. Never take brief summaries at face value; flag unverified APIs, config keys, compatibility guarantees, or unsupported verification claims as `P0`/`P1`.
- **Requirement completeness check (when requirements/checklist exist)**: output a compact Acceptance Matrix (`ID | Status | Evidence`, one line per item, no prose praise for passing items) marking each item `IMPLEMENTED`, `PARTIAL`, `MISSING`, or `STUBBED` with exact file/line citations. Any core requirement that is `MISSING`, `PARTIAL`, `STUBBED`, or silently downgraded without user approval is a blocking `P0`.
- **Anti-laziness & verification integrity**: flag new `TODO`/`FIXME`/empty stubs, hardcoded mock/placeholder returns in production paths, happy-path-only patches that skip sibling branches/callers, weakened or deleted test assertions, newly skipped tests, mock-only tests bypassing the real modified path, or claims of full verification when only lint or a narrow subset ran.
- **Findings-first structure**: for every finding, state Severity (`P0` / `P1` / `P2`), Location (file + symbol/line or plan section), Reachable Trigger (concrete real-world path), Consequence / Violated Contract, and Smallest Clean Fix. Report all `P0`/`P1` issues in a single pass rather than stopping at the first defect.
- **What to check in Plan Audits**: requirement alignment, concrete verifiable acceptance criteria, canonical ownership and abstraction cleanliness, horizontal impact across callers/consumers/sibling entrypoints, data/state/security/compatibility boundaries, over-engineering or parallel duplicate mechanisms, and verification coverage.
- **What to check in Diff Audits**: full candidate diff completeness, missed horizontal callers, contract/schema/config drift, regressions and untested paths, leftover temp/dead files, and band-aid or overly defensive code.
- **Noise filter & concise output**: reject synthetic edge cases unreachable through real flows; do not suggest speculative try/catch wrappers, redundant fallbacks, or keyword/string-matching hacks; cap `P2` notes to at most 5 high-signal items and skip pure style/formatting nits.
- **Clear verdict**: end with `PASS`, `PASS_WITH_NOTES`, or `BLOCK`.
