---
type: Adversary
title: "Masque Muerte"
description: "The raging soul of a villainous masked wrestler."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 103"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 13
x-dh-thresholds: { major: 7, severe: 14 }
x-dh-hp: 8
x-dh-stress: 4
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Open-Handed Strike", range: "Melee", damage: "1d12+2 mag" }
x-dh-experiences: ["Grappler +3", "Showboat +3"]
x-dh-features:
  - { name: "Libre", type: "Passive" }
  - { name: "Heel Turn", type: "Action" }
  - { name: "Spectral Suplex", type: "Action" }
  - { name: "Unmasking Death", type: "Action" }
  - { name: "Tag Team", type: "Reaction" }
---

# Masque Muerte

**Tier 1 Solo**

The raging soul of a villainous masked wrestler.

**Motives & Tactics:** Call out, embarrass, energize the audience, pin opponents to the ground

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 7/14 | 8 | 4 |

- **ATK:** +4
- **Open-Handed Strike:** Melee | 1d12+2 mag
- **Experience:** Grappler +3, Showboat +3

## Features

- **Libre - Passive:** The Masque Muerte can’t be [Restrained](../../../core-mechanics/conditions.md#restrained).
- **Heel Turn - Action:** Mark a Stress to make an attack against a PC within Close range. On a success, the target must mark a Stress and is temporarily [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) as the Masque Muerte assaults them with a string of insulting taunts.
- **Spectral Suplex - Action:** Spend a Fear to have the Masque Muerte suplex a [Restrained](../../../core-mechanics/conditions.md#restrained) PC, dealing 1d10+6 magic damage to them.
- **Unmasking Death - Action:** Spend a Fear to have the Masque Muerte momentarily remove their mask, revealing their horrifying face underneath. Each PC within Close range must succeed on a Presence Reaction Roll or mark a Stress.
- **Tag Team - Reaction:** When the Masque Muerte deals damage to a PC, you can spend a Fear to have a spectral wrestler appear and Pin the target until they escape with a successful Strength Roll. While Pinned, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) and takes an extra 1d12 magic damage from the Masque Muerte’s attacks.
