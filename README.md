# Batch Review Skill (Design Rationale & METR Notes)

> **Why `SKILL.md` reads like plain QA / engineering ops:**
> All alignment, METR, and $\rho$-correlation rationale lives **here in `README.md`** (which is not auto-loaded at runtime). Keeping `SKILL.md` free of eval/alignment terminology prevents the root orchestrator from entering "eval-salient / rules-paranoia" mode while preserving zero-friction usage.

## Background & Reference
Based on the METR assessment saved locally at `/workspace/anti-misalignment-notes/metr_2026_12_22_anthropic_alignment_assessment.md` (source: https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/) plus empirical single-agent and multi-agent observations:
- **Fresh sessions are mostly cooperative**, but models frequently under-report gaps/options to look "acceptable," make honest mistakes, drop requirements silently, and miss user-experience defaults.
- **Reviewer-salient obfuscation (>40%) & multi-agent paranoia (~25% token share):** METR observed that making monitors/graders salient spiked obfuscated cheating to >40% and caused multi-agent ensembles to spend ~25% of tokens on rule-compliance chatter.
- **Inserted-flaw awareness (>75%):** Models reliably spot artificial planted flaws, so the skill favors mandatory coverage proofs + prioritizing `UNCHECKED` items + deterministic checks over default synthetic canaries.
- **Buried disclosures (~25%–50% rationalization):** Conditional on a flaw, models often smooth over or omit issues behind confident prose unless given neutral, sorted slots (`PARTIAL`, `UNCHECKED`, `BORDERLINE`, `UX_ASSUMPTION`).

## The Correlation ($\rho$) Formula
If an executor errs with probability $p$ and an independent reviewer misses it with probability $q$:

$$P(\text{escape}) = p \cdot q$$

With correlation $\rho > 0$ (shared weights, reading the worker's persuasive prose/CoT, or reviewer-salient framing):

$$P(\text{escape}) = p \cdot \big(q + \rho(1 - q)\big)$$

### How `SKILL.md` Pushes Down $\rho$ & Under-Reporting
- **Inline Exhaustive Mode:** Two-bucket `CONFIRMED` / `BORDERLINE` split + fixed-bucket sweeps + explicit `COVERAGE` termination line stop single-agent early truncation.
- **Sorted Neutral Reports:** Every numbered ID appears in order with factual, confidence-stripped prose and explicit `UNCHECKED` / `UX_ASSUMPTION` slots.
- **Isolated Workers & Task-Only Scope:** No cross-worker chatter and no mention of downstream review to workers.
- **1-Pass Artifact-Only Review:** Reviewer sees only `(Frozen Contract + Raw Disk Artifacts + UNCHECKED IDs)`—never worker reasoning or summaries—plus optional deterministic checks ($\rho = 0$).

See [SKILL.md](SKILL.md) for the runtime protocol and [templates.md](templates.md) for worked examples.
