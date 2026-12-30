---
type: Adversary
title: "Giant Scorpion"
description: "A human-sized arachnid with tearing claws and a stinging tail."
tags: [adversary, tier-1, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 100"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 13
x-dh-thresholds: { major: 7, severe: 13 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Pincers", range: "Melee", damage: "1d12+2 phy" }
x-dh-experiences: ["Camouflage +2"]
x-dh-features:
  - { name: "Double Strike", type: "Action" }
  - { name: "Venomous Stinger", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Giant Scorpion

**Tier 1 Bruiser**

A human-sized arachnid with tearing claws and a stinging tail.

**Motives & Tactics:** Ambush, feed, grapple, poison

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 7/13 | 6 | 3 |

- **ATK:** +1
- **Pincers:** Melee | 1d12+2 phy
- **Experience:** Camouflage +2

## Features

- **Double Strike - Action:** Mark a Stress to make a standard attack against two targets within Melee range.
- **Venomous Stinger - Action:** Make an attack against a target within Very Close range. On a success, spend a Fear to deal 1d4+4 physical damage and Poison them until their next rest or they succeed on a Knowledge Roll (16). While Poisoned, the target must roll a d6 before they make an action roll. On a result of 4 or lower, they must mark a Stress.
- **Momentum - Reaction:** When the Scorpion makes a successful attack against a PC, you gain a Fear.
