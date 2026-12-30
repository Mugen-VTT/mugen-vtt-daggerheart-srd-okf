---
type: Adversary
title: "Giant Eagle"
description: "A giant bird of prey with blood-stained talons."
tags: [adversary, tier-2, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 121"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 19 }
x-dh-hp: 4
x-dh-stress: 4
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Claws and Beak", range: "Very Close", damage: "2d6+3 phy" }
x-dh-features:
  - { name: "Flight", type: "Passive" }
  - { name: "Deadly Dive", type: "Action" }
  - { name: "Take Off", type: "Action" }
  - { name: "Deadly Drop", type: "Action" }
---

# Giant Eagle

**Tier 2 Skulk**

A giant bird of prey with blood-stained talons.

**Motives & Tactics:** Hunt prey, stay mobile, strike decisively

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/19 | 4 | 4 |

- **ATK:** +1
- **Claws and Beak:** Very Close | 2d6+3 phy

## Features

- **Flight - Passive:** While flying, the Eagle gains a +3 bonus to their Difficulty.
- **Deadly Dive - Action:** Mark a Stress to attack a target within Far range. On a success, deal 2d10+2 physical damage and knock the target over, making them [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they next act.
- **Take Off - Action:** Make an attack against a target within Very Close range. On a success, deal 2d4+3 physical damage and the target must succeed on an Agility Reaction Roll or become temporarily [Restrained](../../../core-mechanics/conditions.md#restrained) within the Eagle’s massive talons. If the target is [Restrained](../../../core-mechanics/conditions.md#restrained), the Eagle immediately lifts into the air to Very Far range above the battlefield while holding them.
- **Deadly Drop - Action:** While flying, the Eagle can drop a [Restrained](../../../core-mechanics/conditions.md#restrained) target they are holding. When dropped, the target is no longer [Restrained](../../../core-mechanics/conditions.md#restrained) but starts falling. If their fall isn’t prevented during the PCs’ next action, the target takes 2d20 physical damage when they land.
