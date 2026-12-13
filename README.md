# Rigor

A model-agnostic Antigravity plugin for **two-gate engineering delivery** (`/rigor`) and **standalone strongest-model independent audits** (`/audit`).

Keep your active session on a fast, balanced coding model for day-to-day flow, while delegating critical pre-implementation plan checks and post-implementation diff audits to a **cold-start, read-only swarm worker running on the strongest deep-reasoning model and highest effort tier currently available in your environment**.

## Why Rigor?

- **Model-agnostic & future-proof**: No hardcoded model versions or codenames. Before every audit, Rigor queries Antigravity's live `swarm` model catalog, filters out nested orchestrator wrappers, ranks by flagship capability tier before effort label, prefers the strongest available Gemini-family flagship when top tiers tie (falling back to the strongest available flagship from another family if unavailable), and selects its highest available effort tier.
- **Zero idle overhead**: Ships only progressive-disclosure skills (no always-on rules). When you don't invoke `/rigor` or `/audit`, your main session runs completely unchanged.
- **Cold-start independence**: Every auditor starts fresh (never forked from coordinator reasoning history) in read-only mode (`workspace: "inherit"`), avoiding confirmation bias and clone/merge overhead.
- **Swarm-native**: Works seamlessly both in fresh chats and inside an existing `/swarm` session without creating conflicting swarms.
- **High-signal findings bar**: Focuses on reachable defects, horizontal impact, contract integrity, and architecture cleanliness—explicitly filtering out synthetic unreachable edge cases and defensive band-aid clutter.

## Workflow Overview

```mermaid
flowchart LR
    A["Coordinator<br/>(Active Session Model)<br/>Scope & Plan"] --> B["Gate 1: Plan Audit<br/>(Cold-Start Read-Only<br/>Strongest Model)"]
    B -->|P0/P1 findings| A
    B -->|PASS| C["Implementation & Verification<br/>(Coordinator or Parallel<br/>Swarm Workers)"]
    C --> D["Gate 2: Diff Audit<br/>(Fresh Cold-Start Read-Only<br/>Strongest Model)"]
    D -->|P0/P1 findings| C
    D -->|PASS| E["Cleanup Workers & Report"]
```

## Commands

| Command | Purpose |
|---|---|
| `/rigor <task>` | Run the full 5-phase two-gate workflow: plan -> independent plan audit -> implement & verify -> independent diff audit -> cleanup & report. |
| `/rigor plan [target]` | Run only Gate 1 (independent plan audit). |
| `/rigor diff [range]` | Run only Gate 2 (independent diff audit). |
| `/audit [target]` | Run a standalone read-only independent audit; automatically infers plan vs. diff from workspace context. |
| `/audit plan [target]` | Run a standalone read-only plan/architecture audit. |
| `/audit diff [range]` | Run a standalone read-only code/diff/branch audit (append `and fix` to trigger a bounded fix + re-audit cycle). |

You can override the dynamically chosen auditor model on any invocation by passing `model=<model-id>` in your prompt.

## Installation

### Option 1: Install via Antigravity CLI

Clone this repository and install it directly:

```bash
git clone https://github.com/LAwLi3tCoding/rigor.git
agy plugin install ./rigor
```

### Option 2: Manual Global Install

Copy the plugin directory into your global Antigravity plugins folder:

```bash
git clone https://github.com/LAwLi3tCoding/rigor.git ~/.gemini/config/plugins/rigor
```

The plugin loads automatically and exposes `/rigor` and `/audit` on the next turn. You can toggle it on or off anytime from Antigravity's Customizations UI or via `agy plugin enable rigor` / `agy plugin disable rigor`.

## Validation

You can verify the plugin structure against Antigravity's official loader checks:

```bash
agy plugin validate --strict .
```

## License

[MIT](./LICENSE)
