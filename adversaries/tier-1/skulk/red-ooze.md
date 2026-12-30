---
type: Adversary
title: "Red Ooze"
description: "A moving mound of translucent flaming red slime."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 106"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 10
x-dh-thresholds: { major: 6, severe: 11 }
x-dh-hp: 5
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Ooze Appendage", range: "Melee", damage: "1d8+3 mag" }
x-dh-experiences: ["Camouflage +3"]
x-dh-features:
  - { name: "Creeping Fire", type: "Passive" }
  - { name: "Ignite", type: "Action" }
  - { name: "Split", type: "Reaction" }
---

# Red Ooze

**Tier 1 Skulk**

A moving mound of translucent flaming red slime.

**Motives & Tactics:** Camouflage, consume and multiply, ignite, start fires

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 10 | 6/11 | 5 | 3 |

- **ATK:** +1
- **Ooze Appendage:** Melee | 1d8+3 mag
- **Experience:** Camouflage +3

## Features

- **Creeping Fire - Passive:** The Ooze can only move within Very Close range as their normal movement. They light any flammable object they touch on fire.
- **Ignite - Action:** Make an attack against a target within Very Close range. On a success, the target takes 1d8 magic damage and is Ignited until they’re extinguished with a successful Finesse Roll (14). While Ignited, the target takes 1d4 magic damage when they make an action roll.
- **Split - Reaction:** When the Ooze has 3 or more HP marked, you can spend a Fear to split them into two Tiny Red Oozes (with no marked HP or Stress). Immediately spotlight both of them.
