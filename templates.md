# Template Logical Approaches & Optimization Analysis

Below are three task-agnostic orchestration templates on fake tasks, showing exact turn/agent counts, common gaps, and how to optimize them.

---

## Template A: Batch Pseudocode on a Template Codebase
**Fake Task:** Implement 6 numbered pseudocode functions across 3 modules (`auth`, `billing`, `notify`) where only types, imports, and I/O signatures exist.

### Logical Flow (3 Orchestrator Turns, 4 Total Agents)
```text
Turn 1 (Orchestrator):
  - Read template signatures; freeze contract table (Tasks 1–6 + exact I/O types).
  - Spawn 3 parallel workers (1 per module: auth=[1,2], billing=[3,4], notify=[5,6]).
  - Require ≤10-line report per task (symbols touched, edge cases, no CoT).

Turn 2 (Orchestrator — after workers finish):
  - Triage capped reports; drop any worker proposal that alters frozen signatures.
  - Spawn 1 blind critic with ONLY: (Frozen Contract + git diff).
  - Critic returns: Task ID | PASS/FAIL | path:line defect.

Turn 3 (Orchestrator — after critic finishes):
  - Patch only FAIL items inline (if ≤2) or in 1 worker call.
  - Run optional per-task check (e.g., syntax/signature check if applicable).
  - Finalize and commit.
```

### Gaps & Optimizations
- **Gap:** Spawning 6 workers (1 per function) pays 6× base delegation cost for tiny edits. **Fix:** Batch by module (3 workers).
- **Gap:** Passing worker explanations to the critic lets a worker talk the critic into approving a subtle I/O mismatch. **Fix:** Pass only `git diff` + frozen contract.
- **Optimization:** If the critic finds ≤2 small `FAIL` items, patch them inline in Turn 3 instead of spawning another subagent.

---

## Template B: Multi-Question Research & Synthesis
**Fake Task:** Answer 8 numbered research questions comparing 4 database engines across latency, licensing, failover, and cost.

### Logical Flow (3 Orchestrator Turns, 3 Total Agents)
```text
Turn 1 (Orchestrator):
  - Group 8 questions into 2 balanced batches (Q1–Q4, Q5–Q8).
  - Freeze evidence rule: every claim needs a primary source URL or doc section.
  - Spawn 2 parallel research workers with capped report schema (Claim | Source | Gap).

Turn 2 (Orchestrator):
  - Triage reports: discard unsupported claims or duplicate points.
  - Draft merged answer table.
  - Spawn 1 blind critic with ONLY: (Original 8 Questions + Merged Table).
  - Critic checks: Are any questions unanswered? Are any claims ungrounded or contradictory?

Turn 3 (Orchestrator):
  - Fill only flagged gaps inline (or mark explicitly as "unverified" for the user).
  - Deliver final output.
```

### Gaps & Optimizations
- **Gap:** No deterministic check exists for prose research, so label-gaming is the main risk. **Fix:** Require the critic to list *missing* citations or contradictions rather than giving a "quality score."
- **Optimization:** 2 batched workers + 1 critic = 3 agents total instead of 8 workers + 8 critics (16 agents), cutting base delegation overhead by >80%.

---

## Template C: Mixed Ideation + Independent Module Edits
**Fake Task:** Propose 5 architectural improvements and implement the best 2 in separate modules (`parser`, `cache`).

### Logical Flow (4 Orchestrator Turns, 3 Total Agents)
```text
Turn 1 (Orchestrator):
  - Execute ideation inline (or 1 worker) to generate 5 concise proposals (≤5 lines each).
  - Triage immediately: pick top 2, drop 3 bad/redundant ideas before writing any code.

Turn 2 (Orchestrator):
  - Freeze acceptance criteria for the 2 chosen improvements.
  - Spawn 2 parallel workers (1 for parser, 1 for cache) with capped reports.

Turn 3 (Orchestrator):
  - Run per-task checks (e.g., unit tests for parser/cache if present).
  - Spawn 1 blind critic with ONLY: (Acceptance Criteria + combined diff).

Turn 4 (Orchestrator):
  - Patch any FAIL items inline; re-run affected tests; commit.
```

### Gaps & Optimizations
- **Gap:** Implementing all 5 ideas in parallel and picking the best 2 wastes 60% of worker tokens. **Fix:** Always triage *before* implementation fan-out.
- **Optimization:** Combine the 2 module diffs into **1** blind critique call unless the combined diff is huge (>500 lines), saving a full agent startup cost.

---

## Template D: Bulk Stress-Test Matrix (12 Scenarios × 6 Variants)
**Fake Task:** Generate 12 state-machine stress scenarios with 6 variants each, written to separate files by cheap workers, then audited.

### Logical Flow (3 Orchestrator Turns, 5–6 Total Agents)
```text
Turn 1 (Orchestrator — Contract Freeze):
  - Lock 12 Scenario IDs + Variant Schema (Trigger | State | Expected | Failure Mode).
  - Shard into 3 parallel cheap workers (4 scenarios / worker).
  - Workers write out/s01..s12.md and return ONLY a 4-line manifest each.

Turn 2 (Orchestrator — Manifest Triage + Sharded Blind Critique):
  - Diff the 3 manifests (12 lines total) to drop cross-shard duplicates before critique.
  - Spawn 2 parallel blind critics (6 files each, ~10k–15k tokens/critic).
  - Pass ONLY: (Frozen Schema + raw out/s*.md files — zero worker rationale).
  - Critics return: FAIL rows only + 1-line coverage proof per file (or catch 1 injected canary).

Turn 3 (Orchestrator — Targeted Patch + Stop):
  - Patch only FAIL variants (inline if ≤5, else 1 batched worker).
  - Hard cap: 1 critique round; flag any remaining FAILs to the user.
```

### Gaps & Optimizations
- **Gap:** Exception-only reporting (`0 FAILs`) makes lazy label-gaming trivial. **Fix:** Require a 1-line coverage proof per file (e.g., hardest edge case verified) or inject 1 synthetic canary defect per shard.
- **Gap:** Sharded critics cannot see cross-shard duplicates. **Fix:** Catch duplicates during manifest triage using the `Core Invariant` column before spawning critics.
