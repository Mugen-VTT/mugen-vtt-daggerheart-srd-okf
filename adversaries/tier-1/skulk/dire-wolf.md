---
type: Adversary
title: "Dire Wolf"
description: "A large wolf with menacing teeth, seldom encountered alone."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 100"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 9 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Claws", range: "Melee", damage: "1d6+2 phy" }
x-dh-experiences: ["Keen Senses +3"]
x-dh-features:
  - { name: "Pack Tactics", type: "Passive" }
  - { name: "Hobbling Strike", type: "Action" }
---

# Dire Wolf

**Tier 1 Skulk**

A large wolf with menacing teeth, seldom encountered alone.

**Motives & Tactics:** Defend territory, harry, protect pack, surround, trail

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/9 | 4 | 3 |

- **ATK:** +2
- **Claws:** Melee | 1d6+2 phy
- **Experience:** Keen Senses +3

## Features

- **Pack Tactics - Passive:** If the Wolf makes a successful standard attack and another Dire Wolf is within Melee range of the target, deal 1d6+5 physical damage instead of their standard damage and you gain a Fear.
- **Hobbling Strike - Action:** Mark a Stress to make an attack against a target within Melee range. On a success, deal 3d4+10 direct physical damage and make them [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they clear at least 1 HP.
