---
type: Adversary
title: "Greater Earth Elemental"
description: "A living landslide of boulders and dust, as large as a house."
tags: [adversary, tier-3, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 136"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 17
x-dh-thresholds: { major: 22, severe: 40 }
x-dh-hp: 10
x-dh-stress: 4
x-dh-attack-modifier: "+7"
x-dh-standard-attack: { name: "Boulder Fist", range: "Very Close", damage: "3d10+1 phy" }
x-dh-features:
  - { name: "Slow", type: "Passive" }
  - { name: "Crushing Blows", type: "Passive" }
  - { name: "Immovable Object", type: "Passive" }
  - { name: "Rockslide", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Greater Earth Elemental

**Tier 3 Bruiser**

A living landslide of boulders and dust, as large as a house.

**Motives & Tactics:** Avalanche, knock over, pummel

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 22/40 | 10 | 4 |

- **ATK:** +7
- **Boulder Fist:** Very Close | 3d10+1 phy

## Features

- **Slow - Passive:** When you spotlight the Elemental and they don’t have a token on their stat block, they can’t act yet. Place a token on their stat block and describe what they’re preparing to do. When you spotlight the Elemental and they have a token on their stat block, clear the token and they can act.
- **Crushing Blows - Passive:** When the Elemental makes a successful attack, the target must mark an Armor Slot without receiving its benefits (they can still use armor to reduce the damage). If they can’t mark an Armor Slot, they must mark an additional HP.
- **Immovable Object - Passive:** An attack that would move the Elemental moves them two fewer ranges (for example, Far becomes Very Close). When the Elemental takes physical damage, reduce it by 7.
- **Rockslide - Action:** Mark a Stress to create a rockslide that buries the land in front of Elemental within Close range with rockfall. All targets in this area must make an Agility Reaction Roll (19). Targets who fail take 2d12+5 physical damage and become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until their next roll with Hope. Targets who succeed take half damage.
- **Momentum - Reaction:** When the Elemental makes a successful attack against a PC, you gain a Fear.
