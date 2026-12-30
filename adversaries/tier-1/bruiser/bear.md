---
type: Adversary
title: "Bear"
description: "A large bear with thick fur and powerful claws."
tags: [adversary, tier-1, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 97"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 14
x-dh-thresholds: { major: 9, severe: 17 }
x-dh-hp: 7
x-dh-stress: 2
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Claws", range: "Melee", damage: "1d8+3 phy" }
x-dh-experiences: ["Ambusher +3", "Keen Senses +2"]
x-dh-features:
  - { name: "Overwhelming Force", type: "Passive" }
  - { name: "Bite", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Bear

**Tier 1 Bruiser**

A large bear with thick fur and powerful claws.

**Motives & Tactics:** Climb, defend territory, pummel, track

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 9/17 | 7 | 2 |

- **ATK:** +1
- **Claws:** Melee | 1d8+3 phy
- **Experience:** Ambusher +3, Keen Senses +2

## Features

- **Overwhelming Force - Passive:** Targets who mark HP from the Bear’s standard attack are knocked back to Very Close range.
- **Bite - Action:** Mark a Stress to make an attack against a target within Melee range. On a success, deal 3d4+10 physical damage and the target is [Restrained](../../../core-mechanics/conditions.md#restrained) until they break free with a successful Strength Roll.
- **Momentum - Reaction:** When the Bear makes a successful attack against a PC, you gain a Fear.
