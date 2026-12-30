---
type: Adversary
title: "Volcanic Dragon: Molten Scourge"
description: "Enraged by their wounds, the dragon bursts into molten lava."
tags: [adversary, tier-4, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 156"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Solo"
x-dh-difficulty: 20
x-dh-thresholds: { major: 30, severe: 58 }
x-dh-hp: 7
x-dh-stress: 5
x-dh-attack-modifier: "+9"
x-dh-standard-attack: { name: "Lava-Coated Claws", range: "Close", damage: "4d12+4 phy" }
x-dh-experiences: ["Hunt from Above +5"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Cracked Scales", type: "Passive" }
  - { name: "Shattering Might", type: "Action" }
  - { name: "Eruption", type: "Action" }
  - { name: "Volcanic Breath", type: "Reaction" }
  - { name: "Lava Splash", type: "Reaction" }
  - { name: "Ashen Vengeance (Phase Change)", type: "Reaction" }
---

# Volcanic Dragon: Molten Scourge

**Tier 4 Solo**

Enraged by their wounds, the dragon bursts into molten lava.

**Motives & Tactics:** Douse with lava, incinerate, repel Invaders, reposition

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 20 | 30/58 | 7 | 5 |

- **ATK:** +9
- **Lava-Coated Claws:** Close | 4d12+4 phy
- **Experience:** Hunt from Above +5

## Features

- **Relentless (3) - Passive:** The Molten Scourge can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Cracked Scales - Passive:** When the Molten Scourge takes damage, roll a number of d6s equal to HP marked. For each result of 4 or higher, you gain a Fear.
- **Shattering Might - Action:** Mark a Stress to make an attack against a target within Very Close range. On a success, the target takes 4d8+1 physical damage, loses a Hope, and is knocked back to Close range. The Molten Scourge clears a Stress.
- **Eruption - Action:** Spend a Fear to erupt lava from beneath the Molten Scourge’s scales, filling the area within Very Close range with molten lava. All targets in that area must succeed on an Agility Reaction Roll or take 4d6+6 physical damage and be knocked back to Close range. This area remains lava. When a creature other than the Molten Scourge enters that area or acts while inside of it, they must mark 6 HP.
- **Volcanic Breath - Reaction:** When the Molten Scourge takes Major damage, roll a d10. On a result of 8 or higher, the Molten Scourge breathes a flow of lava in front of them within Far range. All targets in that area must make an Agility Reaction Roll. Targets who fail take 2d10+4 physical damage, mark 1d4 Stress, and are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they clear a Stress. Targets who succeed take half damage and must mark a Stress.
- **Lava Splash - Reaction:** When the Molten Scourge takes Severe damage from an attack within Very Close range, molten blood gushes from the wound and deals 2d10+4 direct physical damage to the attacker.
- **Ashen Vengeance (Phase Change) - Reaction:** When the Molten Scourge marks their last HP, replace them with the Ashen Tyrant and immediately spotlight them.
