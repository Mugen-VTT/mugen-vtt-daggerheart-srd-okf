---
type: Adversary
title: "War Wizard"
description: "A battle-hardened mage trained in destructive magic."
tags: [adversary, tier-2, ranged]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 130"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Ranged"
x-dh-difficulty: 16
x-dh-thresholds: { major: 11, severe: 23 }
x-dh-hp: 5
x-dh-stress: 6
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Staff", range: "Far", damage: "2d10+4 mag" }
x-dh-experiences: ["Magical Knowledge +2", "Strategize +2"]
x-dh-features:
  - { name: "Battle Teleport", type: "Passive" }
  - { name: "Refresh Warding Sphere", type: "Action" }
  - { name: "Eruption", type: "Action" }
  - { name: "Arcane Artillery", type: "Action" }
  - { name: "Warding Sphere", type: "Reaction" }
---

# War Wizard

**Tier 2 Ranged**

A battle-hardened mage trained in destructive magic.

**Motives & Tactics:** Develop new spells, seek power, shatter formations

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 16 | 11/23 | 5 | 6 |

- **ATK:** +4
- **Staff:** Far | 2d10+4 mag
- **Experience:** Magical Knowledge +2, Strategize +2

## Features

- **Battle Teleport - Passive:** Before or after making a standard attack, you can mark a Stress to teleport to a location within Far range.
- **Refresh Warding Sphere - Action:** Mark a Stress to refresh the Wizard’s “Warding Sphere” reaction.
- **Eruption - Action:** Spend a Fear and choose a point within Far range. A Very Close area around that point erupts into impassable terrain. All targets within that area must make an Agility Reaction Roll (14). Targets who fail take 2d10 physical damage and are thrown out of the area. Targets who succeed take half damage and aren’t moved.
- **Arcane Artillery - Action:** Spend a Fear to unleash a precise hail of magical blasts. All targets in the scene must make an Agility Reaction Roll. Targets who fail take 2d12 magic damage. Targets who succeed take half damage.
- **Warding Sphere - Reaction:** When the Wizard takes damage from an attack within Close range, deal 2d6 magic damage to the attacker. This reaction can’t be used again until the Wizard refreshes it with their “Refresh Warding Sphere” action.
