---
type: Adversary
title: "Gargantuan Sea Turtle"
description: "A monstrous sea turtle that has an adamantine shell and beak."
tags: [adversary, tier-3, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 136"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Solo"
x-dh-difficulty: 18
x-dh-thresholds: { major: 21, severe: 41 }
x-dh-hp: 10
x-dh-stress: 6
x-dh-attack-modifier: "+7"
x-dh-standard-attack: { name: "Crushing Jaws", range: "Very Close", damage: "3d12+7 phy" }
x-dh-experiences: ["Open Sea +5"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Piercing Bite", type: "Passive" }
  - { name: "Tail Bash", type: "Action" }
  - { name: "Gigaton Splash", type: "Action" }
  - { name: "Steam Breath", type: "Action" }
---

# Gargantuan Sea Turtle

**Tier 3 Solo**

A monstrous sea turtle that has an adamantine shell and beak.

**Motives & Tactics:** Acquire riches, capsize trading vessels, lie in wait, use the waves as cover

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 18 | 21/41 | 10 | 6 |

- **ATK:** +7
- **Crushing Jaws:** Very Close | 3d12+7 phy
- **Experience:** Open Sea +5

## Features

- **Relentless (3) - Passive:** The Turtle can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight it.
- **Piercing Bite - Passive:** When the Turtle makes a successful standard attack against a PC, the PC must either mark an Armor Slot without receiving its benefit or take double damage.
- **Tail Bash - Action:** Mark a Stress to make a standard attack against all PCs behind the Turtle within Very Close range. On a success, a target takes an extra 1d12 physical damage and is pushed away from the Turtle to Close range.
- **Gigaton Splash - Action:** Spend a Fear to have the Turtle use its weight to unleash an unstoppable wall of water that targets all creatures within Far range. Each PC must make a Strength Reaction Roll to navigate the tide. Targets who fail are pushed away from the Turtle to Close range, take 4d8 physical damage, and become temporarily [Vulnerable](../../../core-mechanics/conditions.md#vulnerable). Targets who succeed must mark a Stress. For each target who failed, you gain a Fear.
- **Steam Breath - Action:** Spend 2 Fear to have the Turtle release a blast of superheated steam targeting all PCs in front of it within Close range. Each target must make an Agility Reaction Roll. Targets who fail take 4d8 magic damage and become temporarily [Vulnerable](../../../core-mechanics/conditions.md#vulnerable). Targets who succeed must choose to either mark a Stress or take half damage.
