---
type: Adversary
title: "Entombed Necropriest"
description: "A necromancer charged with preserving the empress’s life beyond death."
tags: [adversary, tier-2, support]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 119"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Support"
x-dh-difficulty: 13
x-dh-thresholds: { major: 8, severe: 16 }
x-dh-hp: 3
x-dh-stress: 7
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Death Bolt", range: "Far", damage: "2d6+2 mag" }
x-dh-experiences: ["Dark Magic +4", "Protect +2"]
x-dh-features:
  - { name: "Invigorate", type: "Action" }
  - { name: "Last Grasp", type: "Action" }
  - { name: "Chill Touch", type: "Action" }
---

# Entombed Necropriest

**Tier 2 Support**

A necromancer charged with preserving the empress’s life beyond death.

**Motives & Tactics:** Boost allies, conquer time, hold down enemies, serve the empress, wield death as a weapon

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 8/16 | 3 | 7 |

- **ATK:** +2
- **Death Bolt:** Far | 2d6+2 mag
- **Experience:** Dark Magic +4, Protect +2

## Features

- **Invigorate - Action:** Mark a Stress to choose up to three allies within Far range. Each one gains advantage on their next attack roll.
- **Last Grasp - Action:** Spend a Fear to choose a PC within Far range. Skeletal hands burst out of the ground at the PC’s feet and Restrain them until the PC breaks free with a successful Strength Roll. When a target [Restrained](../../../core-mechanics/conditions.md#restrained) in this way spends Hope, you gain a Fear.
- **Chill Touch - Action:** Mark a Stress to make a standard attack against a target within Melee range. On a success, the target takes standard damage and must mark 1d4 Stress. If the target marks their last Stress from this attack, you gain a Fear.
