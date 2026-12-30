---
type: Adversary
title: "Acid Burrower"
description: "A horse-sized insect with digging claws and acidic blood."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 97"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 15 }
x-dh-hp: 8
x-dh-stress: 3
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Claws", range: "Very Close", damage: "1d12+2 phy" }
x-dh-experiences: ["Tremor Sense +2"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Earth Eruption", type: "Action" }
  - { name: "Spit Acid", type: "Action" }
  - { name: "Acid Bath", type: "Reaction" }
---

# Acid Burrower

**Tier 1 Solo**

A horse-sized insect with digging claws and acidic blood.

**Motives & Tactics:** Burrow, drag away, feed, reposition

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/15 | 8 | 3 |

- **ATK:** +3
- **Claws:** Very Close | 1d12+2 phy
- **Experience:** Tremor Sense +2

## Features

- **Relentless (3) - Passive:** The Burrower can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Earth Eruption - Action:** Mark a Stress to have the Burrower burst out of the ground. All creatures within Very Close range must succeed on an Agility Reaction Roll or be knocked over, making them [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they next act.
- **Spit Acid - Action:** Make an attack against all targets in front of the Burrower within Close range. Targets the Burrower succeeds against take 2d6 physical damage and must mark an Armor Slot without receiving its benefits (they can still use armor to reduce the damage). If they can’t mark an Armor Slot, they must mark an additional HP and you gain a Fear.
- **Acid Bath - Reaction:** When the Burrower takes Severe damage, all creatures within Close range are bathed in their acidic blood, taking 1d10 physical damage. This splash covers the ground within Very Close range with blood, and all creatures other than the Burrower who move through it take 1d6 physical damage.
