---
type: Adversary
title: "Octopus"
description: "An aquatic, soft-bodied mollusk that has eight sucker-bearing arms and a hard, beaklike jaw."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 105"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 12
x-dh-thresholds: { major: 3, severe: "None" }
x-dh-hp: 2
x-dh-stress: 3
x-dh-attack-modifier: "−1"
x-dh-standard-attack: { name: "Beak", range: "Melee", damage: "1d6 phy" }
x-dh-experiences: ["Dexterity +3", "Water +3"]
x-dh-features:
  - { name: "Grapple", type: "Action" }
  - { name: "Squirt Ink", type: "Action" }
---

# Octopus

**Tier 1 Skulk**

An aquatic, soft-bodied mollusk that has eight sucker-bearing arms and a hard, beaklike jaw.

**Motives & Tactics:** Crawl along the ocean floor, eat fish, squirt ink to escape

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 3/None | 2 | 3 |

- **ATK:** −1
- **Beak:** Melee | 1d6 phy
- **Experience:** Dexterity +3, Water +3

## Features

- **Grapple - Action:** Make an attack roll against a target within Close range. On a success, the target becomes [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they escape with a successful Strength Roll.
- **Squirt Ink - Action:** Mark a Stress to have the Octopus squirt ink. On land, the ink covers the ground within Very Close range. Each creature who moves through that area must succeed on an Agility Reaction Roll or slip and fall, becoming [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they exit the area. If this feature is used while the Octopus is underwater, it instead creates a cloud of darkness that fills an area within Very Close range and blocks line of sight.
