---
name: homebrew-balance-check
description: >
  This skill should be used when the user asks to "balance check" or "review" homebrew D&D content, asks
  "is this overpowered", "is this balanced", "is this too weak", or shares a homebrew species, subclass,
  class feature, background, feat, spell, magic item or weapon for 5e (2014) or 5.5e (2024) and wants to
  know how it compares to official material.
metadata:
  version: "0.1.0"
---

# Homebrew Balance Check

Judge a piece of homebrew against official D&D power levels under both the 2014 rules (5e) and the 2024 rules (5.5e), and flag anything that changes between the two.

## Workflow

1. **Identify the option type**: species, subclass, class feature, background, feat, spell, magic item, weapon or armour, or monster (send monsters to the stat-block-writer skill's CR check instead).
2. **Ask which ruleset the table plays** only if the user hasn't said and it changes the verdict. Otherwise assess both.
3. **Find the two or three closest official comparisons.** Name them by book and option (e.g. "compare to the Wood Elf and the 2024 Elf"). Paraphrase what they do. Never quote rules text at length.
4. **Measure it** against the benchmarks in `references/benchmarks.md`: damage, action economy, uses per rest, scaling, what it costs (feat slot, attunement, spell level, concentration).
5. **Look for the usual problems**:
   - Doing more than one official option at the same cost ("better Great Weapon Master")
   - Free action economy: unlimited bonus actions or reactions, extra attacks before level 5
   - Strong at level 1–3 or dead at level 11+ (front-loading or no scaling)
   - Stacking with common options (Sharpshooter, Hex, Hunter's Mark, Sneak Attack, Polearm Master, Elven Accuracy)
   - Hard control with no save or no save repeat
   - Unlimited uses where official material uses proficiency bonus per long rest
   - Wording that reads two ways at the table
6. **Check 2014 vs 2024 fit** using the differences list in `references/benchmarks.md`. Typical flags: species with ability score increases (2024 moved these to backgrounds), subclasses that start before level 3 (all 2024 subclasses start at 3), feats without the 2024 category or +1 increase, and weapons without a mastery property.

## Output

Lead with a one-line verdict per ruleset: **Underpowered / On par / Strong but fine / Overpowered**.

Then give:
- **Comparisons**: the closest official options and how this measures up
- **Issues**: each as *what it does → why it's a problem → suggested fix*, most serious first
- **2014 vs 2024 notes**: only where the verdict or format differs
- **Wording fixes**: rewritten lines for anything ambiguous, in the house's existing voice

Fix things with the smallest change that works (a die size, a use limit, a level bump) rather than redesigning. Keep the author's flavour. If the user's book has a style guide or canon document, keep suggestions in line with it.
