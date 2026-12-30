---
type: Adversary
title: "Vault Guardian Sentinel"
description: "A dust-covered golden construct with boxy limbs and a huge mace for a hand."
tags: [adversary, tier-3, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 143"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 17
x-dh-thresholds: { major: 21, severe: 40 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Charged Mace", range: "Very Close", damage: "2d12+1 phy" }
x-dh-features:
  - { name: "Kinetic Slam", type: "Passive" }
  - { name: "Box In", type: "Action" }
  - { name: "Mana Bolt", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Vault Guardian Sentinel

**Tier 3 Bruiser**

A dust-covered golden construct with boxy limbs and a huge mace for a hand.

**Motives & Tactics:** Destroy at any cost, expunge, protect

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 21/40 | 6 | 3 |

- **ATK:** +3
- **Charged Mace:** Very Close | 2d12+1 phy

## Features

- **Kinetic Slam - Passive:** Targets who take damage from the Sentinel’s standard attack are knocked back to Very Close range.
- **Box In - Action:** Mark a Stress to choose a target within Very Close range to focus on. That target has disadvantage on attack rolls when they’re within Very Close range of the Sentinel. The Sentinel can only focus on one target at a time.
- **Mana Bolt - Action:** Spend a Fear to lob explosive magic at a point within Far range. All targets within Very Close range of that point must make an Agility Reaction Roll. Targets who fail take 2d8+20 magic damage and are knocked back to Close range. Targets who succeed take half damage and aren’t knocked back.
- **Momentum - Reaction:** When the Sentinel makes a successful attack against a PC, you gain a Fear.
