---
type: Adversary
title: "Huge Green Ooze"
description: "A translucent green mound of acid taller than most humans."
tags: [adversary, tier-3, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 137"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 15
x-dh-thresholds: { major: 15, severe: 30 }
x-dh-hp: 7
x-dh-stress: 4
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Ooze Appendage", range: "Melee", damage: "3d8+1 mag" }
x-dh-experiences: ["Blend In +3"]
x-dh-features:
  - { name: "Slow", type: "Passive" }
  - { name: "Acidic Form", type: "Passive" }
  - { name: "Envelop", type: "Action" }
  - { name: "Split", type: "Reaction" }
---

# Huge Green Ooze

**Tier 3 Skulk**

A translucent green mound of acid taller than most humans.

**Motives & Tactics:** Camouflage, creep up, envelop, multiply

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 15/30 | 7 | 4 |

- **ATK:** +3
- **Ooze Appendage:** Melee | 3d8+1 mag
- **Experience:** Blend In +3

## Features

- **Slow - Passive:** When you spotlight the Ooze and they don’t have a token on their stat block, they can’t act yet. Place a token on their stat block and describe what they’re preparing to do. When you spotlight the Ooze and they have a token on their stat block, clear the token and they can act.
- **Acidic Form - Passive:** When the Ooze makes a successful attack, the target must mark an Armor Slot without receiving its benefits (they can still use armor to reduce the damage). If they can’t mark an Armor Slot, they must mark an additional HP.
- **Envelop - Action:** Make an attack against a target within Melee range. On a success, the Ooze Envelops them and the target must mark 2 Stress. While Enveloped, the target must mark an additional Stress every time they make an action roll. When the Ooze takes Severe damage, all Enveloped targets are freed and the condition is cleared.
- **Split - Reaction:** When the Ooze has 4 or more HP marked, you can spend a Fear to split them into two Green Oozes (with no marked HP or Stress). Immediately spotlight both of them.
