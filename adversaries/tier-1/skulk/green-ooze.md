---
type: Adversary
title: "Green Ooze"
description: "A moving mound of translucent green slime."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 105"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 8
x-dh-thresholds: { major: 5, severe: 10 }
x-dh-hp: 5
x-dh-stress: 2
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Ooze Appendage", range: "Melee", damage: "1d6+1 mag" }
x-dh-experiences: ["Camouflage +3"]
x-dh-features:
  - { name: "Slow", type: "Passive" }
  - { name: "Acidic Form", type: "Passive" }
  - { name: "Envelop", type: "Action" }
  - { name: "Split", type: "Reaction" }
---

# Green Ooze

**Tier 1 Skulk**

A moving mound of translucent green slime.

**Motives & Tactics:** Camouflage, consume and multiply, creep up, envelop

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 8 | 5/10 | 5 | 2 |

- **ATK:** +1
- **Ooze Appendage:** Melee | 1d6+1 mag
- **Experience:** Camouflage +3

## Features

- **Slow - Passive:** When you spotlight the Ooze and they don’t have a token on their stat block, they can’t act yet. Place a token on their stat block and describe what they’re preparing to do. When you spotlight the Ooze and they have a token on their stat block, clear the token and they can act.
- **Acidic Form - Passive:** When the Ooze makes a successful attack, the target must mark an Armor Slot without receiving its benefits (they can still use armor to reduce the damage). If they can’t mark an Armor Slot, they must mark an additional HP.
- **Envelop - Action:** Make a standard attack against a target within Melee range. On a success, the Ooze envelops them and the target must mark 2 Stress. The target must mark an additional Stress when they make an action roll. If the Ooze takes Severe damage, the target is freed.
- **Split - Reaction:** When the Ooze has 3 or more HP marked, you can spend a Fear to split them into two Tiny Green Oozes (with no marked HP or Stress). Immediately spotlight both of them.
