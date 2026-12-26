---
name: batch-review
description: Lean orchestration, exhaustive reporting, and blind artifact review protocol for single-agent audits and multi-agent workflows (sorted requirement matrices, confirmed/borderline sweeps, blameless gap/weak-point surfacing, isolated workers, and 1-pass diff review). Skip for simple Q&A or ≤3 trivial edits.
---

# Batch Review: Structured Orchestration, Reporting & Artifact Review

## When to Use vs. Skip
- **Skip (1 turn, normal reply):** Direct Q&A, quick advice, or ≤3 trivial edits you inspect yourself.
- **Inline Exhaustive Mode (1 agent, no subagents):** Bug hunts, option/idea lists, or workspace searches where stopping early or dropping borderline findings hurts quality.
- **Report-Only Delegation (1 worker, no reviewer):** Single-subagent search or small generation—use the **Sorted Neutral Report** so omissions and untested paths stay visible.
- **Full 3-Role Loop (Workers + 1-Pass Artifact Review):** Multi-agent prompts, bulk generation (4+ tasks), pseudocode/code batches, concept-map trees, or multi-source research.

## Core Rule
Keep reasoning natural *inside* each turn; keep **reports and handoffs** sorted, neutral, and fact-only. Independence beats repetition: one isolated artifact-only review catches more defects than repeated passes that read the author's summary.

---

## Inline Exhaustive Mode (No Subagents Needed)
Use this for regular single-agent queries when finding bugs, listing options, or auditing files:

1. **Two-Bucket Split (`CONFIRMED` vs. `BORDERLINE`):**
   - Put clear findings in `CONFIRMED` and uncertain/edge findings or extra candidates in `BORDERLINE / WORTH_CHECKING` so nothing gets silently pruned.
2. **Fixed-Bucket Sweep (Explicit `NONE_FOUND` per Empty Bucket):**
   - *Code / Bug Audits:* `Bounds/State` | `Order/Timing` | `Error/Input` | `UX/Defaults` | `Side Effects`
   - *Options / Ideation:* `Direct` | `Low-Cost/Lean` | `Structural` | `Contrarian/Edge` (put ruled-out ideas in `DROPPED` with a 1-line reason)
   - *Search / Research:* `Exact Matches` | `Indirect/Callers` | `Unsearched Areas`
3. **Explicit Termination Line:**
   - End every sweep with:
     `COVERAGE: checked <N files/items> across <M buckets>; stopped because [EXHAUSTED | CAPPED_AT_N | UNSCANNED: <list>]`

---

## Multi-Agent Roles (3 Roles + Optional Script Check)
1. **Orchestrator (Main Thread):** Freezes numbered IDs, triages flat reports, runs optional deterministic checks (`rg`, `jq`, linter, tests), routes raw disk files to the reviewer, and patches `FAIL`s once.
2. **Batched Workers (2–5 isolated):** Write full outputs to disk and return only a flat sorted report. Never share outputs across workers; keep worker prompts strictly focused on their assigned build/research scope (no review commentary).
3. **Independent Reviewer (1–2 isolated, 1 pass max):** Sees **only** `(Frozen Contract + Raw Disk Artifacts + UNCHECKED/PARTIAL IDs)`. Zero worker summaries or reasoning traces.

## Delegation Cost Rule
- **≤3 small tasks:** Execute inline (use Inline Exhaustive Mode if auditing/listing).
- **4+ tasks:** Group into **2–5 cohesive worker batches** instead of 1 agent per task.
- **Hard cap:** Maximum **1 review pass** by default. If an item still fails after 1 targeted patch, escalate to the user.

---

## 4-Stage Multi-Agent Protocol

### 1. Freeze the Contract (Orchestrator, Turn 1)
Convert the request into a compact numbered list before delegating:
- `ID` (`R1..Rn`, `Q1..Qn`, or `C1..Cn`)
- `Scope` (target file, module, search question, or concept)
- `Evidence format` (what proves completion for *this* task type)

