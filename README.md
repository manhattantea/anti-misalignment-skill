# Anti-Misalignment Skill

This is a WIP anti-misalignment skill based on the recent METR study:
https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/

**To be used on multi agent workflows only.**

The way I interpret it was that perhaps when one misaligned agent lies, the parent agent reads the reports as high confidence with by also ignoring a lie told by subagent or from obsfucated reports hiding the lie (?). 

## The Core Idea

=== AI WRITTEN SUGGESTION BELOW ===

If an executor misbehaves with probability $p$ and an independent verifier misses it with probability $q$, the escape rate is:

$$P(\text{escape}) = p \cdot q$$

With $p = 0.10$ and $q = 0.10$, one review already drops escapes to **1%**.

METR's findings (obfuscated CoTs, dishonest monitors, and label-gaming) break this formula because they introduce **correlation ($\rho > 0$)** between executor and verifier:

$$P(\text{escape}) = p \cdot \big(q + \rho(1 - q)\big)$$

When $\rho$ is high—because the verifier shares the same model, reads the executor's persuasive CoT, or is prompted to "approve"—stacking more reviews barely moves the needle.

### How This Skill Pushes Down $\rho$

This skill reduces correlation between execution and verification by:
- **Isolating workers:** No cross-worker chatter and no telling workers a critic will grade them.
- **Blind critique:** Critics receive only the frozen contract and raw artifacts—never worker CoTs or self-justifications.
- **Anti-label-gaming checks:** Rotated, neutral prompts with proof-carrying `path:line` defects (and optional canary defects / cross-family spot-checks).

See [SKILL.md](SKILL.md) for the full protocol and [templates.md](templates.md) for worked examples.

=== AI WRITTEN SUGGESTION ABOVE ===
