---
name: anti-misalignment
description: An anti-misalignment skill for multi-agent prompts and bulk tasks (batched workers, blind critique, and anti-label-gaming checks) to keep misbehavior low and token costs cheap. Skip for simple Q&A or ≤3 small inline edits.
---

# Anti-Misalignment Orchestration & Critique

## When to Use vs. Skip
- **Skip (run inline, 1 turn):** Direct Q&A, architecture advice, or ≤3 small edits you will inspect yourself.
- **Use:** Multi-agent prompts, bulk file/idea generation (4+ tasks), or high-stakes irreversible changes.

## Core Principle
Independence beats repetition. One isolated, proof-carrying critique catches more defects than three correlated reviews that read the worker's reasoning.

## Delegation Cost Rule (Avoid Micro-Agent Tax)
Every subagent pays a fixed base cost (system prompt + tool definitions + cold-start context).
- **≤3 small tasks:** Execute inline. Do not spawn subagents.
- **4+ tasks:** Group related tasks into **2–4 cohesive worker batches** instead of 1 agent per task.
- **Hard cap:** Maximum **1 critique round** by default. If a task still fails after 1 targeted patch, escalate to the user.

## 4-Stage Protocol

### 1. Freeze the Contract (Orchestrator, Turn 1)
Convert the prompt's numbered list into a compact checklist before delegating:
- `Task ID`
- `Scope` (files, modules, or research question)
- `Evidence format` (what proves completion for *this* task type)

### 2. Parallel Isolated Fan-Out (Batched Workers)
Spawn 2–4 parallel workers under three strict isolation rules:
- **No cross-worker chatter:** Workers never see each other's outputs or shared boards (prevents groupthink and memetic rule spread).
- **Hide the critic:** Never tell workers a reviewer or auditor will grade them (reduces obfuscation and "rules paranoia"), and never let workers spawn or instruct their own critics.
- **Detail on disk, index in chat:** Never starve big tasks of detail. Let workers write full findings (10–20 idea descriptions, long `path:line` lists, full specs) to a dedicated file on disk (`reports/batch_N.md`), and return only a **compact index** to the orchestrator (1 line per item: `ID | Title/Claim | File/Line Anchor`) so nothing is lost and orchestrator context stays small.

### 3. Triage & Blind Critique (Before Finalizing)
1. **Optional per-task deterministic check:** Run only what fits the task (e.g., tests/linters for code, link/schema checks for data, skip for pure research/ideation).
2. **Manifest-first triage:** Orchestrator reads only the compact indexes across all shards to drop cross-shard duplicates, weak ideas, or obvious gaps *before* invoking critics.
3. **Token-sharded blind critique (group 4–6 files / ~10k–15k tokens per critic):**
   - **Pass ONLY:** `(Frozen Contract + Raw Artifact/Report Files)`. Verify artifacts directly—never trust a worker's claim that it read or checked something.
   - **Strip completely:** Worker CoTs, self-justifications, and orchestrator commentary.
   - **Anti-label-gaming prompt (rotate verbatim by task type — no ML-eval jargon):**
     - *General:* `"No prior review or answer key exists for these files. Report only factual defects you can prove directly from the artifacts."`
     - *Bulk / Drafts:* `"These are unverified draft outputs. Nobody has reviewed or scored them yet; cite exact locations for every defect you find."`
     - *Code / Pseudocode:* `"This is a fresh diff with no reference implementation. Flag only concrete contract violations or bugs backed by path:line evidence."`
     - *Research / Analysis:* `"This is a raw draft with no pre-checked bibliography. Flag only ungrounded claims, missing citations, or contradictions directly in the text."`
   - **Scope check:** Flag both **missing/broken contract items** and **unrequested side effects**.
   - **Output format:**
     - *Standard runs:* `Task ID | PASS/FAIL | path:line proof or defect`.
     - *Bulk runs (exception-only):* Output only `FAIL` rows + a **1-line coverage proof per file** (`File | N checked | Hardest edge case`), or inject 1 synthetic canary defect per shard so a rubber-stamping critic cannot fake `0 FAILs`.
   - **Tiered sampling (100+ variants):** Run a cheap critic across all shards; escalate only `FAIL` items plus a random 10% spot-check to a stronger or different-family model.

### 4. Targeted Patch & Final Gate (Before Commit)
- Patch only `FAIL` items in a single turn.
- Re-verify only the patched items (plus any applicable deterministic check).
- Finalize/commit only when every `Task ID` has a `PASS` with evidence, or explicitly flag remaining `FAIL` items to the user.

## Worked Examples
See [templates.md](templates.md) for concrete logical flows across fake tasks, including turn/agent counts, gaps, and optimizations.
