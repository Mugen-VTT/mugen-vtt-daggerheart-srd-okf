---
type: Adversary
title: "Hive Walker"
description: "A corpse filled with and puppeted by a colony of carrion-eating bees."
tags: [adversary, tier-2, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 124"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 11, severe: 24 }
x-dh-hp: 3
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Rotting Fist", range: "Melee", damage: "2d6+3 phy" }
x-dh-experiences: ["Meat Eater +2"]
x-dh-features:
  - { name: "Blood Honey", type: "Action" }
  - { name: "Bee-Ruption", type: "Reaction" }
---

# Hive Walker

**Tier 2 Standard**

A corpse filled with and puppeted by a colony of carrion-eating bees.

**Motives & Tactics:** Encase prey in honey, protect the hive

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 11/24 | 3 | 3 |

- **ATK:** +1
- **Rotting Fist:** Melee | 2d6+3 phy
- **Experience:** Meat Eater +2

## Features

- **Blood Honey - Action:** The Walker disgorges thick crimson honey at all targets between it and a point within Close range. Each target in that line must succeed on an Agility Reaction Roll or take 2d8 magic damage and become temporarily [Restrained](../../../core-mechanics/conditions.md#restrained) as the honey hardens on them.
- **Bee-Ruption - Reaction:** When the Walker marks HP, vengeful bees erupt from its body to protect it. Each target within Very Close range must succeed on an Instinct Reaction Roll or take 1d8 direct physical damage for each HP the Hive Walker has marked. [Restrained](../../../core-mechanics/conditions.md#restrained) targets automatically fail the reaction roll.
