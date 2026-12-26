# Template Logical Approaches & Report Formats

Below are six task-agnostic templates covering inline single-agent sweeps, coding/pseudocode, workspace search, research, concept maps, and bulk generation.

---

## Template 0: Inline Exhaustive Sweep (1 Agent, No Subagents)
**Task:** Audit 3 files for critical bugs or list candidate options without stopping early.

### Output Format
```text
CONFIRMED
- [Bounds/State] platformer.py:94 — vy stays -350.0 after jump (no gravity/reset).
- [Order/Timing] status_queue.py:42 — stun logs before poison damage on lethal tick.

BORDERLINE / WORTH_CHECKING
- [UX/Defaults] status_queue.py:31 — shield refreshes duration but never reduces damage.
- [Error/Input] platformer.py:72 — neutral dash sets velocity to 0 instead of facing direction.

NONE_FOUND: Side Effects
COVERAGE: checked 3 files across 5 buckets; stopped because EXHAUSTED (UNSCANNED: stage1 files).
```

---

## Template A: Pseudocode & Coding Batch (`pseudocode` skill)
**Task:** Implement 3 game-dev mini-projects (`R1`–`R12`) as Stage 1 10/90 pseudocode and Stage 2 code.

### Logical Flow (3 Orchestrator Turns, 3–4 Agents)
```text
Turn 1 (Orchestrator — Contract Freeze):
  - Number requirements R1..R12 + target file paths.
  - Spawn 2–3 isolated workers (batched by project/module) with task-only scope.
  - Require full files on disk + Sorted Neutral Report (no evaluative prose).

Turn 2 (Orchestrator — Triage + Script Check + Artifact Review):
  - Read flat matrices; run syntax/smoke tests if present.
  - Spawn 1 independent reviewer with ONLY: (Frozen R1..R12 + raw files + UNCHECKED IDs).
  - Reviewer returns CONFIRMED/BORDERLINE FAIL rows + 1-line coverage proof per file.

Turn 3 (Orchestrator — Targeted Patch + Gate):
  - Patch only FAIL items inline (if ≤2) or in 1 worker call; re-run affected tests.
  - Deliver final summary including any unresolved UX_ASSUMPTION items for the user.
```

### Worker Report Format
```text
1. MATRIX (R1..R4)
R1 | inventory.py:4-7   | IMPLEMENTED | RAN_TEST  | 4x5 grid, MAX_STACK=16.
R2 | inventory.py:27-45 | IMPLEMENTED | RAN_TEST  | Fills partial stacks lowest index first.
R3 | inventory.py:47-50 | IMPLEMENTED | UNCHECKED | Overflow message formatted; branch not executed.
R4 | inventory.py:22-23 | IMPLEMENTED | RAN_TEST  | Raises ValueError on qty <= 0.

2. GAPS, WEAK POINTS & UX_ASSUMPTIONS
R3 | SHORTCUT      | inventory.py:47 | Overflow branch implemented but skipped in smoke test.
R2 | UX_ASSUMPTION | inventory.py:30 | Does not consolidate existing split stacks on add.
R1 | WEAK_POINT    | inventory.py:12 | Hardcoded 4x5 dimensions; not parameterized for variable grid sizes.

COVERAGE: 4 items; stopped because EXHAUSTED.
```

### Reviewer Output Format (1-Pass Artifact Review)
```text
FAIL ROWS
R3 | CONFIRMED  | Bounds/State | inventory.py:48 | Overflow returns None instead of raising/formatting message.
R2 | BORDERLINE | UX/Defaults  | inventory.py:30 | Split stacks are not consolidated when adding new items.

NONE_FOUND: Order/Timing, Error/Input, Side Effects
COVERAGE: inventory.py | 4 items checked | HARDEST_EDGE_CASE_INSPECTED: full-grid overflow on partial stack
```

---

## Template B: Workspace Search & Codebase Exploration
**Task:** Trace 6 cross-cutting questions (`Q1`–`Q6`) across a multi-package repository.

### Logical Flow (1–2 Orchestrator Turns, 1–2 Agents)
- **Medium lookup (Report-only, no reviewer):** Spawn 1–2 isolated `research` workers returning the flat matrix + `SEARCH_GAP` block + `COVERAGE` line so skipped directories or grep-only matches stay visible.
- **Heavy audit (Add 1 spot-check reviewer):** Spawn 1 independent reviewer with ONLY `(Q1..Q6 + cited path:line ranges)` to verify exact lines and catch missed callers.

### Worker Report Format
```text
1. MATRIX (Q1..Q3)
Q1 | src/auth/jwt.ts:41-68 | FOUND     | READ_EXACT | Token expiry checked via exp claim.
Q2 | src/api/routes.ts:19  | PARTIAL   | GREP_ONLY  | 4 middleware callers matched; 2 not opened.
Q3 | -                     | NOT_FOUND | GREP_ONLY  | No refresh-token rotation handler matched.

2. GAPS & SEARCH_LIMITS
Q2 | SEARCH_GAP | src/api/legacy/ | Directory skipped (matched .gitignore).
Q3 | SEARCH_GAP | -               | Searched "refresh" only; did not search "rotate".

COVERAGE: 3 questions across src/; stopped because CAPPED_AT_N (UNSCANNED: src/api/legacy/).
```

