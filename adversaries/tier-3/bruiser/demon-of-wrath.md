---
type: Adversary
title: "Demon of Wrath"
description: "A hulking demon with boulder-sized fists, driven by endless rage."
tags: [adversary, tier-3, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 134"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 17
x-dh-thresholds: { major: 22, severe: 40 }
x-dh-hp: 7
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Fists", range: "Very Close", damage: "3d8+1 mag" }
x-dh-experiences: ["Intimidation +2"]
x-dh-features:
  - { name: "Anger Unrelenting", type: "Passive" }
  - { name: "Battle Lust", type: "Action" }
  - { name: "Retaliation", type: "Reaction" }
  - { name: "Blood and Souls", type: "Reaction" }
---

# Demon of Wrath

**Tier 3 Bruiser**

A hulking demon with boulder-sized fists, driven by endless rage.

**Motives & Tactics:** Fuel anger, impress rivals, wreak havoc

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 22/40 | 7 | 5 |

- **ATK:** +3
- **Fists:** Very Close | 3d8+1 mag
- **Experience:** Intimidation +2

## Features

- **Anger Unrelenting - Passive:** The Demon’s attacks deal direct damage.
- **Battle Lust - Action:** Spend a Fear to boil the blood of all PCs within Far range. They use a d20 as their Fear Die until the end of the scene.
- **Retaliation - Reaction:** When the Demon takes damage from an attack within Close range, you can mark a Stress to make a standard attack against the attacker.
- **Blood and Souls - Reaction:** Countdown (Loop 6). Activate the first time an attack is made within sight of the Demon. It ticks down when a PC takes a violent action. When it triggers, summon 1d4 Minor Demons, who appear at Close range.
