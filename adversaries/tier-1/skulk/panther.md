---
type: Adversary
title: "Panther"
description: "A large feline predator that stalks its prey from the shadows."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 106"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 14
x-dh-thresholds: { major: 5, severe: 10 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Teeth and Claws", range: "Melee", damage: "1d8+1 phy" }
x-dh-experiences: ["Keen Senses +3", "Slink +3"]
x-dh-features:
  - { name: "Shadow Stalker", type: "Passive" }
  - { name: "Pouncing Strike", type: "Action" }
---

# Panther

**Tier 1 Skulk**

A large feline predator that stalks its prey from the shadows.

**Motives & Tactics:** Climb trees, pounce, stalk

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 5/10 | 4 | 3 |

- **ATK:** +2
- **Teeth and Claws:** Melee | 1d8+1 phy
- **Experience:** Keen Senses +3, Slink +3

## Features

- **Shadow Stalker - Passive:** While [Hidden](../../../core-mechanics/conditions.md#hidden), the Panther gains a +2 bonus to its attack rolls.
- **Pouncing Strike - Action:** Mark a Stress to have the Panther leap into Melee range of a target within Far range and make an attack against them. On a success, deal 1d12+2 physical damage.