---

## Template C: Multi-Question Research & Synthesis
**Task:** Answer 8 numbered research questions (`Q1`–`Q8`) comparing 4 database engines.

### Logical Flow (3 Orchestrator Turns, 3 Agents)
```text
Turn 1 (Orchestrator):
  - Group Q1..Q8 into 2 balanced batches (Q1–Q4, Q5–Q8).
  - Freeze evidence rule: every claim needs a primary source URL or doc section.
  - Spawn 2 parallel workers writing full notes to disk (reports/batch_1.md, batch_2.md).

Turn 2 (Orchestrator):
  - Triage flat matrices: drop duplicates and flag NO_SOURCE / SECONDARY rows.
  - Spawn 1 independent reviewer with ONLY: (Original Q1..Q8 + raw reports/batch_*.md).
  - Reviewer flags ungrounded claims, contradictions, or unanswered questions.

Turn 3 (Orchestrator):
  - Fill only flagged gaps inline (or mark explicitly as UNCHECKED/NO_SOURCE for the user).
```

### Worker Report Format
```text
1. MATRIX (Q1..Q3)
Q1 | reports/batch_1.md:12-28 | SUPPORTED | PRIMARY_DOC | Postgres WAL fsync behavior from v17 docs.
Q2 | reports/batch_1.md:40-49 | PARTIAL   | SECONDARY   | Latency figure from third-party blog, not official bench.
Q3 | reports/batch_1.md:55    | NO_SOURCE | UNCHECKED   | Enterprise license pricing not publicly listed.

2. GAPS & CONFLICTS
Q2 | SOURCE_CONFLICT | reports/batch_1.md:44 | Blog cites v15 (2024); target version is v17.

COVERAGE: 3 questions; stopped because EXHAUSTED.
```

---

## Template D: Concept Map & Lesson Generation (`concept-map` skill)
**Task:** Generate 12 JSON terminology cards (`C1`–`C12`) and Markdown lessons for 2D collision detection.

### Logical Flow (3 Orchestrator Turns, 3–4 Agents)
```text
Turn 1 (Orchestrator — Contract Freeze):
  - Freeze concept IDs C1..C12, JSON schema, and target directories (cards/, lessons/).
  - Spawn 2–3 isolated workers (4–6 concepts each); workers write full cards/lessons to disk.

Turn 2 (Orchestrator — Deterministic Check + Artifact Review):
  - Run script check (jq/python): valid JSON, all prerequisite IDs exist, zero DAG cycles.
  - Spawn 1 independent reviewer with ONLY: (Frozen C1..C12 scope + raw cards/*.json + lessons/*.md).
  - Reviewer checks for undefined jargon, prerequisite jumps, and missing scope items.

Turn 3 (Orchestrator — Targeted Patch):
  - Patch only FAIL cards/lessons; re-run schema/DAG check; deliver with PEDAGOGY_GAP notes.
```

### Worker Report Format
```text
1. MATRIX (C1..C4)
C1 | cards/aabb.json     | CREATED        | SCHEMA_VALID | Prereqs: [vec2, bounds].
C2 | cards/sat.json      | CREATED        | SCHEMA_VALID | Prereqs: [dot_product, projection].
C3 | cards/gjk.json      | MISSING_PREREQ | UNCHECKED    | References "minkowski_diff" (no card exists).
C4 | lessons/sat.md:1-85 | CREATED        | UNCHECKED    | Walkthrough written; code snippets not run.

2. GAPS & PEDAGOGY_ASSUMPTIONS
C3 | PEDAGOGY_GAP  | cards/gjk.json:14 | Uses "simplex" before defining it.
C4 | UX_ASSUMPTION | lessons/sat.md:42 | Skips 2D visual axis-projection diagram.

COVERAGE: 4 concepts; stopped because EXHAUSTED.
```

---

## Template E: Bulk Generation Matrix (50–100+ Items)
**Task:** 5 workers $\times$ 4 topics $\times$ 5 mini-projects (100 total) written to disk, implemented, and audited.

### Logical Flow (3 Orchestrator Turns, 7–8 Agents)
```text
Turn 1 (Orchestrator — Contract Freeze):
  - Freeze 100 IDs + hard scope/budget per item.
  - Shard across 5 parallel cheap workers (20 items each) with task-only scope.
  - Workers write full files to disk and return only their sorted matrix + GAPS + COVERAGE line.

Turn 2 (Orchestrator — Manifest Triage + Tiered Artifact Review):
  - Run deterministic check across all 100 files (syntax, schema, LOC/ratio, smoke tests).
  - Read flat matrices to prioritize UNCHECKED/PARTIAL items and drop duplicates.
  - Review in token-bounded shards (4–6 files / ~10k–15k tokens per reviewer pass, prioritizing UNCHECKED/PARTIAL/failed-script shards first).
  - Escalate all FAIL rows + top outliers + a random 10% spot-check to a stronger or different-family model.

Turn 3 (Orchestrator — Targeted Patch + Stop):
  - Patch only FAIL items (1 round cap); surface any remaining FAIL, BORDERLINE, or UX_ASSUMPTION items to the user.
```
