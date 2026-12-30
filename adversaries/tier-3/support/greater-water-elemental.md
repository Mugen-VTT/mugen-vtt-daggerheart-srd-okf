---
type: Adversary
title: "Greater Water Elemental"
description: "A huge living wave that crashes down upon enemies."
tags: [adversary, tier-3, support]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 136"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Support"
x-dh-difficulty: 17
x-dh-thresholds: { major: 17, severe: 34 }
x-dh-hp: 5
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Crashing Wave", range: "Very Close", damage: "3d4+1 mag" }
x-dh-features:
  - { name: "Water Jet", type: "Action" }
  - { name: "Drowning Embrace", type: "Action" }
  - { name: "High Tide", type: "Reaction" }
---

# Greater Water Elemental

**Tier 3 Support**

A huge living wave that crashes down upon enemies.

**Motives & Tactics:** Deluge, disperse, drown

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 17/34 | 5 | 5 |

- **ATK:** +3
- **Crashing Wave:** Very Close | 3d4+1 mag

## Features

- **Water Jet - Action:** Mark a Stress to attack a target within Very Close range. On a success, deal 2d4+7 physical damage and the target’s next action has disadvantage. On a failure, the target must mark a Stress.
- **Drowning Embrace - Action:** Spend a Fear to make an attack against all targets within Very Close range. Targets the Elemental succeeds against become [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) as they begin drowning. A target can break free, ending both conditions, with a successful Strength or Instinct Roll.
- **High Tide - Reaction:** When the Elemental makes a successful standard attack, you can mark a Stress to knock the target back to Close range.
