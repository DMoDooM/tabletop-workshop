---
name: lore-consistency-check
description: >
  This skill should be used when the user asks to "check this against canon", "check the lore",
  "does this contradict anything", "continuity check", "is this consistent with my setting", or shares new
  writing for a homebrew setting, campaign or sourcebook and wants it compared with their established lore,
  world bible, timeline or style guide.
metadata:
  version: "0.1.0"
---

# Lore Consistency Check

Compare new writing against a setting's established canon and report every contradiction, without rewriting the author's work.

## Workflow

1. **Find the canon.** Use what the user names first: a canon document, world bible, timeline, earlier chapters, campaign notes or a project's saved documents. If nothing is available, ask for it. Never judge consistency against general fantasy assumptions or official D&D lore unless the setting uses them.
2. **Find the house style** too, if one exists (spelling, capitalisation, punctuation rules, preferred terms).
3. **Read the new writing in full**, then check it in these passes:
   - **Names and spellings**: people, places, gods, factions, languages, items. Note every variant.
   - **Timeline**: dates, ages, eras, order of events, who was alive when.
   - **Geography**: where places are, distances, travel times, which region holds what.
   - **Rules of the world**: how magic, religion, death, technology or politics are said to work.
   - **Relationships and allegiances**: who serves, opposes, or is related to whom.
   - **Tone and framing**: if the canon says some things are deliberately uncertain or told from in-world points of view, check the new writing doesn't state them as plain fact.
   - **House style**: breaches of the style rules.
4. **Sort each finding**:
   - **Contradiction**: the new text and canon can't both be true
   - **Drift**: a variant spelling, renamed thing, or detail that has shifted
   - **New fact**: something canon doesn't cover, which the author may want to lock in
   - **Possibly deliberate**: in-world disagreement, a biased narrator, a legend. Flag it, don't count it as an error

## Output

Give a short summary (counts by category), then a table: **Category | Where in new text | What it says | What canon says (with source) | Suggested fix**. Quote a few words from each side so the author can find them. Put contradictions first.

End with the list of **new facts**, so the author can decide whether to add them to canon.

Never change the writing itself unless asked. If asked to apply fixes, change only the flagged items and list each change.
