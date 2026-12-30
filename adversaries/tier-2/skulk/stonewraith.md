---
type: Adversary
title: "Stonewraith"
description: "A prowling hunter, like a slinking mountain lion, with a slate-gray stone body."
tags: [adversary, tier-2, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 129"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 13
x-dh-thresholds: { major: 11, severe: 22 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Bite and Claws", range: "Melee", damage: "2d8+6 phy" }
x-dh-experiences: ["Stonesense +3"]
x-dh-features:
  - { name: "Stonestrider", type: "Passive" }
  - { name: "Rocky Ambush", type: "Action" }
  - { name: "Avalanche Roar", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Stonewraith

**Tier 2 Skulk**

A prowling hunter, like a slinking mountain lion, with a slate-gray stone body.

**Motives & Tactics:** Defend territory, isolate prey, stalk

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 11/22 | 6 | 3 |

- **ATK:** +3
- **Bite and Claws:** Melee | 2d8+6 phy
- **Experience:** Stonesense +3

## Features

- **Stonestrider - Passive:** The Stonewraith can move through stone and earth as easily as air. While within stone or earth, they are [Hidden](../../../core-mechanics/conditions.md#hidden) and immune to all damage.
- **Rocky Ambush - Action:** While [Hidden](../../../core-mechanics/conditions.md#hidden), mark a Stress to leap into Melee range with a target within Very Close range. The target must succeed on an Agility or Instinct Reaction Roll (15) or take 2d8 physical damage and become temporarily [Restrained](../../../core-mechanics/conditions.md#restrained).
- **Avalanche Roar - Action:** Spend a Fear to roar while within a cave and cause a cave-in. All targets within Close range must succeed on an Agility Reaction Roll (14) or take 2d10 physical damage. The rubble can be cleared with a Progress Countdown (8).
- **Momentum - Reaction:** When the Stonewraith makes a successful attack against a PC, you gain a Fear.
