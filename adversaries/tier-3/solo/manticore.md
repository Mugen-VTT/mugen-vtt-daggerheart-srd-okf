---
type: Adversary
title: "Manticore"
description: "A legendary beast that has a human’s face, lion’s body, scorpion’s tail, and dragon’s wings."
tags: [adversary, tier-3, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 138"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Solo"
x-dh-difficulty: 17
x-dh-thresholds: { major: 20, severe: 35 }
x-dh-hp: 12
x-dh-stress: 6
x-dh-attack-modifier: "+6"
x-dh-standard-attack: { name: "Teeth & Claws", range: "Very Close", damage: "3d12+6 phy" }
x-dh-experiences: ["Overgrowth +3", "Riddles +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Riddle Me This", type: "Passive" }
  - { name: "Winged", type: "Passive" }
  - { name: "Pouncing Attack", type: "Action" }
  - { name: "Paralyzing Tail Spike", type: "Action" }
  - { name: "Locking Jaws", type: "Reaction" }
---

# Manticore

**Tier 3 Solo**

A legendary beast that has a human’s face, lion’s body, scorpion’s tail, and dragon’s wings.

**Motives & Tactics:** Bite, claw, pounce, riddle, swipe, swoop, trick

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 20/35 | 12 | 6 |

- **ATK:** +6
- **Teeth & Claws:** Very Close | 3d12+6 phy
- **Experience:** Overgrowth +3, Riddles +3

## Features

- **Relentless (3) - Passive:** The Manticore can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Riddle Me This - Passive:** The Manticore is obsessed with puzzles and can be distracted by brain teasers, word games, or other semi-intellectual diversions.
- **Winged - Passive:** While airborne, the Manticore gains a +2 bonus to their Difficulty and attack rolls.
- **Pouncing Attack - Action:** Spend a Fear to have the Manticore pounce into Melee range of a target within Far range and make an attack against them. On a success, deal 3d20+6 physical damage, and the target becomes Shaky until they spend a Hope. While Shaky, the target makes attack rolls with disadvantage.
- **Paralyzing Tail Spike - Action:** Mark a Stress to make an attack roll against a target within Close range. On a success, the target takes 3d8 physical damage and becomes [Restrained](../../../core-mechanics/conditions.md#restrained) until they overcome the toxin with a successful Strength Roll.
- **Locking Jaws - Reaction:** When the Manticore succeeds on a standard attack against a target within Melee range, you can mark a Stress to lock their jaws onto the target, making the target [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they escape with a successful Strength Roll (19).
