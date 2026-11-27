---
name: stat-block-writer
description: >
  This skill should be used when the user asks to "make a stat block", "stat out" an NPC or monster,
  "write a creature", "what CR is this", "check the CR", or "convert this NPC into a stat block" for
  D&D 5e (2014) or 5.5e (2024), or describes a creature, villain or NPC and wants it playable at the table.
metadata:
  version: "0.1.0"
---

# Stat Block Writer

Write monster and NPC stat blocks in proper 5e or 5.5e layout and check that the challenge rating matches the numbers.

## Workflow

1. **Gather the brief**: concept, role in the fight (brute, skirmisher, artillery, controller, leader, solo boss), target CR or party level and size, and ruleset. Ask only for what's missing and changes the result; otherwise pick a sensible default and say so.
2. **Pick benchmarks** for the target CR from `references/cr-benchmarks.md`: AC, hit points, attack bonus, damage per round and save DC.
3. **Build the creature**: abilities, saves, skills, senses, languages, traits, actions, bonus actions, reactions, and legendary or lair actions for solo bosses. Give it two or three things to do that aren't "attack", so it plays well.
4. **Calculate the CR** both ways (defensive from HP and AC, offensive from damage and attack bonus or DC), then average. Show the working in a short table.
5. **Format it** for the ruleset (see below), then list any tactics in a few lines for the DM.

## Format

**2014 layout**: name; size, type, alignment; AC (with source), HP (with hit dice), speed; the six abilities with modifiers; saving throws, skills, damage resistances/immunities, condition immunities, senses (with passive Perception), languages, challenge (with XP); traits; Actions; Reactions; Legendary Actions.

**2024 layout**: name; size, type, alignment; AC, Initiative (modifier and score), HP, speed; ability table with each ability's modifier and save together; skills, resistances, immunities, senses, languages, CR (with XP and proficiency bonus); Traits; Actions, written as "*Melee Attack Roll:* +X, reach 5 ft. *Hit:* ..." and "*Dexterity Saving Throw:* DC X, ... *Failure:* ... *Success:* ..."; Bonus Actions; Reactions; Legendary Actions with uses per round.

Give the block in clean markdown the user can paste. If they want D&D Beyond homebrew, also list the values field by field in the order the homebrew form asks for them.

## Rules

- Hit points must match the hit dice and Constitution modifier. Attack bonuses and DCs must match the ability score and proficiency bonus. Check the arithmetic.
- Use recharge (5–6), uses per day, or bloodied triggers for big effects rather than at-will.
- Never copy an official creature's text. Paraphrase if referencing one ("built like a hill giant but faster").
