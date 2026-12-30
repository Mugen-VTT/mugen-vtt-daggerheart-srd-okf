---
type: Adversary
title: "Vault Guardian Turret"
description: "A massive living turret with reinforced armor and twelve piston- driven mechanical legs."
tags: [adversary, tier-3, ranged]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 143"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Ranged"
x-dh-difficulty: 16
x-dh-thresholds: { major: 20, severe: 32 }
x-dh-hp: 5
x-dh-stress: 4
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Magitech Cannon", range: "Far", damage: "3d10+3 mag" }
x-dh-features:
  - { name: "Slow Firing", type: "Passive" }
  - { name: "Mark Target", type: "Action" }
  - { name: "Concentrate Fire", type: "Reaction" }
  - { name: "Detonation", type: "Reaction" }
---

# Vault Guardian Turret

**Tier 3 Ranged**

A massive living turret with reinforced armor and twelve piston- driven mechanical legs.

**Motives & Tactics:** Concentrate fire, lock down, mark, protect

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 16 | 20/32 | 5 | 4 |

- **ATK:** +3
- **Magitech Cannon:** Far | 3d10+3 mag

## Features

- **Slow Firing - Passive:** When you spotlight the Turret and they don’t have a token on their stat block, they can’t make a standard attack. Place a token on their stat block and describe what they’re preparing to do. When you spotlight the Turret and they have a token on their stat block, clear the token and they can attack.
- **Mark Target - Action:** Spend a Fear to Mark a target within Far range until the Turret is destroyed or the Marked target becomes [Hidden](../../../core-mechanics/conditions.md#hidden). While the target is Marked, their Evasion is halved.
- **Concentrate Fire - Reaction:** When another adversary deals damage to a target within Far range of the Turret, you can mark a Stress to add the Turret’s standard attack damage to the damage roll.
- **Detonation - Reaction:** When the Turret is destroyed, they explode. All targets within Close range must make an Agility Reaction Roll. Targets who fail take 3d20 physical damage. Targets who succeed take half damage.
