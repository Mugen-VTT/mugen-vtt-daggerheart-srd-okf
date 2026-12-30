---
type: Adversary
title: "Sylvan Soldier"
description: "A faerie warrior adorned in armor made of leaves and bark."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 110"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 11
x-dh-thresholds: { major: 6, severe: 11 }
x-dh-hp: 4
x-dh-stress: 2
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Scythe", range: "Melee", damage: "1d8+1 phy" }
x-dh-experiences: ["Tracker +2"]
x-dh-features:
  - { name: "Pack Tactics", type: "Passive" }
  - { name: "Forest Control", type: "Action" }
  - { name: "Blend In", type: "Reaction" }
---

# Sylvan Soldier

**Tier 1 Standard**

A faerie warrior adorned in armor made of leaves and bark.

**Motives & Tactics:** Ambush, hide, overwhelm, protect, trail

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 11 | 6/11 | 4 | 2 |

- **ATK:** +0
- **Scythe:** Melee | 1d8+1 phy
- **Experience:** Tracker +2

## Features

- **Pack Tactics - Passive:** If the Soldier makes a standard attack and another Sylvan Soldier is within Melee range of the target, deal 1d8+5 physical damage instead of their standard damage.
- **Forest Control - Action:** Spend a Fear to pull down a tree within Close range. A creature hit by the tree must succeed on an Agility Reaction Roll (15) or take 1d10 physical damage.
- **Blend In - Reaction:** When the Soldier makes a successful attack, you can mark a Stress to become [Hidden](../../../core-mechanics/conditions.md#hidden) until the Soldier’s next attack or a PC succeeds on an Instinct Roll (14) to find them.