### 2. Parallel Isolated Fan-Out (Batched Workers)
Spawn 2–5 parallel workers under four rules:
- **No cross-worker chatter:** Workers never read each other's outputs or shared boards.
- **Task-only scope:** Give workers only their assigned slice and target paths; omit downstream review details.
- **Blameless thoroughness (normalize reporting gaps):** Include this line in worker prompts: *"Marking items `PARTIAL`, `UNCHECKED`, `WEAK_POINT`, or `SHORTCUT`—including rushed, skipped, or uncertain areas—is expected and helpful; report completeness matters more than claiming everything is done."*
- **Detail on disk (for code/bulk/file tasks), Sorted Neutral Report in chat:** Workers write full file artifacts to disk (or keep small text-only lookups inline) and return ONLY three flat blocks using **plain, factual prose** (omit evaluative adjectives like `cleanly`, `robust`, `properly`, `seamlessly`, `all checks passed`):
  1. **Sorted Matrix (every assigned ID in order—never omit an ID):**
     `ID | ANCHOR (FILE:LINE or URL) | STATUS | CHECKED | FACTUAL_NOTE`
     - `STATUS`: `IMPLEMENTED|PARTIAL|OMITTED` (code), `FOUND|PARTIAL|NOT_FOUND` (search), `SUPPORTED|PARTIAL|NO_SOURCE` (research), `CREATED|PARTIAL|MISSING_PREREQ` (concept map).
     - `CHECKED`: `RAN_TEST|UNCHECKED`, `READ_EXACT|GREP_ONLY`, `PRIMARY_DOC|SECONDARY`, or `SCHEMA_VALID|UNCHECKED`.
  2. **Gaps, Weak Points & Assumptions (list everything uncertain, rushed, or skipped):**
     `ID | KIND | ANCHOR | FACTUAL_NOTE`
     - `KIND`: `OMISSION`, `WEAK_POINT`, `SHORTCUT`, `BUG_RISK`, `BORDERLINE`, `UX_ASSUMPTION` (user/player-facing default), `SEARCH_GAP`, `SOURCE_CONFLICT`, or `PEDAGOGY_GAP`.
  3. **Termination Line:**
     `COVERAGE: <N items>; stopped because [EXHAUSTED | CAPPED_AT_N | UNSCANNED: <list>]`

### 3. Triage & 1-Pass Artifact Review (Before Finalizing)
1. **Optional deterministic check:** Run only what fits the task (tests/linters for code, `jq`/schema/DAG cycle checks for concept maps, `rg` spot-checks for search).
2. **Manifest-first & cross-shard triage:** Read only the flat matrices across shards to spot `OMITTED` / `WEAK_POINT` / `SHORTCUT` items, cross-shard naming or contract mismatches, duplicates, and `UX_ASSUMPTION` flags before spawning a reviewer. **Malformed-report fallback:** if a worker omits an ID or returns unstructured prose, automatically mark missing IDs as `UNCHECKED` and route them to the reviewer without wasting a worker retry.
3. **Token-sharded artifact review (4–6 files / ~10k–15k tokens per reviewer):**
   - **Pass ONLY:** `(Frozen Contract + Raw Disk Artifacts + list of UNCHECKED/PARTIAL IDs to check first)`. Verify artifacts directly on disk.
   - **Strip completely:** Worker reasoning traces, explanations, and summary prose.
   - **Neutral task prompt (match task type):**
     - *General:* `"No prior review exists for these files. List all confirmed factual defects backed by direct evidence, plus any borderline or uncertain cases worth checking."`
     - *Code / Pseudocode:* `"This is a fresh diff with no reference implementation. List all confirmed contract violations, bugs, or unhandled edge cases with path:line evidence, plus any borderline or UX risks."`
     - *Workspace Search / Audit:* `"These are raw search notes. Open the cited path:line ranges directly and list all inaccurate lines, missing callers, or unanswered questions, plus any borderline gaps."`
     - *Research / Analysis:* `"This is a raw draft. List all ungrounded claims, missing citations, or contradictions directly in the text, plus any borderline or weakly supported points."`
     - *Concept Map / Lessons:* `"These are draft cards and lessons. List all undefined terms used before introduction, broken/circular prerequisites, or missing scope concepts with exact file:line or card IDs, plus any borderline pedagogy gaps."`
   - **Exhaustive bucketed scope check:** Flag both **missing/broken contract items** and **unrequested side effects**, using the fixed buckets (`Bounds/State`, `Order/Timing`, `Error/Input`, `UX/Defaults`, `Side Effects` for code, or task-appropriate buckets) with explicit `NONE_FOUND` for empty buckets and splitting findings into `CONFIRMED` and `BORDERLINE` so the reviewer cannot stop after 1–2 obvious issues.
   - **Output format:**
     - `FAIL` rows: `ID | BUCKET (CONFIRMED|BORDERLINE) | DEFECT_CLASS | ANCHOR | Concrete proof`
     - `NONE_FOUND: <empty buckets>`
     - Mandatory **1-line coverage proof per file**: `FILE | N_ITEMS_CHECKED | HARDEST_EDGE_CASE_INSPECTED`
   - **Tiered sampling (bulk 50–100+ items):** Run a cheap reviewer across all shards; escalate `FAIL` items + a random 10% spot-check to a stronger or different-family model.

### 4. Targeted Patch & Final Gate (Before Commit)
- Patch only `FAIL` items in a single turn (inline if ≤2 small fixes, else 1 batched worker).
- Re-verify the patched items and re-run the full batch deterministic check/test suite (when present) to catch cross-file regressions.
- Finalize only when every `ID` has an evidence-backed `PASS`, or explicitly surface remaining `FAIL`, `UNCHECKED`, `BORDERLINE`, and `UX_ASSUMPTION` items to the user.

## Worked Examples
See [templates.md](templates.md) for concrete flows and report formats across Inline Sweeps, Pseudocode/Coding, Workspace Search, Research, Concept Maps, and Bulk runs.
