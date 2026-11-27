---
name: edition-converter
description: >
  This skill should be used when the user asks to "convert this to 5e", "convert to 5.5e" or "2024",
  "update this from 3.5", "convert from AD&D", "convert a Pathfinder monster", "port this old adventure",
  or shares a creature, spell, item, class, trap or adventure from an older D&D edition (OD&D, B/X, AD&D 1e
  or 2e, 3e, 3.5e, 4e) or Pathfinder and wants it usable in 5e (2014) or 5.5e (2024).
metadata:
  version: "0.1.0"
---

# Edition Converter

Convert older-edition material into 5e or 5.5e by keeping the *feel and role* of the original and rebuilding the numbers for bounded accuracy. Do not translate numbers one-for-one.

## Workflow

1. **Identify the source edition** and the target (2014, 2024, or both). Ask if it's unclear and matters.
2. **Capture the intent**: what is this thing *for*? Its role, the memorable bits, and the moment it creates at the table.
3. **Look for a modern equivalent.** If an official 5e/5.5e version already exists, say so and name the book. Offer to adapt that version instead.
4. **Rebuild** using the guides in `references/conversion-notes.md`:
   - Monsters: set a target CR, then build with the stat-block-writer skill's benchmarks.
   - Spells: match the closest modern spell's level and damage, using the homebrew-balance-check benchmarks.
   - Items: assign a rarity and decide whether it needs attunement.
   - Classes and races: map to a subclass, species, background or feat. Full classes rarely convert well.
   - Traps and hazards: set DCs and damage for the party's level.
5. **Flag what was lost or changed** and why, so the DM can make their own call.
6. **Note 2014 vs 2024 differences** when converting to both.

## Output

- **What it was**: one or two lines on the original
- **Converted version**: in the target format (stat block, spell entry, item entry, feature list)
- **Conversion notes**: key decisions, what was dropped, what was simplified
- **2014 / 2024 differences**, if relevant

Paraphrase the original. Don't reproduce long passages of published text from any edition.
