---
type: Adversary
title: "Harpy"
description: "A fierce and foul-smelling bird with an eight-foot wingspan and the upper body and face of a human."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 102"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 12
x-dh-thresholds: { major: 3, severe: 7 }
x-dh-hp: 3
x-dh-stress: 3
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Talons", range: "Melee", damage: "1d8+1 phy" }
x-dh-experiences: ["Islands +3"]
x-dh-features:
  - { name: "Toxic Aura", type: "Passive" }
  - { name: "Swooping Attack", type: "Action" }
---

# Harpy

**Tier 1 Skulk**

A fierce and foul-smelling bird with an eight-foot wingspan and the upper body and face of a human.

**Motives & Tactics:** Defend nest, drop enemies from a great height, maraud from the air, screech incessantly

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 3/7 | 3 | 3 |

- **ATK:** +0
- **Talons:** Melee | 1d8+1 phy
- **Experience:** Islands +3

## Features

- **Toxic Aura - Passive:** The Harpy emits a foul stench that renders all non-Harpies [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) while within Very Close range.
- **Swooping Attack - Action:** Mark a Stress to have the Harpy move in a straight line to a point within Far range and make an attack against a target in the Harpy’s path. On a success, the Harpy deals 3d6 physical damage.
